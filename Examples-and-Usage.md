# Examples and Usage

Comprehensive examples demonstrating real-world usage patterns of the STOMP ActiveMQ Autoscale library. All examples are based on the `stomp-basic-examples` from the examples directory.

## 🎯 Complete Working Example

This example demonstrates all major features including producers, consumers, JMS headers, and graceful shutdown.

### Complete Example Code

```rust
// examples/stomp-basic-examples/src/main.rs
use anyhow::Result;
use std::collections::HashMap;
use stomp_activemq_autoscale::{
    config::Config,
    stomp_producer::StompProducer,
    stomp_listener::StompListener,
};
use tracing::info;
use tokio::time::Duration;

// Custom handler for processing notification messages
async fn handle_notification_message(message: String) -> Result<()> {
    info!("🔔 Processing NOTIFICATION: {}", message);
    // Simulate some processing time
    tokio::time::sleep(Duration::from_millis(50)).await;
    Ok(())
}

// Custom handler for processing API request messages
async fn handle_api_request_message(message: String) -> Result<()> {
    info!("🌐 Processing API REQUEST: {}", message);
    // Simulate API processing
    tokio::time::sleep(Duration::from_millis(200)).await;
    Ok(())
}

// Custom handler for processing general messages
async fn handle_general_message(message: String) -> Result<()> {
    info!("🛒 Processing GENERAL: {}", message);
    // Simulate some processing time
    tokio::time::sleep(Duration::from_millis(1)).await;
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    // Initialize logging first
    tracing_subscriber::fmt()
        .with_env_filter(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| "info".into()),
        )
        .with_target(false)
        .with_thread_ids(false)
        .with_line_number(false)
        .init();
    
    info!("🚀 Starting STOMP Basic Example Application");
    
    // Load configuration from parent directory
    let config = Config::load("config.yaml")?;
    
    // Display startup information
    info!("📋 Service: {} v{}", config.service.name, config.service.version);
    info!("🔗 Broker: {}:{}", config.broker.host, config.broker.stomp_port);
    
    // 1. Create StompProducer (efficient connection reuse)
    let mut stomp_producer = StompProducer::new(config.clone()).await?;
    info!("✅ StompProducer initialized");
    
    // 2. Create StompListener with message handlers and graceful shutdown support
    let stomp_listener = StompListener::new(config.clone())
        .add_queue("default", handle_general_message)
        .add_queue("errorsx", handle_general_message)
        .add_queue("api_requests", handle_api_request_message)
        .add_topic("notifications", handle_notification_message);
    
    info!("✅ StompListener initialized with handlers");
    
    // Start listener with graceful shutdown handle
    let shutdown_handle = stomp_listener.run_background();
    info!("🚀 StompListener started with graceful shutdown support");
    
    // Wait a bit for listener to be ready
    tokio::time::sleep(Duration::from_secs(2)).await;
    
    // 3. Send messages to queues (reuses same connection)
    info!("📤 Sending messages to queues...");
    stomp_producer.send_queue("default", "Hello from basic example queue!").await?;
    stomp_producer.send_queue("api_requests", "API request from basic example").await?;
    stomp_producer.send_queue("errorsx", "Error handling test from basic").await?;
    
    // 3.1. Send messages to queues with custom headers
    info!("📤 Sending messages to queues with JMS standard headers...");
    let mut headers = HashMap::new();
    headers.insert("content-type".to_string(), "application/json".to_string());
    headers.insert("JMSPriority".to_string(), "5".to_string());
    headers.insert("JMSDeliveryMode".to_string(), "PERSISTENT".to_string());
    headers.insert("JMSCorrelationID".to_string(), "basic-example-001".to_string());
    
    stomp_producer.send_queue_with_headers("default", 
        r#"{"type": "json", "message": "Hello with JMS headers!"}"#, 
        headers.clone()).await?;
    
    headers.insert("JMSPriority".to_string(), "3".to_string());
    headers.insert("JMSCorrelationID".to_string(), "api-request-12345".to_string());
    headers.insert("JMSType".to_string(), "api_request".to_string());
    stomp_producer.send_queue_with_headers("api_requests", 
        r#"{"api": "user_info", "id": 12345}"#, 
        headers.clone()).await?;
    
    // 4. Send messages to topics (reuses same connection)
    info!("📤 Sending messages to topics...");
    stomp_producer.send_topic("notifications", "Hello from basic example topic!").await?;
    stomp_producer.send_topic("notifications", "Another notification from basic").await?;
    
    // 4.1. Send messages to topics with custom headers
    info!("📤 Sending messages to topics with JMS standard headers...");
    let mut topic_headers = HashMap::new();
    topic_headers.insert("content-type".to_string(), "text/plain".to_string());
    topic_headers.insert("JMSPriority".to_string(), "9".to_string()); // High priority
    topic_headers.insert("JMSDeliveryMode".to_string(), "PERSISTENT".to_string());
    topic_headers.insert("JMSType".to_string(), "notification".to_string());
    topic_headers.insert("JMSTimestamp".to_string(), chrono::Utc::now().timestamp_millis().to_string());
    
    stomp_producer.send_topic_with_headers("notifications", 
        "Urgent notification with JMS headers and timestamp!", 
        topic_headers).await?;
    
    info!("📤 All messages sent successfully");
    
    // Send additional messages with mixed JMS header usage
    info!("📤 Sending additional messages with mixed JMS header usage...");
    for i in 1..=3 {
        // Send some messages without headers
        stomp_producer.send_queue("default", &format!("Basic batch message {}", i)).await?;
        
        // Send some messages with JMS headers
        if i % 2 == 0 {
            let mut batch_headers = HashMap::new();
            batch_headers.insert("JMSCorrelationID".to_string(), format!("batch-{}", i));
            batch_headers.insert("JMSPriority".to_string(), "4".to_string());
            batch_headers.insert("JMSDeliveryMode".to_string(), "NON_PERSISTENT".to_string());
            batch_headers.insert("sequence".to_string(), i.to_string());
            
            stomp_producer.send_queue_with_headers("default", 
                &format!("Batch message {} with JMS headers", i), 
                batch_headers).await?;
        }
        
        tokio::time::sleep(Duration::from_millis(500)).await;
    }
    
    // Optional: explicitly disconnect when done
    stomp_producer.disconnect().await?;
    info!("🔌 StompProducer disconnected");
    
    info!("🎉 Basic example completed successfully");
    
    // Setup graceful shutdown
    info!("⏳ Application running... Press Ctrl+C to shutdown gracefully");
    
    // Wait for shutdown signal and handle graceful shutdown
    tokio::select! {
        _ = tokio::signal::ctrl_c() => {
            info!("🛑 Ctrl+C received, initiating graceful shutdown...");
            
            // Use the new graceful shutdown functionality
            match shutdown_handle.shutdown_and_wait().await {
                Ok(()) => info!("✅ Service shut down gracefully"),
                Err(e) => info!("⚠️ Error during shutdown: {}", e),
            }
        }
    }
    
    info!("👋 Application shutdown complete");
    Ok(())
}
```

