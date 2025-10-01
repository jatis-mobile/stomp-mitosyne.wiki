# Multi-Broker Support

The STOMP ActiveMQ Autoscale library supports both **Apache ActiveMQ Classic** and **Apache Artemis** brokers. This page covers configuration differences, compatibility, and best practices for each broker type.

## 🔄 Supported Brokers

| Broker | Version Support | STOMP Version | Auto-Scaling Support |
|--------|----------------|---------------|---------------------|
| **Apache ActiveMQ Classic** | 5.15+ | STOMP 1.2 | ✅ Full support |
| **Apache Artemis** | 2.6+ | STOMP 1.2 | ✅ Full support |

## ⚙️ Configuration Differences

### ActiveMQ Classic Configuration

```yaml
# ActiveMQ Classic setup
service:
  name: "my-activemq-service"
  version: "1.0.0"
  description: "Service using ActiveMQ Classic"

broker:
  type: "activemq"                    # Required: specify ActiveMQ
  host: "activemq.example.com"
  username: "admin"
  password: "admin"
  stomp_port: 61613                   # Default STOMP port
  web_port: 8161                      # Web console port
  heartbeat_secs: 30
  broker_name: "activemq-cluster"

destinations:
  queues:
    orders: "/queue/orders"           # Standard queue format
    dlq: "/queue/DLQ"                 # Dead letter queue
    priority: "/queue/priority.orders"
  topics:
    events: "/topic/events"           # Standard topic format
    notifications: "/topic/notifications"

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "2-8"                     # Auto-scale based on queue depth
    priority: "1-3"
```

### Apache Artemis Configuration

```yaml
# Apache Artemis setup
service:
  name: "my-artemis-service"
  version: "1.0.0"
  description: "Service using Apache Artemis"

broker:
  type: "artemis"                     # Required: specify Artemis
  host: "artemis.example.com"
  username: "artemis"
  password: "artemis"
  stomp_port: 61613                   # Same STOMP port as ActiveMQ
  web_port: 8161                      # Web console port
  heartbeat_secs: 30
  broker_name: "artemis-cluster"

destinations:
  queues:
    orders: "/queue/orders"           # Same format as ActiveMQ
    dlq: "/queue/DLQ"                 # Dead letter queue
    anycast: "/queue/anycast.orders"  # Artemis anycast addressing
  topics:
    events: "/topic/events"           # Same format as ActiveMQ
    multicast: "/topic/multicast.events" # Artemis multicast addressing

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "2-8"                     # Same auto-scaling config
    anycast: "1-4"
```

## 🚀 Getting Started with Each Broker

### Setting Up ActiveMQ Classic

#### Docker Setup

```bash
# Run ActiveMQ Classic
docker run -d \
  --name activemq \
  -p 61613:61613 \
  -p 8161:8161 \
  -e ACTIVEMQ_ADMIN_LOGIN=admin \
  -e ACTIVEMQ_ADMIN_PASSCODE=admin \
  apache/activemq-classic:latest

# Verify it's running
curl http://localhost:8161/admin/
```

#### Manual Installation

```bash
# Download and extract
wget https://archive.apache.org/dist/activemq/5.18.3/apache-activemq-5.18.3-bin.tar.gz
tar -xzf apache-activemq-5.18.3-bin.tar.gz
cd apache-activemq-5.18.3

# Start ActiveMQ
bin/activemq start

# Check status
bin/activemq status
```

### Setting Up Apache Artemis

#### Docker Setup

```bash
# Run Apache Artemis
docker run -d \
  --name artemis \
  -p 61613:61613 \
  -p 8161:8161 \
  -e ARTEMIS_USERNAME=artemis \
  -e ARTEMIS_PASSWORD=artemis \
  apache/activemq-artemis:latest

# Verify it's running
curl http://localhost:8161/console/
```

#### Manual Installation

