# API Reference

Complete API reference for the STOMP Auto-Scaling Service.

## 🏗️ Core API Structure

The service provides a clean, builder-pattern API for configuring and running STOMP consumers with auto-scaling capabilities.

```rust
use stomp_activemq_autoscale::runner::StompRunner;
use stomp_activemq_autoscale::utils;
use anyhow::Result;
```

## 🚀 StompRunner API

### Constructor

#### `StompRunner::new()`

Creates a new STOMP runner instance.

```rust
let runner = StompRunner::new();
```

**Returns**: `StompRunner` - Builder instance for configuration

---

### Configuration

#### `with_config(config: Config)`

Sets the configuration for the service.

```rust
let config = utils::load_configuration("config.yaml")?;
let runner = StompRunner::new()
    .with_config(config);
```

**Parameters**:
- `config: Config` - Configuration loaded from YAML file

**Returns**: `StompRunner` - Builder instance for chaining

---

### Queue Configuration

#### `add_queue<F, Fut>(queue_name: &str, handler: F)`

Adds a queue consumer with a custom message handler.

```rust
async fn handle_orders(message: String) -> Result<()> {
    println!("Processing order: {}", message);
    // Your processing logic here
    Ok(())
}

let runner = StompRunner::new()
    .with_config(config)
    .add_queue("orders", handle_orders);
```

**Parameters**:
- `queue_name: &str` - Name of the queue (without broker-specific prefix)
- `handler: F` - Async function that processes messages

**Handler Signature**:
```rust
Fn(String) -> Fut
where Fut: Future<Output = Result<()>> + Send + 'static
```

**Returns**: `StompRunner` - Builder instance for chaining

---

### Topic Configuration

#### `add_topic<F, Fut>(topic_name: &str, handler: F)`

Adds a topic subscriber with a custom message handler.

```rust
async fn handle_notifications(message: String) -> Result<()> {
    println!("Received notification: {}", message);
    // Your notification logic here
    Ok(())
}

let runner = StompRunner::new()
    .with_config(config)
    .add_topic("notifications", handle_notifications);
```

**Parameters**:
- `topic_name: &str` - Name of the topic (without broker-specific prefix)
- `handler: F` - Async function that processes messages

**Handler Signature**: Same as queue handlers

**Returns**: `StompRunner` - Builder instance for chaining

---

### Execution

#### `run(self) -> Result<()>`

Starts the service with the configured handlers and auto-scaling.

```rust
let result = StompRunner::new()
    .with_config(config)
    .add_queue("orders", handle_orders)
    .add_topic("events", handle_events)
    .run()
    .await;
```

**Returns**: `Result<()>` - Success or error result

---

## 🔧 StompService API

Lower-level API for direct STOMP operations.

### Constructor

#### `StompService::new(config: Config) -> Result<Self>`

Creates a new STOMP service instance.

```rust
use stomp_activemq_autoscale::service::StompService;

let mut service = StompService::new(config).await?;
```

---

### Connection Management

#### `connect(&mut self) -> Result<()>`

Establishes connection to the STOMP broker.

```rust
service.connect().await?;
```

#### `disconnect(&mut self) -> Result<()>`

Closes the connection to the STOMP broker.

```rust
service.disconnect().await?;
```

#### `reconnect(&mut self) -> Result<()>`

Reconnects to the STOMP broker (disconnect + connect).

```rust
service.reconnect().await?;
```

#### `is_connected(&self) -> bool`

Checks if the service is currently connected.

```rust
if service.is_connected() {
    println!("Connected to broker");
}
```

#### `is_healthy(&self) -> bool`

Checks if the connection is healthy.

```rust
if !service.is_healthy() {
    service.reconnect().await?;
}
```

---

### Message Sending

#### `send_queue(queue_name: &str, message: &str, headers: HashMap<String, String>) -> Result<()>`

Sends a message to a queue.