### Running the Complete Example

```bash
cd examples/stomp-basic-examples
cargo run
```

## 🔧 Configuration Example

The complete example uses this configuration:

```yaml
# config.yaml
service:
  name: "stomp-basic-example"
  version: "0.1.0"
  description: "Basic STOMP messaging example"

broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 30
  broker_name: "localhost"

destinations:
  queues:
    default: "/queue/demo"
    api_requests: "/queue/api.requests"
    errorsx: "/queue/errors"
  topics:
    notifications: "/topic/notifications"

scaling:
  enabled: true
  interval_secs: 5
  workers:
    default: "1-2"
    api_requests: "1"
    errorsx: "1"

consumers:
  ack_mode: "client_individual"

logging:
  level: "info"
  output: "stdout"

shutdown:
  timeout_secs: 30
  grace_period_secs: 5

retry:
  max_attempts: -1
  initial_delay_ms: 1000
  max_delay_ms: 30000
  backoff_multiplier: 2.0
```

## 📤 Producer Examples

### Simple Message Producer

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    let mut producer = StompProducer::new(config).await?;
    
    // Send to queue
    producer.send_queue("orders", "New order: laptop").await?;
    
    // Send to topic  
    producer.send_topic("notifications", "Order received").await?;
    
    Ok(())
}
```

### Batch Message Sending

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};
use anyhow::Result;

async fn send_batch_orders(producer: &mut StompProducer) -> Result<()> {
    let orders = vec![
        "Order 1: Book - $15.99",
        "Order 2: Coffee - $4.50", 
        "Order 3: Laptop - $899.99",
    ];
    
    for (i, order) in orders.iter().enumerate() {
        // Add sequence information
        let message = format!("Batch {}: {}", i + 1, order);
        producer.send_queue("orders", &message).await?;
        
        // Small delay between messages
        tokio::time::sleep(tokio::time::Duration::from_millis(100)).await;
    }
    
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    let mut producer = StompProducer::new(config).await?;
    
    send_batch_orders(&mut producer).await?;
    
    Ok(())
}
```