```bash
# Download and extract
wget https://downloads.apache.org/activemq/activemq-artemis/2.28.0/apache-artemis-2.28.0-bin.tar.gz
tar -xzf apache-artemis-2.28.0-bin.tar.gz
cd apache-artemis-2.28.0

# Create broker instance
bin/artemis create mybroker --user artemis --password artemis --allow-anonymous

# Start the broker
cd mybroker
bin/artemis run
```

## 🎯 Destination Path Handling

### Automatic Prefix Removal

The STOMP ActiveMQ Autoscale library automatically handles `/queue/` and `/topic/` prefixes for backward compatibility and broker optimization:

#### How It Works

1. **Legacy Compatibility**: The library strips `/queue/` and `/topic/` prefixes from destination names
2. **Broker-Specific Formatting**: Destinations are then formatted appropriately for each broker type
3. **Transparent Operation**: This happens automatically - no code changes required

```rust
use stomp_activemq_autoscale::utils::normalize_destination_name;

// Legacy prefixes are automatically removed
assert_eq!(normalize_destination_name("/queue/orders"), "orders");
assert_eq!(normalize_destination_name("/topic/events"), "events");
assert_eq!(normalize_destination_name("clean-name"), "clean-name");
```

#### Configuration Effects

**Before (with prefixes)**:
```yaml
destinations:
  queues:
    orders: "/queue/orders"           # Legacy format
    payments: "/queue/payment.queue"   # Legacy format
  topics:
    events: "/topic/system.events"    # Legacy format
```

**After (clean names)**:
```yaml
destinations:
  queues:
    orders: "orders"                  # Clean format (recommended)
    payments: "payment.queue"          # Clean format (recommended)
  topics:
    events: "system.events"            # Clean format (recommended)
```

#### Broker-Specific Behavior

##### ActiveMQ Classic
- **Internal Processing**: Prefixes removed → Clean names used internally
- **STOMP Communication**: Prefixes added back for STOMP protocol
- **Final STOMP Path**: `/queue/orders`, `/topic/events`

```rust
// For ActiveMQ Classic
let destination = build_stomp_destination(&BrokerType::ActiveMQ, "queue", "orders");
// Result: "/queue/orders" - prefix added for STOMP compatibility
```

##### Apache Artemis
- **Internal Processing**: Prefixes removed → Clean names used internally  
- **STOMP Communication**: Clean names used directly (no prefixes)
- **Final STOMP Path**: `orders`, `events`

```rust
// For Artemis
let destination = build_stomp_destination(&BrokerType::Artemis, "queue", "orders");
// Result: "orders" - clean name used directly
```

### Migration Benefits

#### Simplified Configuration
```yaml
# Old way (still works but not recommended)
destinations:
  queues:
    orders: "/queue/orders"
    priority: "/queue/priority.orders"

# New way (recommended)
destinations:
  queues:
    orders: "orders"
    priority: "priority.orders"
```

#### Code Clarity
```rust
// Both approaches work identically
producer.send_queue("/queue/orders", "message").await?;  // Legacy
producer.send_queue("orders", "message").await?;         // Clean (recommended)
```

#### Cross-Broker Compatibility
- **Unified API**: Same code works with both ActiveMQ and Artemis
- **Optimal Performance**: Each broker uses its preferred addressing format
- **Future-Proof**: Ready for additional broker support

### Implementation Details

#### Normalization Function
```rust
pub fn normalize_destination_name(destination: &str) -> &str {
    // Remove legacy prefixes if they exist
    destination
        .strip_prefix("/queue/")
        .or_else(|| destination.strip_prefix("/topic/"))
        .unwrap_or(destination)  // Return original if no prefix found
}
```

#### Broker Destination Building
```rust
pub fn build_stomp_destination(broker_type: &BrokerType, dest_type: &str, name: &str) -> String {
    match broker_type {
        BrokerType::ActiveMQ => {
            // ActiveMQ needs STOMP paths with prefixes
            format!("/{}/{}", dest_type, name)
        }
        BrokerType::Artemis => {
            // Artemis uses logical address names without prefixes
            name.to_string()
        }
    }
}
```