```rust
use std::collections::HashMap;

let mut headers = HashMap::new();
headers.insert("priority".to_string(), "high".to_string());

service.send_queue(
    "orders",
    r#"{"order_id": 12345, "amount": 99.99}"#,
    headers
).await?;
```

**Parameters**:
- `queue_name: &str` - Queue name (service handles broker-specific formatting)
- `message: &str` - Message content
- `headers: HashMap<String, String>` - Custom message headers

#### `send_topic(topic_name: &str, message: &str, headers: HashMap<String, String>) -> Result<()>`

Sends a message to a topic.

```rust
let mut headers = HashMap::new();
headers.insert("type".to_string(), "alert".to_string());

service.send_topic(
    "notifications",
    "System maintenance in 5 minutes",
    headers
).await?;
```

---

### Message Receiving

#### `receive_queue<F>(queue_name: &str, handler: F) -> Result<()>`

Starts consuming messages from a queue.

```rust
service.receive_queue("orders", |message| async move {
    println!("Received: {}", message);
    Ok(())
}).await?;
```

#### `receive_topic<F>(topic_name: &str, handler: F) -> Result<()>`

Starts subscribing to messages from a topic.

```rust
service.receive_topic("events", |message| async move {
    println!("Event: {}", message);
    Ok(())
}).await?;
```

---

## 🛠️ Utility Functions

### Configuration Loading

#### `utils::load_configuration(path: &str) -> Result<Config>`

Loads configuration from a YAML file.

```rust
use stomp_activemq_autoscale::utils;

let config = utils::load_configuration("config.yaml")?;
```

#### `utils::initialize_logging()`

Initializes structured logging for the service.

```rust
utils::initialize_logging();
```

#### `utils::display_startup_info(config: &Config)`

Displays formatted startup information.

```rust
utils::display_startup_info(&config);
```

Output example:
```
🚀 Starting STOMP Auto-Scaling Service
📋 Service: stomp-service v1.0.0
🔗 ActiveMQ: localhost:61613 (Web: 8161)
🎯 Auto-scaling: ENABLED
```

---

## 📝 Complete Usage Examples

### Basic Service Setup

```rust
use stomp_activemq_autoscale::runner::StompRunner;
use stomp_activemq_autoscale::utils;
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    // Initialize logging
    utils::initialize_logging();
    
    // Load configuration
    let config = utils::load_configuration("config.yaml")?;
    
    // Display startup info
    utils::display_startup_info(&config);
    
    // Run service
    StompRunner::new()
        .with_config(config)
        .add_queue("orders", handle_orders)
        .add_queue("payments", handle_payments)
        .add_topic("notifications", handle_notifications)
        .run()
        .await
}

async fn handle_orders(message: String) -> Result<()> {
    println!("🛒 Processing order: {}", message);
    
    // Parse JSON message
    let order: serde_json::Value = serde_json::from_str(&message)?;
    
    // Process order
    let order_id = order["order_id"].as_i64().unwrap_or(0);
    println!("Processing order ID: {}", order_id);
    
    // Simulate processing time
    tokio::time::sleep(tokio::time::Duration::from_millis(100)).await;
    
    Ok(())
}

async fn handle_payments(message: String) -> Result<()> {
    println!("💳 Processing payment: {}", message);
    
    // Your payment processing logic
    process_payment(&message).await?;
    
    Ok(())
}

async fn handle_notifications(message: String) -> Result<()> {
    println!("🔔 Broadcasting notification: {}", message);
    
    // Send to multiple channels
    broadcast_notification(&message).await?;
    
    Ok(())
}

async fn process_payment(payment_data: &str) -> Result<()> {
    // Payment processing implementation
    Ok(())
}

async fn broadcast_notification(notification: &str) -> Result<()> {
    // Notification broadcasting implementation
    Ok(())
}
```

### Configuration-Only Setup

```rust
#[tokio::main]
async fn main() -> Result<()> {
    utils::initialize_logging();
    
    let config = utils::load_configuration("config.yaml")?;
    
    // Uses default handlers for all configured destinations
    StompRunner::new()
        .with_config(config)
        .run()
        .await
}
```