### JMS Headers Examples

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};
use std::collections::HashMap;
use anyhow::Result;

async fn send_priority_message(producer: &mut StompProducer) -> Result<()> {
    let mut headers = HashMap::new();
    
    // High priority urgent message
    headers.insert("JMSPriority".to_string(), "9".to_string());
    headers.insert("JMSDeliveryMode".to_string(), "PERSISTENT".to_string());
    headers.insert("JMSType".to_string(), "urgent_alert".to_string());
    headers.insert("content-type".to_string(), "application/json".to_string());
    
    let urgent_message = r#"{
        "alert_type": "system_down",
        "severity": "critical",
        "timestamp": "2024-01-01T10:00:00Z"
    }"#;
    
    producer.send_queue_with_headers("alerts", urgent_message, headers).await?;
    Ok(())
}

async fn send_correlated_messages(producer: &mut StompProducer) -> Result<()> {
    let correlation_id = uuid::Uuid::new_v4().to_string();
    
    // Send request message
    let mut request_headers = HashMap::new();
    request_headers.insert("JMSCorrelationID".to_string(), correlation_id.clone());
    request_headers.insert("JMSType".to_string(), "payment_request".to_string());
    request_headers.insert("JMSPriority".to_string(), "5".to_string());
    
    producer.send_queue_with_headers(
        "payment_requests",
        r#"{"amount": 100.00, "currency": "USD"}"#,
        request_headers
    ).await?;
    
    // Send response message with same correlation ID
    let mut response_headers = HashMap::new();
    response_headers.insert("JMSCorrelationID".to_string(), correlation_id);
    response_headers.insert("JMSType".to_string(), "payment_response".to_string());
    
    producer.send_queue_with_headers(
        "payment_responses",
        r#"{"status": "approved", "transaction_id": "tx_123"}"#,
        response_headers
    ).await?;
    
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    let mut producer = StompProducer::new(config).await?;
    
    send_priority_message(&mut producer).await?;
    send_correlated_messages(&mut producer).await?;
    
    Ok(())
}
```

## 📥 Consumer Examples

### Basic Message Consumer

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use anyhow::Result;

async fn process_order(message: String) -> Result<()> {
    println!("📦 New order: {}", message);
    
    // Simulate order processing
    tokio::time::sleep(tokio::time::Duration::from_millis(500)).await;
    
    println!("✅ Order processed successfully");
    Ok(())
}

async fn handle_notification(message: String) -> Result<()> {
    println!("🔔 Notification: {}", message);
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("orders", process_order)
        .add_topic("notifications", handle_notification);
    
    // Run until Ctrl+C
    listener.run().await
}
```