### Testing Prefix Removal

```rust
#[cfg(test)]
mod prefix_tests {
    use super::*;
    
    #[test]
    fn test_prefix_normalization() {
        // Queue prefixes
        assert_eq!(normalize_destination_name("/queue/orders"), "orders");
        assert_eq!(normalize_destination_name("/queue/payment.queue"), "payment.queue");
        
        // Topic prefixes  
        assert_eq!(normalize_destination_name("/topic/events"), "events");
        assert_eq!(normalize_destination_name("/topic/system.alerts"), "system.alerts");
        
        // No prefixes (clean names)
        assert_eq!(normalize_destination_name("orders"), "orders");
        assert_eq!(normalize_destination_name("events"), "events");
        
        // Edge cases
        assert_eq!(normalize_destination_name("/queue/"), "");
        assert_eq!(normalize_destination_name("/topic/"), "");
    }
    
    #[test]
    fn test_broker_destination_building() {
        // ActiveMQ adds prefixes back
        assert_eq!(build_stomp_destination(&BrokerType::ActiveMQ, "queue", "orders"), "/queue/orders");
        assert_eq!(build_stomp_destination(&BrokerType::ActiveMQ, "topic", "events"), "/topic/events");
        
        // Artemis uses clean names
        assert_eq!(build_stomp_destination(&BrokerType::Artemis, "queue", "orders"), "orders");
        assert_eq!(build_stomp_destination(&BrokerType::Artemis, "topic", "events"), "events");
    }
}
```

### Best Practices for Destinations

#### 1. Use Clean Names (Recommended)
```yaml
destinations:
  queues:
    orders: "orders"                    # ✅ Clean and simple
    payments: "payment.processing"       # ✅ Hierarchical naming
    dlq: "dead.letter.queue"            # ✅ Descriptive
  topics:
    events: "order.events"              # ✅ Domain-specific
    alerts: "system.monitoring"          # ✅ Organized
```

#### 2. Legacy Support (Still Works)
```yaml
destinations:
  queues:
    orders: "/queue/orders"             # ⚠️ Legacy format (auto-normalized)
    payments: "/queue/payments"          # ⚠️ Legacy format (auto-normalized)
```

#### 3. Mixed Approaches (Supported)
```yaml
destinations:
  queues:
    new_queue: "modern.queue"           # ✅ Clean format
    legacy_queue: "/queue/old.queue"    # ⚠️ Legacy format (normalized automatically)
```

## 🔍 Broker-Specific Features

### ActiveMQ Classic Features

#### Queue Prefetch Control

```yaml
# ActiveMQ-specific optimizations
consumers:
  ack_mode: "client_individual"
  # ActiveMQ supports prefetch optimization
  prefetch_size: 100                  # Number of messages to prefetch
```

#### Message Priorities

```rust
// ActiveMQ supports message priorities effectively
use std::collections::HashMap;

async fn send_priority_message(producer: &mut StompProducer) -> Result<()> {
    let mut headers = HashMap::new();
    headers.insert("JMSPriority".to_string(), "9".to_string()); // 0-9 scale
    headers.insert("JMSDeliveryMode".to_string(), "PERSISTENT".to_string());
    
    producer.send_queue_with_headers(
        "priority_queue", 
        "High priority message",
        headers
    ).await?;
    
    Ok(())
}
```

### Apache Artemis Features

#### Address Model Support

```yaml
# Artemis supports both anycast and multicast addressing
destinations:
  queues:
    # Anycast (point-to-point) - like traditional queues
    orders: "/queue/orders"
    # Explicit anycast addressing
    direct: "/address/direct::orders"
    
  topics:
    # Multicast (publish-subscribe) - like traditional topics  
    events: "/topic/events"
    # Explicit multicast addressing
    broadcast: "/address/broadcast::events"
```

#### Resource Management

```yaml
# Artemis-specific settings (can be configured via broker.xml)
scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "2-10"
  # Artemis handles memory and disk management more aggressively
  artemis_settings:
    max_memory_usage: "512MB"
    page_size: "10MB"
```