### Message Sending Example

```rust
use stomp_activemq_autoscale::service::StompService;
use std::collections::HashMap;

async fn send_test_messages(config: &Config) -> Result<()> {
    let mut service = StompService::new(config.clone()).await?;
    
    // Send order message
    let order_json = serde_json::json!({
        "order_id": 12345,
        "customer_id": 67890,
        "amount": 99.99,
        "items": ["item1", "item2"]
    });
    
    let mut headers = HashMap::new();
    headers.insert("content-type".to_string(), "application/json".to_string());
    headers.insert("priority".to_string(), "high".to_string());
    
    service.send_queue("orders", &order_json.to_string(), headers).await?;
    
    // Send notification
    let mut notification_headers = HashMap::new();
    notification_headers.insert("type".to_string(), "alert".to_string());
    
    service.send_topic(
        "notifications",
        "New order received: 12345",
        notification_headers
    ).await?;
    
    Ok(())
}
```

### Error Handling Example

```rust
async fn handle_with_retry(message: String) -> Result<()> {
    let max_retries = 3;
    let mut attempts = 0;
    
    loop {
        match process_message(&message).await {
            Ok(_) => {
                println!("✅ Message processed successfully");
                return Ok(());
            }
            Err(e) => {
                attempts += 1;
                if attempts >= max_retries {
                    println!("❌ Failed after {} attempts: {}", max_retries, e);
                    return Err(e);
                }
                println!("⚠️ Attempt {} failed, retrying: {}", attempts, e);
                
                // Exponential backoff
                let delay = std::time::Duration::from_millis(100 * 2_u64.pow(attempts - 1));
                tokio::time::sleep(delay).await;
            }
        }
    }
}

async fn process_message(message: &str) -> Result<()> {
    // Your message processing logic that might fail
    Ok(())
}
```

### Custom Headers and Metadata

```rust
async fn handle_with_metadata(message: String) -> Result<()> {
    // Extract metadata from message headers (if available)
    println!("Processing message: {}", message);
    
    // Parse message with metadata
    #[derive(serde::Deserialize)]
    struct MessageWithMetadata {
        data: serde_json::Value,
        timestamp: Option<String>,
        source: Option<String>,
    }
    
    let parsed: MessageWithMetadata = serde_json::from_str(&message)?;
    
    println!("Data: {}", parsed.data);
    if let Some(timestamp) = parsed.timestamp {
        println!("Timestamp: {}", timestamp);
    }
    
    Ok(())
}
```

## 🔧 Type Definitions

### Message Handler Type

```rust
pub type MessageHandlerFn = Arc<
    dyn Fn(String) -> Pin<Box<dyn Future<Output = Result<()>> + Send>> 
    + Send + Sync + 'static
>;
```

### Configuration Types

```rust
pub struct Config {
    pub service: ServiceConfig,
    pub broker: BrokerConfig,
    pub destinations: DestinationsConfig,
    pub scaling: ScalingConfig,
}

pub struct BrokerConfig {
    pub broker_type: String,        // "activemq" or "artemis"
    pub host: String,
    pub username: String,
    pub password: String,
    pub stomp_port: u16,
    pub web_port: u16,
    pub heartbeat_secs: u64,
    pub broker_name: String,
}
```

---

## ⚠️ Error Handling

All API methods return `Result<T>` types. Common error scenarios:

- **Connection Errors**: Network issues, broker unavailable
- **Authentication Errors**: Invalid credentials
- **Configuration Errors**: Missing or invalid configuration
- **Message Processing Errors**: Handler function failures

```rust
match StompRunner::new().with_config(config).run().await {
    Ok(_) => println!("Service completed successfully"),
    Err(e) => {
        eprintln!("Service error: {}", e);
        std::process::exit(1);
    }
}
```

## ⏭️ Next Steps

- Review [Configuration](Configuration.md) for detailed setup options
- Check [Testing](Testing.md) for testing your implementations
- See [Deployment](Deployment.md) for production deployment guides