### Advanced Consumer with Error Recovery

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use anyhow::{Result, Context};
use tracing::{info, warn, error};
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize)]
struct Order {
    id: String,
    customer: String,
    items: Vec<OrderItem>,
    total: f64,
}

#[derive(Deserialize, Serialize)]
struct OrderItem {
    name: String,
    price: f64,
    quantity: u32,
}

async fn process_order_with_retry(message: String) -> Result<()> {
    info!("📦 Processing order message: {}", message);
    
    // Parse the order
    let order: Order = serde_json::from_str(&message)
        .context("Failed to parse order JSON")?;
    
    // Validate order
    if order.total <= 0.0 {
        return Err(anyhow::anyhow!("Invalid order total: {}", order.total));
    }
    
    if order.items.is_empty() {
        return Err(anyhow::anyhow!("Order has no items"));
    }
    
    // Process each item
    for item in &order.items {
        match process_order_item(item).await {
            Ok(_) => info!("✅ Processed item: {}", item.name),
            Err(e) => {
                error!("❌ Failed to process item {}: {}", item.name, e);
                // For critical errors, fail the entire order
                return Err(e.context(format!("Item processing failed: {}", item.name)));
            }
        }
    }
    
    // Finalize order
    match finalize_order(&order).await {
        Ok(_) => info!("🎉 Order {} completed successfully", order.id),
        Err(e) => {
            error!("❌ Order {} finalization failed: {}", order.id, e);
            return Err(e);
        }
    }
    
    Ok(())
}

async fn process_order_item(item: &OrderItem) -> Result<()> {
    // Simulate item processing that might fail
    if item.name.contains("unavailable") {
        return Err(anyhow::anyhow!("Item {} is unavailable", item.name));
    }
    
    // Simulate processing time based on item complexity
    let processing_time = (item.price / 10.0) as u64;
    tokio::time::sleep(tokio::time::Duration::from_millis(processing_time)).await;
    
    Ok(())
}

async fn finalize_order(order: &Order) -> Result<()> {
    info!("💾 Finalizing order {}", order.id);
    
    // Simulate database save
    tokio::time::sleep(tokio::time::Duration::from_millis(200)).await;
    
    // Simulate potential failure
    if order.total > 1000.0 {
        // High value orders might need manual approval
        warn!("High value order {} requires manual approval", order.id);
    }
    
    Ok(())
}

async fn handle_system_alert(message: String) -> Result<()> {
    info!("🚨 System alert: {}", message);
    
    // System alerts should never fail processing
    if let Err(e) = process_alert(&message).await {
        warn!("Alert processing issue (non-critical): {}", e);
        // Don't return error - we don't want to NACK system alerts
    }
    
    Ok(())
}

async fn process_alert(alert: &str) -> Result<()> {
    // Alert processing logic
    tokio::time::sleep(tokio::time::Duration::from_millis(50)).await;
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    // Initialize structured logging
    tracing_subscriber::fmt()
        .with_env_filter("info")
        .init();
    
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("orders", process_order_with_retry)
        .add_topic("system_alerts", handle_system_alert);
    
    info!("🚀 Starting order processing service...");
    listener.run().await
}
```

## 🛡️ Graceful Shutdown Examples

### Simple Graceful Shutdown

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("tasks", |msg| async {
            println!("Processing: {}", msg);
            tokio::time::sleep(tokio::time::Duration::from_secs(2)).await;
            Ok(())
        });
    
    let shutdown_handle = listener.run_background();
    
    // Wait for shutdown signal
    tokio::signal::ctrl_c().await?;
    println!("🛑 Shutdown requested");
    
    // Wait for graceful shutdown
    shutdown_handle.shutdown_and_wait().await?;
    println!("✅ Shutdown complete");
    
    Ok(())
}
```

### Advanced Shutdown with Multiple Signals

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use tokio::signal;
use anyhow::Result;

