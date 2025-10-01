# Best Practices

This guide covers idiomatic Rust patterns, error handling strategies, and performance optimization techniques when using the STOMP ActiveMQ Autoscale library.

## 🦀 Idiomatic Rust Patterns

### Builder Pattern Usage

The library follows Rust's builder pattern conventions for configurability:

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};

// ✅ Good: Chain configurations fluently
let listener = StompListener::new(config)
    .add_queue("orders", handle_orders)
    .add_queue("payments", handle_payments)
    .add_topic("notifications", handle_notifications);

// ❌ Avoid: Unnecessary intermediate variables
let mut listener = StompListener::new(config);
listener = listener.add_queue("orders", handle_orders);
listener = listener.add_queue("payments", handle_payments);
```

### Error Handling with `anyhow`

Use `anyhow` for application-level error handling with rich context:

```rust
use anyhow::{Result, Context};

async fn process_order(message: String) -> Result<()> {
    // ✅ Good: Add context to errors
    let order: Order = serde_json::from_str(&message)
        .context("Failed to parse order JSON")?;
    
    validate_order(&order)
        .context("Order validation failed")?;
    
    process_payment(&order)
        .await
        .context(format!("Payment processing failed for order {}", order.id))?;
    
    Ok(())
}

// ❌ Avoid: Bare error propagation without context
async fn bad_process_order(message: String) -> Result<()> {
    let order: Order = serde_json::from_str(&message)?;
    validate_order(&order)?;
    process_payment(&order).await?;
    Ok(())
}
```

### Async/Await Best Practices

#### Proper Future Handling

```rust
use tokio::time::{sleep, Duration};

// ✅ Good: Properly await futures
async fn handle_message(msg: String) -> Result<()> {
    println!("Processing: {}", msg);
    
    // Properly await async operations
    sleep(Duration::from_millis(100)).await;
    
    // Chain async operations when needed
    let result = fetch_data().await?;
    save_result(result).await?;
    
    Ok(())
}

// ❌ Avoid: Forgetting to await
async fn bad_handle_message(msg: String) -> Result<()> {
    // This doesn't actually wait!
    sleep(Duration::from_millis(100));
    Ok(())
}
```

#### tokio::select! for Graceful Shutdown

```rust
use tokio::signal;

// ✅ Good: Proper select! usage
#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    let listener = StompListener::new(config)
        .add_queue("tasks", handle_task);
    
    let shutdown_handle = listener.run_background();
    
    tokio::select! {
        _ = signal::ctrl_c() => {
            println!("Received Ctrl+C");
        }
        _ = signal_terminate() => {
            println!("Received SIGTERM");
        }
    }
    
    shutdown_handle.shutdown_and_wait().await?;
    Ok(())
}

#[cfg(unix)]
async fn signal_terminate() {
    signal::unix::signal(signal::unix::SignalKind::terminate())
        .expect("Failed to install SIGTERM handler")
        .recv()
        .await;
}

#[cfg(not(unix))]
async fn signal_terminate() {
    std::future::pending().await
}
```

## 🔄 Error Handling Strategies

### Layered Error Handling

Implement different error handling strategies for different scenarios:

```rust
use anyhow::{Result, Context};
use tracing::{error, warn, info};

// Critical errors: fail fast and propagate
async fn handle_payment(message: String) -> Result<()> {
    let payment: Payment = serde_json::from_str(&message)
        .context("Invalid payment format")?;
    
    // Financial operations must succeed
    process_payment(&payment)
        .await
        .context("Payment processing failed")?;
    
    Ok(())
}

// Non-critical errors: log and continue
async fn handle_notification(message: String) -> Result<()> {
    info!("Processing notification: {}", message);
    
    // Best effort - don't fail if notification processing fails
    if let Err(e) = send_notification(&message).await {
        warn!("Failed to send notification (continuing): {}", e);
        // Don't return error - we don't want to NACK notifications
    }
    
    Ok(())
}

// Retriable errors: implement retry logic
async fn handle_with_retry(message: String) -> Result<()> {
    const MAX_RETRIES: u32 = 3;
    
    for attempt in 1..=MAX_RETRIES {
        match process_with_external_service(&message).await {
            Ok(result) => {
                info!("Success on attempt {}: {:?}", attempt, result);
                return Ok(());
            }
            Err(e) if is_retriable_error(&e) && attempt < MAX_RETRIES => {
                warn!("Attempt {} failed (retrying): {}", attempt, e);
                tokio::time::sleep(Duration::from_millis(1000 * attempt as u64)).await;
                continue;
            }
            Err(e) => {
                error!("Final attempt {} failed: {}", attempt, e);
                return Err(e);
            }
        }
    }
    
    Ok(())
}