## 📊 Performance Characteristics

### ActiveMQ Classic

| Aspect | Characteristics | Best For |
|--------|-----------------|----------|
| **Throughput** | High for persistent messages | Traditional enterprise messaging |
| **Memory Usage** | Can grow with queue depth | Moderate message volumes |
| **Clustering** | Master/Slave setup | High availability scenarios |
| **Management** | Rich JMX and web console | Operations monitoring |

### Apache Artemis

| Aspect | Characteristics | Best For |
|--------|-----------------|----------|
| **Throughput** | Very high, especially non-persistent | High-performance applications |
| **Memory Usage** | Better memory management | Large message volumes |
| **Clustering** | Built-in clustering support | Scalable deployments |
| **Protocol Support** | Multi-protocol (AMQP, MQTT, STOMP) | Diverse client ecosystems |

## 🔄 Migration Guide

### From ActiveMQ Classic to Artemis

1. **Update Configuration**:
   ```yaml
   broker:
     type: "artemis"  # Change from "activemq"
     # Keep other settings the same
   ```

2. **Test Destination Compatibility**:
   ```rust
   // No code changes required - same STOMP API
   producer.send_queue("orders", "test message").await?;
   ```

3. **Validate Auto-Scaling**:
   ```bash
   # Both brokers support the same scaling configuration
   # Monitor through web consoles to verify behavior
   ```

### From Artemis to ActiveMQ Classic

1. **Update Configuration**:
   ```yaml
   broker:
     type: "activemq"  # Change from "artemis"
     # Keep other settings the same
   ```

2. **Adjust Performance Expectations**:
   - ActiveMQ Classic may have different throughput characteristics
   - Monitor queue depths and adjust worker scaling if needed

## 🔧 Connection Examples

### ActiveMQ Classic Connection

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("activemq-config.yaml")?;
    
    // Verify we're connecting to ActiveMQ
    assert_eq!(config.broker.broker_type, BrokerType::ActiveMQ);
    
    let mut producer = StompProducer::new(config).await?;
    println!("Connected to ActiveMQ at {}:{}", 
             config.broker.host, config.broker.stomp_port);
    
    // Send test message
    producer.send_queue("test", "Hello ActiveMQ!").await?;
    
    Ok(())
}
```

### Apache Artemis Connection

```rust
use stomp_activemq_autoscale::{config::Config, stomp_producer::StompProducer};

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::load("artemis-config.yaml")?;
    
    // Verify we're connecting to Artemis
    assert_eq!(config.broker.broker_type, BrokerType::Artemis);
    
    let mut producer = StompProducer::new(config).await?;
    println!("Connected to Artemis at {}:{}", 
             config.broker.host, config.broker.stomp_port);
    
    // Send test message (same API)
    producer.send_queue("test", "Hello Artemis!").await?;
    
    Ok(())
}
```

## 🏗️ High Availability Setup

### ActiveMQ Classic Master/Slave

```yaml
# Master broker configuration
broker:
  type: "activemq"
  host: "activemq-master.internal"
  username: "${ACTIVEMQ_USER}"
  password: "${ACTIVEMQ_PASSWORD}"
  stomp_port: 61613
  web_port: 8161
  broker_name: "master"

# The library will handle failover automatically with retry logic
retry:
  max_attempts: -1      # Keep trying to reconnect
  initial_delay_ms: 1000
  max_delay_ms: 30000
  backoff_multiplier: 2.0
```

### Artemis Cluster

```yaml
# Artemis cluster configuration
broker:
  type: "artemis"
  host: "artemis-lb.internal"        # Load balancer endpoint
  username: "${ARTEMIS_USER}"
  password: "${ARTEMIS_PASSWORD}"
  stomp_port: 61613
  web_port: 8161
  broker_name: "artemis-cluster"