async fn wait_for_shutdown_signal() {
    let ctrl_c = async {
        signal::ctrl_c()
            .await
            .expect("Failed to install Ctrl+C handler");
    };

    #[cfg(unix)]
    let terminate = async {
        signal::unix::signal(signal::unix::SignalKind::terminate())
            .expect("Failed to install signal handler")
            .recv()
            .await;
    };

    #[cfg(not(unix))]
    let terminate = std::future::pending::<()>();

    tokio::select! {
        _ = ctrl_c => {
            println!("🛑 Ctrl+C received");
        }
        _ = terminate => {
            println!("🛑 SIGTERM received");
        }
    }
}

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("long_tasks", |msg| async {
            println!("⏳ Starting long task: {}", msg);
            tokio::time::sleep(tokio::time::Duration::from_secs(10)).await;
            println!("✅ Long task completed: {}", msg);
            Ok(())
        });
    
    let shutdown_handle = listener.run_background();
    
    println!("🚀 Service started. Send SIGTERM or Ctrl+C to shutdown.");
    
    // Wait for any shutdown signal
    wait_for_shutdown_signal().await;
    
    println!("📞 Initiating graceful shutdown...");
    
    // Set a reasonable timeout for shutdown
    match tokio::time::timeout(
        tokio::time::Duration::from_secs(30),
        shutdown_handle.shutdown_and_wait()
    ).await {
        Ok(Ok(())) => println!("✅ Service shut down gracefully"),
        Ok(Err(e)) => eprintln!("⚠️ Shutdown error: {}", e),
        Err(_) => eprintln!("⏱️ Shutdown timeout - forcing exit"),
    }
    
    Ok(())
}
```

## 🔄 Auto-Reconnect Example

The library handles reconnection automatically, but you can monitor connection status:

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};
use anyhow::Result;
use tracing::{info, warn};

#[tokio::main]
async fn main() -> Result<()> {
    tracing_subscriber::init();
    
    let config = Config::load("config.yaml")?;
    let mut producer = StompProducer::new(config).await?;
    
    // Send messages in a loop - the library handles reconnection
    for i in 1..=100 {
        match producer.send_queue("test", &format!("Message {}", i)).await {
            Ok(()) => info!("✅ Sent message {}", i),
            Err(e) => {
                warn!("⚠️ Failed to send message {}: {}", i, e);
                // The library will automatically retry with exponential backoff
                // We just continue with the next message
            }
        }
        
        tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
    }
    
    Ok(())
}
```

## 🎯 Complete Production Example

Here's a production-ready example combining all patterns:

```rust
use stomp_activemq_autoscale::{
    config::Config,
    stomp_producer::StompProducer,
    stomp_listener::StompListener,
};
use anyhow::{Result, Context};
use tracing::{info, warn, error, instrument};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;

#[derive(Deserialize)]
struct PaymentRequest {
    id: String,
    amount: f64,
    currency: String,
    customer_id: String,
}

#[derive(Serialize)]
struct PaymentResult {
    request_id: String,
    status: String,
    transaction_id: Option<String>,
    error: Option<String>,
}

struct PaymentService {
    producer: Arc<Mutex<StompProducer>>,
}

impl PaymentService {
    async fn new(config: Config) -> Result<Self> {
        let producer = StompProducer::new(config).await?;
        Ok(Self {
            producer: Arc::new(Mutex::new(producer)),
        })
    }
    
    #[instrument(skip(self))]
    async fn process_payment(&self, message: String) -> Result<()> {
        info!("💳 Processing payment request");
        
        // Parse payment request
        let payment: PaymentRequest = serde_json::from_str(&message)
            .context("Failed to parse payment request")?;
        
        info!("Payment ID: {} Amount: {} {}", 
              payment.id, payment.amount, payment.currency);
        
        // Process payment (simulate)
        let result = self.simulate_payment_processing(&payment).await;
        
        // Send result
        self.send_payment_result(&payment, result).await
            .context("Failed to send payment result")?;
        
        Ok(())
    }
    
    async fn simulate_payment_processing(&self, payment: &PaymentRequest) -> Result<String> {
        // Simulate processing time
        tokio::time::sleep(tokio::time::Duration::from_millis(500)).await;
        
        // Simulate payment validation
        if payment.amount <= 0.0 {
            return Err(anyhow::anyhow!("Invalid payment amount"));
        }
        
        if payment.amount > 10000.0 {
            return Err(anyhow::anyhow!("Amount exceeds limit"));
        }
        
        // Simulate success
        Ok(format!("tx_{}", uuid::Uuid::new_v4().simple()))
    }
    
    async fn send_payment_result(&self, payment: &PaymentRequest, result: Result<String>) -> Result<()> {
        let mut producer = self.producer.lock().await;
        
        let payment_result = match result {
            Ok(tx_id) => PaymentResult {
                request_id: payment.id.clone(),
                status: "approved".to_string(),
                transaction_id: Some(tx_id),
                error: None,
            },
            Err(e) => PaymentResult {
                request_id: payment.id.clone(),
                status: "rejected".to_string(),
                transaction_id: None,
                error: Some(e.to_string()),
            },
        };
        
        let result_json = serde_json::to_string(&payment_result)?;
        
        // Send result with correlation ID
        let mut headers = std::collections::HashMap::new();
        headers.insert("JMSCorrelationID".to_string(), payment.id.clone());
        headers.insert("content-type".to_string(), "application/json".to_string());
        
        producer.send_queue_with_headers("payment_results", &result_json, headers).await?;
        
        info!("📤 Payment result sent for {}", payment.id);
        Ok(())
    }
    
    #[instrument]
    async fn handle_notification(&self, message: String) -> Result<()> {
        info!("🔔 System notification: {}", message);
        // Process notifications without failing
        Ok(())
    }
}

#[tokio::main]
async fn main() -> Result<()> {
    // Initialize structured logging
    tracing_subscriber::fmt()
        .with_env_filter(
            tracing_subscriber::EnvFilter::from_default_env()
                .add_directive("payment_service=info".parse().unwrap())
        )
        .json()
        .init();
    
    info!("🚀 Starting Payment Processing Service");
    
    let config = Config::load("config.yaml")?;
    let service = Arc::new(PaymentService::new(config.clone()).await?);
    
    // Clone service for handlers
    let payment_service = service.clone();
    let notification_service = service.clone();
    
    let listener = StompListener::new(config)
        .add_queue("payment_requests", move |msg| {
            let service = payment_service.clone();
            async move { service.process_payment(msg).await }
        })
        .add_topic("system_notifications", move |msg| {
            let service = notification_service.clone();
            async move { service.handle_notification(msg).await }
        });
    
    let shutdown_handle = listener.run_background();
    
    info!("✅ Payment service started successfully");
    
    // Wait for shutdown signal
    tokio::signal::ctrl_c().await?;
    info!("🛑 Shutdown signal received");
    
    // Graceful shutdown with timeout
    match tokio::time::timeout(
        tokio::time::Duration::from_secs(45),
        shutdown_handle.shutdown_and_wait()
    ).await {
        Ok(Ok(())) => info!("✅ Payment service shut down gracefully"),
        Ok(Err(e)) => error!("❌ Shutdown error: {}", e),
        Err(_) => warn!("⏱️ Shutdown timeout"),
    }
    
    info!("👋 Payment service stopped");
    Ok(())
}
```

## 🔧 Running the Examples

### Prerequisites

1. **Start ActiveMQ**:
   ```bash
   docker run -d --name activemq -p 61613:61613 -p 8161:8161 apache/activemq-classic:latest
   ```

2. **Create configuration file** (`config.yaml`) as shown above

3. **Run examples**:
   ```bash
   cd examples/stomp-basic-examples
   cargo run
   ```

### Environment Variables

For production, use environment variables:

```bash
export STOMP_USERNAME=production_user
export STOMP_PASSWORD=secure_password
export BROKER_HOST=prod-broker.company.com
cargo run
```

---

← **Previous**: [API Documentation](API-Documentation.md) | **Next**: [Best Practices](Best-Practices.md) →