fn is_retriable_error(error: &anyhow::Error) -> bool {
    // Implement your retry logic
    error.to_string().contains("timeout") || 
    error.to_string().contains("connection reset")
}
```

### Dead Letter Queue Pattern

Handle poison messages gracefully:

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

struct MessageProcessor {
    producer: Arc<Mutex<StompProducer>>,
    retry_counts: Arc<Mutex<std::collections::HashMap<String, u32>>>,
}

impl MessageProcessor {
    const MAX_RETRIES: u32 = 3;
    
    async fn handle_with_dlq(&self, message: String) -> Result<()> {
        let message_id = self.extract_message_id(&message)?;
        
        match self.process_message(&message).await {
            Ok(()) => {
                // Success: remove from retry count
                self.retry_counts.lock().await.remove(&message_id);
                Ok(())
            }
            Err(e) => {
                let retry_count = {
                    let mut counts = self.retry_counts.lock().await;
                    let count = counts.entry(message_id.clone()).or_insert(0);
                    *count += 1;
                    *count
                };
                
                if retry_count >= Self::MAX_RETRIES {
                    warn!("Message {} exceeded max retries, sending to DLQ", message_id);
                    self.send_to_dlq(&message, &e).await?;
                    
                    // Remove from retry count
                    self.retry_counts.lock().await.remove(&message_id);
                    
                    // Don't return error - message handled via DLQ
                    Ok(())
                } else {
                    error!("Message {} processing failed (attempt {}): {}", 
                           message_id, retry_count, e);
                    Err(e)
                }
            }
        }
    }
    
    async fn send_to_dlq(&self, message: &str, error: &anyhow::Error) -> Result<()> {
        let dlq_message = serde_json::json!({
            "original_message": message,
            "error": error.to_string(),
            "timestamp": chrono::Utc::now().to_rfc3339(),
            "retry_count": Self::MAX_RETRIES
        });
        
        let mut producer = self.producer.lock().await;
        producer.send_queue("dead_letter_queue", &dlq_message.to_string()).await?;
        
        Ok(())
    }
}
```

## 🚀 Performance Optimization

### Connection Management

#### Producer Reuse

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

// ✅ Good: Reuse producer across the application
struct MessageService {
    producer: Arc<Mutex<StompProducer>>,
}

impl MessageService {
    async fn new(config: Config) -> Result<Self> {
        let producer = StompProducer::new(config).await?;
        Ok(Self {
            producer: Arc::new(Mutex::new(producer)),
        })
    }
    
    async fn send_order(&self, order: &Order) -> Result<()> {
        let message = serde_json::to_string(order)?;
        let mut producer = self.producer.lock().await;
        producer.send_queue("orders", &message).await
    }
    
    async fn send_notification(&self, notification: &str) -> Result<()> {
        let mut producer = self.producer.lock().await;
        producer.send_topic("notifications", notification).await
    }
}

// ❌ Avoid: Creating new producers for each operation
async fn bad_send_order(config: Config, order: &Order) -> Result<()> {
    // This creates a new connection every time!
    let mut producer = StompProducer::new(config).await?;
    let message = serde_json::to_string(order)?;
    producer.send_queue("orders", &message).await
}
```

#### Batch Operations

```rust
// ✅ Good: Process messages in batches when possible
async fn process_order_batch(orders: Vec<Order>, producer: &mut StompProducer) -> Result<()> {
    for order in orders {
        let message = serde_json::to_string(&order)?;
        producer.send_queue("orders", &message).await?;
        
        // Small delay to avoid overwhelming the broker
        tokio::time::sleep(Duration::from_millis(10)).await;
    }
    Ok(())
}

// Process in parallel with limited concurrency
use futures::stream::{self, StreamExt};

async fn process_orders_parallel(orders: Vec<Order>, service: Arc<MessageService>) -> Result<()> {
    const CONCURRENT_LIMIT: usize = 10;
    
    stream::iter(orders)
        .map(|order| {
            let service = service.clone();
            async move {
                service.send_order(&order).await
            }
        })
        .buffer_unordered(CONCURRENT_LIMIT)
        .collect::<Vec<Result<()>>>()
        .await
        .into_iter()
        .collect::<Result<Vec<()>>>()?;
        
    Ok(())
}
```

### Memory Management

#### Avoid Unnecessary Cloning

```rust
// ✅ Good: Use references when possible
async fn process_order(order: &Order) -> Result<OrderResult> {
    validate_order(order)?;  // Pass by reference
    
    let items = &order.items;  // Borrow, don't clone
    for item in items {
        process_item(item).await?;
    }
    
    Ok(OrderResult::success(order.id.clone()))  // Clone only when necessary
}

