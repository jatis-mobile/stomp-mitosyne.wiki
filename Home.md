# STOMP ActiveMQ Autoscale Library

A production-ready STOMP messaging library implemented in Rust with intelligent auto-scaling capabilities, comprehensive error handling, and automatic reconnection features. Designed for both **ActiveMQ** and **Apache Artemis** brokers.

## ✨ Key Features

- 🎯 **Auto-Scaling Engine**: Dynamic worker management based on real-time queue metrics
- 🔄 **Multi-Broker Support**: Works seamlessly with both ActiveMQ and Apache Artemis
- 📤 **High-Performance Producer**: Efficient connection reuse and JMS standard headers
- 📥 **Flexible Message Listeners**: Queue and topic support with custom handlers
- 🔄 **Reliability & Resilience**: Auto-reconnection with exponential backoff
- 🏗️ **Production Ready**: Comprehensive monitoring and graceful shutdown
- ⚡ **Async/Await Native**: Built on Tokio for high-performance async operations
- 🛡️ **Type Safety**: Leverages Rust's type system for compile-time guarantees

## 🚀 Quick Start

### Simple Producer Example

```rust
use stomp_activemq_autoscale::{
    config::Config,
    stomp_producer::StompProducer,
};
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    // Load configuration
    let config = Config::load("config.yaml")?;
    
    // Create producer with connection reuse
    let mut producer = StompProducer::new(config).await?;
    
    // Send simple messages
    producer.send_queue("orders", "New order #12345").await?;
    producer.send_topic("notifications", "Order processed").await?;
    
    // Send with JMS headers
    let mut headers = std::collections::HashMap::new();
    headers.insert("JMSPriority".to_string(), "5".to_string());
    headers.insert("JMSDeliveryMode".to_string(), "PERSISTENT".to_string());
    
    producer.send_queue_with_headers(
        "priority_orders", 
        r#"{"order_id": 12345, "total": 99.99}"#, 
        headers
    ).await?;
    
    Ok(())
}
```

### Simple Consumer Example

```rust
use stomp_activemq_autoscale::{
    config::Config,
    stomp_listener::StompListener,
};
use anyhow::Result;

async fn handle_order(message: String) -> Result<()> {
    println!("📦 Processing order: {}", message);
    // Add your business logic here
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
        .add_queue("orders", handle_order)
        .add_topic("notifications", handle_notification);
    
    // Run with graceful shutdown
    let shutdown_handle = listener.run_background();
    
    // Wait for Ctrl+C
    tokio::select! {
        _ = tokio::signal::ctrl_c() => {
            println!("🛑 Shutting down gracefully...");
            shutdown_handle.shutdown_and_wait().await?;
        }
    }
    
    Ok(())
}
```

### Minimal Configuration

Create `config.yaml`:

```yaml
service:
  name: "my-stomp-service"
  version: "1.0.0"
  description: "My STOMP messaging service"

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
    orders: "orders"                     # Clean format (recommended)
    priority_orders: "priority.orders"    # Hierarchical naming
  topics:
    notifications: "notifications"        # Clean format (recommended)
    
# Legacy format with prefixes also supported:
#  queues:
#    orders: "/queue/orders"             # Auto-normalized internally
#  topics:
#    notifications: "/topic/notifications" # Auto-normalized internally

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "1-4"          # Auto-scale 1-4 workers
    priority_orders: "2"    # Fixed 2 workers
```

## 📖 Documentation Structure

| Page | Description |
|------|-------------|
| **[🏠 Home](Home)** | This overview and quick start |
| **[⚙️ Installation Guide](Installation-Guide)** | Setup, prerequisites, and broker configuration |
| **[🔧 Configuration Reference](Configuration-Reference)** | Complete configuration documentation |
| **[📚 API Documentation](API-Documentation)** | Detailed API reference and examples |
| **[💡 Examples and Usage](Examples-and-Usage)** | Comprehensive usage examples |
| **[✨ Best Practices](Best-Practices)** | Rust patterns and performance tips |
| **[🔄 Multi-Broker Support](Multi-Broker-Support)** | ActiveMQ vs Artemis configuration |
| **[🧪 Testing Guide](Testing-Guide)** | Testing strategies and examples |
| **[🔍 Troubleshooting](Troubleshooting)** | Common issues and solutions |
| **[🤝 Contributing Guide](Contributing-Guide)** | Development and contribution guidelines |

## 🎯 How Auto-Scaling Works

1. **Monitor**: Query broker every 5 seconds for queue depth metrics
2. **Decide**: Compare queue depth with current worker count using configurable thresholds
3. **Scale**: Dynamically spawn/stop workers while maintaining connection pools
4. **Cool Down**: 30-second cooldown prevents rapid scaling oscillations

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Application   │    │  STOMP Library  │    │  Message Broker │
│                 │    │                 │    │  (ActiveMQ/     │
│  ┌───────────┐  │    │  ┌───────────┐  │    │   Artemis)      │
│  │ Producer  │──┼────┼─►│  Client   │──┼────┼─► Queues/Topics │
│  └───────────┘  │    │  │  Pool     │  │    │                 │
│                 │    │  └───────────┘  │    │                 │
│  ┌───────────┐  │    │                 │    │                 │
│  │ Listener  │◄─┼────┼─►┌───────────┐  │    │                 │
│  │ Handlers  │  │    │  │Auto-Scale │◄─┼────┼─► Queue Metrics │
│  └───────────┘  │    │  │  Engine   │  │    │                 │
└─────────────────┘    │  └───────────┘  │    └─────────────────┘
                       └─────────────────┘
```

## 🚦 Getting Started

1. **[Install Prerequisites](Installation-Guide)** - Rust toolchain and message broker
2. **[Configure Your Service](Configuration-Reference)** - Set up connection and destinations
3. **[Run Examples](Examples-and-Usage)** - Try the comprehensive examples
4. **[Read Best Practices](Best-Practices)** - Learn optimal usage patterns

---

**Next**: [Installation Guide](Installation-Guide) →