# Artemis handles cluster coordination internally
scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "5-20"                    # Higher scaling for cluster
```

## 🧪 Testing with Both Brokers

### Integration Test Setup

```rust
#[cfg(test)]
mod broker_tests {
    use super::*;
    
    async fn test_broker_compatibility(broker_type: &str) -> Result<()> {
        let config_file = match broker_type {
            "activemq" => "test-activemq.yaml",
            "artemis" => "test-artemis.yaml",
            _ => panic!("Unknown broker type"),
        };
        
        let config = Config::load(config_file)?;
        let mut producer = StompProducer::new(config.clone()).await?;
        
        // Test basic functionality
        producer.send_queue("test", "compatibility test").await?;
        
        // Test with headers
        let mut headers = HashMap::new();
        headers.insert("JMSPriority".to_string(), "5".to_string());
        
        producer.send_queue_with_headers(
            "test", 
            "test with headers",
            headers
        ).await?;
        
        Ok(())
    }
    
    #[tokio::test]
    async fn test_activemq_compatibility() {
        test_broker_compatibility("activemq").await.unwrap();
    }
    
    #[tokio::test]
    async fn test_artemis_compatibility() {
        test_broker_compatibility("artemis").await.unwrap();
    }
}
```

### Docker Compose for Testing

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  activemq:
    image: apache/activemq-classic:latest
    ports:
      - "61613:61613"
      - "8161:8161"
    environment:
      ACTIVEMQ_ADMIN_LOGIN: admin
      ACTIVEMQ_ADMIN_PASSCODE: admin
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8161/admin/ || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3

  artemis:
    image: apache/activemq-artemis:latest
    ports:
      - "61614:61613"    # Different port to avoid conflict
      - "8162:8161"      # Different port to avoid conflict
    environment:
      ARTEMIS_USERNAME: artemis
      ARTEMIS_PASSWORD: artemis
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8161/console/ || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3

  test-runner:
    build: .
    depends_on:
      activemq:
        condition: service_healthy
      artemis:
        condition: service_healthy
    environment:
      - RUST_LOG=info
    command: cargo test --features integration-tests
```

## 📈 Monitoring and Metrics

### ActiveMQ Classic Monitoring

```bash
# Access JMX metrics
curl -u admin:admin "http://localhost:8161/api/jolokia/read/org.apache.activemq:type=Broker,brokerName=localhost,destinationType=Queue,destinationName=orders/QueueSize"

# Web console
open http://localhost:8161/admin/
```

### Apache Artemis Monitoring

```bash
# Access management API
curl -u artemis:artemis "http://localhost:8161/console/jolokia/read/org.apache.activemq.artemis:broker=\"artemis\",component=addresses,address=\"orders\",subcomponent=queues,routing-type=\"anycast\",queue=\"orders\"/MessageCount"

# Web console
open http://localhost:8161/console/
```

## ⚠️ Known Limitations and Considerations

### ActiveMQ Classic

- **Memory Management**: Can consume significant memory with large queues
- **Clustering**: Requires external coordination for master/slave setup
- **Protocol Support**: Primarily JMS-focused

### Apache Artemis

- **Configuration Complexity**: More configuration options can be overwhelming
- **Resource Usage**: More aggressive about disk usage for persistence
- **Learning Curve**: Address model concepts (anycast/multicast) need understanding

## 🎯 Choosing the Right Broker

### Choose ActiveMQ Classic When:

- ✅ You have existing ActiveMQ expertise
- ✅ You need proven stability in enterprise environments
- ✅ You primarily use JMS features
- ✅ You have moderate message volumes

### Choose Apache Artemis When:

- ✅ You need high throughput and performance
- ✅ You want modern clustering capabilities
- ✅ You need multi-protocol support (AMQP, MQTT, etc.)
- ✅ You have large message volumes or need better resource management

Both brokers work seamlessly with the STOMP ActiveMQ Autoscale library, so you can choose based on your specific requirements and later migrate if needed.

---

← **Previous**: [Best Practices](Best-Practices) | **Next**: [Testing Guide](Testing-Guide) →