// ❌ Avoid: Unnecessary clones
async fn bad_process_order(order: Order) -> Result<OrderResult> {
    let cloned_order = order.clone();  // Unnecessary
    validate_order(&cloned_order)?;
    
    let cloned_items = order.items.clone();  // Unnecessary
    for item in cloned_items {
        process_item(&item).await?;
    }
    
    Ok(OrderResult::success(order.id))
}
```

#### Efficient JSON Handling

```rust
use serde_json::Value;

// ✅ Good: Parse only what you need
async fn handle_partial_message(message: String) -> Result<()> {
    // If you only need specific fields, use a minimal struct
    #[derive(Deserialize)]
    struct MessageHeader {
        id: String,
        type_: String,
        #[serde(rename = "type")]
        message_type: String,
    }
    
    let header: MessageHeader = serde_json::from_str(&message)?;
    
    // Process based on message type without parsing full message
    match header.message_type.as_str() {
        "order" => process_order_message(&message).await?,
        "payment" => process_payment_message(&message).await?,
        _ => warn!("Unknown message type: {}", header.message_type),
    }
    
    Ok(())
}

// Use streaming for large messages
async fn handle_large_message(message: String) -> Result<()> {
    // For large JSON, consider streaming parsing
    let mut deserializer = serde_json::Deserializer::from_str(&message);
    let value = Value::deserialize(&mut deserializer)?;
    
    // Process incrementally
    process_json_value(&value).await
}
```

## 🔧 Configuration Best Practices

### Environment-Specific Configurations

```rust
// config/development.yaml
service:
  name: "my-service-dev"
  version: "0.1.0"
  description: "Development environment"

broker:
  host: "localhost"
  heartbeat_secs: 10  # Shorter heartbeat for development

scaling:
  enabled: false  # Disable auto-scaling in dev
  workers:
    all_queues: "1"

logging:
  level: "debug"  # Verbose logging for development

retry:
  max_attempts: 3  # Fail fast in development
  initial_delay_ms: 100
  max_delay_ms: 1000

---

// config/production.yaml
service:
  name: "my-service-prod"
  version: "1.0.0"
  description: "Production environment"

broker:
  host: "${BROKER_HOST}"
  username: "${BROKER_USERNAME}"
  password: "${BROKER_PASSWORD}"
  heartbeat_secs: 30

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "2-10"
    payments: "1-5"

logging:
  level: "info"  # Reduced logging in production

retry:
  max_attempts: -1  # Infinite retries in production
  initial_delay_ms: 1000
  max_delay_ms: 60000
```

### Configuration Validation

```rust
impl Config {
    pub fn validate(&self) -> Result<()> {
        // Validate service configuration
        if self.service.name.is_empty() {
            return Err(anyhow::anyhow!("Service name cannot be empty"));
        }
        
        // Validate broker configuration
        if self.broker.stomp_port == 0 {
            return Err(anyhow::anyhow!("Invalid STOMP port"));
        }
        
        // Validate scaling configuration
        if self.scaling.enabled && self.scaling.workers.is_empty() {
            return Err(anyhow::anyhow!("Auto-scaling enabled but no workers configured"));
        }
        
        // Validate worker ranges
        for (queue_name, worker_config) in &self.scaling.workers {
            if let Err(e) = Self::parse_worker_config(worker_config) {
                return Err(anyhow::anyhow!(
                    "Invalid worker configuration for queue '{}': {}", 
                    queue_name, e
                ));
            }
        }
        
        Ok(())
    }
}

// Use validation in main
#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    config.validate()?;  // Fail early if config is invalid
    
    // Continue with application startup...
    Ok(())
}
```

## 📊 Monitoring and Observability

### Structured Logging

```rust
use tracing::{info, warn, error, debug, instrument};
use serde_json::json;

#[instrument(skip(message), fields(message_len = message.len()))]
async fn process_order(message: String) -> Result<()> {
    debug!("Starting order processing");
    
    let order: Order = serde_json::from_str(&message)
        .map_err(|e| {
            error!("Failed to parse order: {}", e);
            e
        })?;
    
    info!(
        order_id = %order.id,
        customer_id = %order.customer_id,
        total = %order.total,
        "Processing order"
    );
    
    match validate_order(&order).await {
        Ok(()) => {
            info!(order_id = %order.id, "Order validation successful");
        }
        Err(e) => {
            warn!(
                order_id = %order.id,
                error = %e,
                "Order validation failed"
            );
            return Err(e);
        }
    }
    
    // Process order...
    
    info!(
        order_id = %order.id,
        processing_time_ms = %start_time.elapsed().as_millis(),
        "Order processing completed"
    );
    
    Ok(())
}
```

### Metrics Collection

```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;

