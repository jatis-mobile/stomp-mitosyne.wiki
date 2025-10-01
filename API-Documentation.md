# API Documentation

Complete API reference for the STOMP ActiveMQ Autoscale library. This page covers all public APIs, data structures, and usage patterns.

## 📚 Core Components

### High-Level API Overview

```rust
use stomp_activemq_autoscale::{
    config::Config,                      // Configuration management
    stomp_producer::StompProducer,       // Message publishing
    stomp_listener::StompListener,       // Message consumption
    stomp_listener_handle::StompListenerHandle, // Graceful shutdown
};
```

## 🔧 Configuration API

### `Config` Struct

Central configuration management with YAML loading and validation.

```rust
use stomp_activemq_autoscale::config::Config;

impl Config {
    /// Load configuration from YAML file
    pub fn load(path: &str) -> Result<Self>;
    
    /// Get broker credentials
    pub fn get_credentials(&self) -> Option<(String, String)>;
    
    /// Get heartbeat settings (in milliseconds)
    pub fn get_heartbeat_ms(&self) -> (u32, u32);
    
    /// Get queue configuration by name
    pub fn get_queue_config(&self, name: &str) -> Option<&String>;
    
    /// Get topic configuration by name
    pub fn get_topic_config(&self, name: &str) -> Option<&String>;
    
    /// Check if auto-scaling is enabled
    pub fn is_auto_scaling_enabled(&self) -> bool;
    
    /// Get worker scaling configuration for a queue
    pub fn get_queue_worker_range(&self, queue_name: &str) -> Option<WorkerRange>;
    
    /// Get all configured queue names
    pub fn get_all_queue_names(&self) -> Vec<String>;
    
    /// Get all configured topic names
    pub fn get_all_topic_names(&self) -> Vec<String>;
}
```

### Usage Example

```rust
use stomp_activemq_autoscale::config::Config;
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    // Load configuration
    let config = Config::load("config.yaml")?;
    
    // Access configuration
    println!("Service: {}", config.service.name);
    println!("Broker: {}:{}", config.broker.host, config.broker.stomp_port);
    
    // Check queue configuration
    if let Some(orders_path) = config.get_queue_config("orders") {
        println!("Orders queue path: {}", orders_path);
    }
    
    // Check auto-scaling settings
    if let Some(worker_range) = config.get_queue_worker_range("orders") {
        println!("Orders workers: {}-{}", worker_range.min, worker_range.max);
    }
    
    Ok(())
}
```

## 📤 Producer API

### `StompProducer` Struct

High-performance message producer with connection reuse and JMS header support.

```rust
use stomp_activemq_autoscale::stomp_producer::StompProducer;
use std::collections::HashMap;

impl StompProducer {
    /// Create new producer with configuration
    pub async fn new(config: Config) -> Result<Self>;
    
    /// Send message to queue (without headers)
    pub async fn send_queue(&mut self, queue_name: &str, message: &str) -> Result<()>;
    
    /// Send message to queue with custom headers
    pub async fn send_queue_with_headers(
        &mut self, 
        queue_name: &str, 
        message: &str, 
        headers: HashMap<String, String>
    ) -> Result<()>;
    
    /// Send message to topic (without headers)
    pub async fn send_topic(&mut self, topic_name: &str, message: &str) -> Result<()>;
    
    /// Send message to topic with custom headers
    pub async fn send_topic_with_headers(
        &mut self, 
        topic_name: &str, 
        message: &str, 
        headers: HashMap<String, String>
    ) -> Result<()>;
    
    /// Disconnect and cleanup (optional)
    pub async fn disconnect(&mut self) -> Result<()>;
}
```

### Destination Name Handling

The library automatically handles legacy `/queue/` and `/topic/` prefixes:

```rust
// All of these are equivalent:
producer.send_queue("/queue/orders", "message").await?;    // Legacy format
producer.send_queue("orders", "message").await?;           // Clean format (recommended)

// The library normalizes destination names automatically:
use stomp_activemq_autoscale::utils::normalize_destination_name;
assert_eq!(normalize_destination_name("/queue/orders"), "orders");
assert_eq!(normalize_destination_name("/topic/events"), "events");
```