#[derive(Debug, Default)]
pub struct Metrics {
    pub messages_processed: AtomicU64,
    pub messages_failed: AtomicU64,
    pub processing_time_total: AtomicU64,
}

impl Metrics {
    pub fn record_success(&self, processing_time_ms: u64) {
        self.messages_processed.fetch_add(1, Ordering::Relaxed);
        self.processing_time_total.fetch_add(processing_time_ms, Ordering::Relaxed);
    }
    
    pub fn record_failure(&self) {
        self.messages_failed.fetch_add(1, Ordering::Relaxed);
    }
    
    pub fn get_stats(&self) -> serde_json::Value {
        let processed = self.messages_processed.load(Ordering::Relaxed);
        let failed = self.messages_failed.load(Ordering::Relaxed);
        let total_time = self.processing_time_total.load(Ordering::Relaxed);
        
        json!({
            "messages_processed": processed,
            "messages_failed": failed,
            "success_rate": if processed + failed > 0 {
                processed as f64 / (processed + failed) as f64
            } else { 0.0 },
            "average_processing_time_ms": if processed > 0 {
                total_time as f64 / processed as f64
            } else { 0.0 }
        })
    }
}

// Use metrics in message handlers
async fn handle_with_metrics(message: String, metrics: Arc<Metrics>) -> Result<()> {
    let start = std::time::Instant::now();
    
    match process_message(&message).await {
        Ok(()) => {
            metrics.record_success(start.elapsed().as_millis() as u64);
            Ok(())
        }
        Err(e) => {
            metrics.record_failure();
            Err(e)
        }
    }
}
```

## 🧪 Testing Best Practices

### Unit Testing with Mock Producers

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tokio_test;
    
    // Mock producer for testing
    struct MockProducer {
        sent_messages: Arc<Mutex<Vec<(String, String)>>>,
    }
    
    impl MockProducer {
        fn new() -> Self {
            Self {
                sent_messages: Arc::new(Mutex::new(Vec::new())),
            }
        }
        
        async fn send_queue(&mut self, queue: &str, message: &str) -> Result<()> {
            let mut messages = self.sent_messages.lock().await;
            messages.push((queue.to_string(), message.to_string()));
            Ok(())
        }
        
        async fn get_sent_messages(&self) -> Vec<(String, String)> {
            self.sent_messages.lock().await.clone()
        }
    }
    
    #[tokio::test]
    async fn test_order_processing() {
        let mut mock_producer = MockProducer::new();
        
        let order = Order {
            id: "test-123".to_string(),
            customer_id: "cust-456".to_string(),
            total: 99.99,
            items: vec![],
        };
        
        process_order_with_producer(&order, &mut mock_producer).await.unwrap();
        
        let sent = mock_producer.get_sent_messages().await;
        assert_eq!(sent.len(), 1);
        assert_eq!(sent[0].0, "order_confirmations");
        
        // Verify message content
        let confirmation: serde_json::Value = serde_json::from_str(&sent[0].1).unwrap();
        assert_eq!(confirmation["order_id"], "test-123");
    }
}
```

### Integration Testing with TestContainers

```rust
#[cfg(test)]
mod integration_tests {
    use testcontainers::*;
    
    #[tokio::test]
    async fn test_full_message_flow() {
        // Start ActiveMQ container
        let docker = clients::Cli::default();
        let activemq_container = docker.run(
            images::generic::GenericImage::new("apache/activemq-classic", "latest")
                .with_exposed_port(61613)
                .with_exposed_port(8161)
        );
        
        let port = activemq_container.get_host_port_ipv4(61613);
        
        // Create test configuration
        let mut config = Config::load("test-config.yaml").unwrap();
        config.broker.host = "localhost".to_string();
        config.broker.stomp_port = port;
        
        // Test producer
        let mut producer = StompProducer::new(config.clone()).await.unwrap();
        producer.send_queue("test", "integration test message").await.unwrap();
        
        // Test consumer
        let received = Arc::new(Mutex::new(Vec::new()));
        let received_clone = received.clone();
        
        let listener = StompListener::new(config)
            .add_queue("test", move |msg| {
                let received = received_clone.clone();
                async move {
                    received.lock().await.push(msg);
                    Ok(())
                }
            });
        
        let handle = listener.run_background();
        
        // Wait for message processing
        tokio::time::sleep(Duration::from_secs(2)).await;
        
        handle.shutdown();
        
        let messages = received.lock().await;
        assert_eq!(messages.len(), 1);
        assert_eq!(messages[0], "integration test message");
    }
}
```

---

← **Previous**: [Examples and Usage](Examples-and-Usage.md) | **Next**: [Multi-Broker Support](Multi-Broker-Support.md) →