**Note**: For optimal cross-broker compatibility, use clean destination names without prefixes. The library will add appropriate prefixes internally based on the broker type.

### Producer Examples

#### Basic Usage

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    let mut producer = StompProducer::new(config).await?;
    
    // Simple message sending
    producer.send_queue("orders", "Order #12345").await?;
    producer.send_topic("events", "Order created").await?;
    
    // Cleanup (optional - happens automatically on drop)
    producer.disconnect().await?;
    Ok(())
}
```

#### Advanced Usage with JMS Headers

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};
use std::collections::HashMap;
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    let mut producer = StompProducer::new(config).await?;
    
    // Create JMS headers for reliable delivery
    let mut headers = HashMap::new();
    headers.insert("content-type".to_string(), "application/json".to_string());
    headers.insert("JMSPriority".to_string(), "5".to_string());
    headers.insert("JMSDeliveryMode".to_string(), "PERSISTENT".to_string());
    headers.insert("JMSCorrelationID".to_string(), "order-12345".to_string());
    headers.insert("JMSType".to_string(), "order_event".to_string());
    
    // Send with headers
    producer.send_queue_with_headers(
        "priority_orders", 
        r#"{"order_id": 12345, "customer": "john@example.com", "total": 299.99}"#,
        headers.clone()
    ).await?;
    
    // Send urgent notification
    headers.insert("JMSPriority".to_string(), "9".to_string()); // Highest priority
    headers.insert("JMSTimestamp".to_string(), 
        chrono::Utc::now().timestamp_millis().to_string());
    
    producer.send_topic_with_headers(
        "alerts",
        "High-value order received",
        headers
    ).await?;
    
    Ok(())
}
```

### JMS Standard Headers

The library supports standard JMS headers:

| Header | Type | Description | Example Values |
|--------|------|-------------|----------------|
| `JMSPriority` | `String` | Message priority (0-9) | `"0"` (lowest) to `"9"` (highest) |
| `JMSDeliveryMode` | `String` | Delivery persistence | `"PERSISTENT"`, `"NON_PERSISTENT"` |
| `JMSCorrelationID` | `String` | Correlation identifier | `"request-12345"`, `"batch-001"` |
| `JMSType` | `String` | Message type | `"order_created"`, `"payment_processed"` |
| `JMSTimestamp` | `String` | Message timestamp (ms) | `"1640995200000"` |
| `content-type` | `String` | Content MIME type | `"application/json"`, `"text/plain"` |

## 📥 Consumer API

### `StompListener` Struct

Flexible message consumer with builder pattern and graceful shutdown support.

```rust
use stomp_activemq_autoscale::stomp_listener::StompListener;
use std::future::Future;
use anyhow::Result;

impl StompListener {
    /// Create new listener with configuration
    pub fn new(config: Config) -> Self;
    
    /// Add queue message handler (builder pattern)
    pub fn add_queue<F, Fut>(self, queue_name: &str, handler: F) -> Self
    where
        F: Fn(String) -> Fut + Send + Sync + 'static,
        Fut: Future<Output = Result<()>> + Send + 'static;
    
    /// Add topic message handler (builder pattern)
    pub fn add_topic<F, Fut>(self, topic_name: &str, handler: F) -> Self
    where
        F: Fn(String) -> Fut + Send + Sync + 'static,
        Fut: Future<Output = Result<()>> + Send + 'static;
    
    /// Run listener (blocking)
    pub async fn run(self) -> Result<()>;
    
    /// Run listener in background with shutdown handle
    pub fn run_background(self) -> StompListenerHandle;
}
```

### Consumer Examples

#### Basic Consumer

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use anyhow::Result;

async fn handle_order(message: String) -> Result<()> {
    println!("📦 Processing order: {}", message);
    
    // Parse message (example with serde_json)
    let order: serde_json::Value = serde_json::from_str(&message)?;
    
    // Process the order
    println!("Order ID: {}", order["order_id"]);
    
    // Simulate processing time
    tokio::time::sleep(tokio::time::Duration::from_millis(100)).await;
    
    Ok(())
}

async fn handle_notification(message: String) -> Result<()> {
    println!("🔔 Notification: {}", message);
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    
    // Build listener with handlers
    let listener = StompListener::new(config)
        .add_queue("orders", handle_order)
        .add_topic("notifications", handle_notification);
    
    // Run (blocks until shutdown)
    listener.run().await?;
    Ok(())
}
```

#### Advanced Consumer with Error Handling

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use anyhow::{Result, Context};
use tracing::{info, warn, error};

async fn process_payment(message: String) -> Result<()> {
    info!("💳 Processing payment: {}", message);
    
    // Parse message
    let payment: Payment = serde_json::from_str(&message)
        .context("Failed to parse payment message")?;
    
    // Validate payment
    if payment.amount <= 0.0 {
        return Err(anyhow::anyhow!("Invalid payment amount: {}", payment.amount));
    }
    
    // Process payment (could fail)
    match process_payment_external(&payment).await {
        Ok(_) => info!("✅ Payment processed: {}", payment.id),
        Err(e) => {
            error!("❌ Payment failed: {} - {}", payment.id, e);
            // Could send to DLQ or retry queue here
            return Err(e);
        }
    }
    
    Ok(())
}

async fn handle_system_event(message: String) -> Result<()> {
    info!("🔧 System event: {}", message);
    
    // System events should never fail processing
    if let Err(e) = process_system_event(&message).await {
        warn!("System event processing failed but continuing: {}", e);
        // Don't return error - we don't want to reject system events
    }
    
    Ok(())
}

#[tokio::main]
async fn main() -> Result<()> {
    tracing_subscriber::init();
    
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("payments", process_payment)
        .add_topic("system_events", handle_system_event);
    
    listener.run().await
}

#[derive(serde::Deserialize)]
struct Payment {
    id: String,
    amount: f64,
    currency: String,
}
```

## 🛡️ Graceful Shutdown API

### `StompListenerHandle` Struct

Handle for controlling listener lifecycle and graceful shutdown.

```rust
use stomp_activemq_autoscale::stomp_listener_handle::StompListenerHandle;

impl StompListenerHandle {
    /// Send shutdown signal (non-blocking)
    pub fn shutdown(&self);
    
    /// Send shutdown signal and wait for completion
    pub async fn shutdown_and_wait(self) -> Result<()>;
}
```

### Shutdown Examples

#### Simple Shutdown

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("orders", |msg| async {
            println!("Processing: {}", msg);
            Ok(())
        });
    
    // Start in background
    let shutdown_handle = listener.run_background();
    
    // Wait for Ctrl+C
    tokio::signal::ctrl_c().await?;
    println!("🛑 Shutdown requested...");
    
    // Gracefully shutdown and wait for completion
    shutdown_handle.shutdown_and_wait().await?;
    println!("✅ Shutdown complete");
    
    Ok(())
}
```

#### Advanced Shutdown with Timeout

```rust
use stomp_activemq_autoscale::{config::Config, stomp_listener::StompListener};
use tokio::time::{timeout, Duration};
use anyhow::Result;

#[tokio::main] 
async fn main() -> Result<()> {
    let config = Config::load("config.yaml")?;
    
    let listener = StompListener::new(config)
        .add_queue("long_running_tasks", |msg| async {
            // Simulate long-running task
            tokio::time::sleep(Duration::from_secs(10)).await;
            println!("Completed: {}", msg);
            Ok(())
        });
    
    let shutdown_handle = listener.run_background();
    
    // Wait for shutdown signals
    tokio::select! {
        _ = tokio::signal::ctrl_c() => {
            println!("🛑 Ctrl+C received");
        }
        _ = tokio::signal::terminate() => {
            println!("🛑 SIGTERM received");
        }
    }
    
    // Attempt graceful shutdown with timeout
    println!("Shutting down gracefully...");
    match timeout(Duration::from_secs(30), shutdown_handle.shutdown_and_wait()).await {
        Ok(Ok(())) => println!("✅ Graceful shutdown completed"),
        Ok(Err(e)) => println!("⚠️ Shutdown error: {}", e),
        Err(_) => println!("⏱️ Shutdown timeout - some tasks may have been cancelled"),
    }
    
    Ok(())
}
```

## 📊 Error Handling

### Error Types

The library uses `anyhow::Result` for error handling:

```rust
use anyhow::{Result, Context};

// Configuration errors
let config = Config::load("config.yaml")
    .context("Failed to load configuration")?;

// Connection errors  
let mut producer = StompProducer::new(config).await
    .context("Failed to create STOMP producer")?;

// Message sending errors
producer.send_queue("orders", "test message").await
    .context("Failed to send message to orders queue")?;
```

### Common Error Scenarios

| Error Type | Cause | Solution |
|------------|--------|----------|
| Configuration | Invalid YAML, missing fields | Check config file syntax and required fields |
| Connection | Broker unreachable, auth failure | Verify broker settings and credentials |
| Message Send | Queue doesn't exist, broker full | Check destination configuration |
| Message Process | Handler function error | Implement proper error handling in handlers |

## 🔄 Connection Management

### Automatic Reconnection

The library handles connection failures automatically:

- **Exponential Backoff**: Retry delays increase exponentially
- **Infinite Retries**: By default, never gives up reconnecting
- **Transparent**: Reconnection happens behind the scenes
- **Configurable**: Retry behavior can be customized

```rust
// Configure retry behavior
retry:
  max_attempts: -1        # Infinite retries
  initial_delay_ms: 1000  # Start with 1 second
  max_delay_ms: 30000     # Cap at 30 seconds
  backoff_multiplier: 2.0 # Double each time
```

### Connection Pooling

Producers automatically reuse connections:

```rust
let mut producer = StompProducer::new(config).await?;

// All these calls reuse the same connection
producer.send_queue("queue1", "message1").await?;
producer.send_queue("queue2", "message2").await?;
producer.send_topic("topic1", "message3").await?;
```

## 🎛️ Advanced Configuration

### Worker Auto-Scaling

Configure automatic worker scaling based on queue depth:

```rust
// In config.yaml
scaling:
  enabled: true
  interval_secs: 5
  workers:
    high_load_queue: "2-10"    # Scale between 2-10 workers
    steady_queue: "3"          # Fixed 3 workers
    burst_queue: "1-20"        # Handle traffic bursts
```

### Multiple Brokers

While the current version focuses on single broker connections, the architecture supports future multi-broker capabilities through configuration:

```rust
// Future multi-broker support structure
let config = Config::load("config.yaml")?;
println!("Connected to: {}", config.broker.host);
```

## 📝 Best Practices

### Producer Patterns

1. **Reuse Producers**: Create one producer per application
2. **Connection Cleanup**: Use `disconnect()` for clean shutdown
3. **Error Handling**: Always handle Result types properly
4. **Headers**: Use JMS headers for message metadata

### Consumer Patterns

1. **Idempotent Handlers**: Design handlers to be safely retried
2. **Error Isolation**: Don't let one bad message stop all processing
3. **Graceful Shutdown**: Always use shutdown handles in production
4. **Monitoring**: Log processing statistics and errors

### Performance Tips

1. **Batch Processing**: Process multiple messages where possible
2. **Connection Reuse**: Share producers across threads if needed
3. **Acknowledgment Strategy**: Choose appropriate ack mode for your use case
4. **Worker Scaling**: Configure auto-scaling based on your load patterns

---

← **Previous**: [Configuration Reference](Configuration-Reference) | **Next**: [Examples and Usage](Examples-and-Usage) →
