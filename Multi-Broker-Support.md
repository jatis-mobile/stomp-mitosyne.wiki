# Multi-Broker Support

The STOMP Auto-Scaling Service supports both **ActiveMQ** and **Apache Artemis** brokers through a unified configuration interface.

## 🏗️ Architecture

The service uses a broker abstraction layer that automatically detects and adapts to different broker types:

```rust
// Broker abstraction
pub trait BrokerMonitor {
    async fn get_queue_metrics(&self, queue_name: &str) -> Result<QueueMetrics>;
    async fn get_queue_consumers(&self, queue_name: &str) -> Result<i32>;
    async fn is_healthy(&self) -> Result<bool>;
}

// Implementations
- ActiveMQMonitor
- ArtemisMonitor
```

## 🔧 ActiveMQ Configuration

### Basic ActiveMQ Setup

```yaml
# ActiveMQ Configuration
broker:
  type: "activemq"                # Specify ActiveMQ
  host: "localhost"               # ActiveMQ server
  username: "admin"               # Default ActiveMQ credentials
  password: "admin"
  stomp_port: 61613              # Standard STOMP port
  web_port: 8161                 # ActiveMQ web console
  heartbeat_secs: 30
  broker_name: "localhost"       # ActiveMQ broker name

destinations:
  queues:
    orders: "/queue/orders"       # ActiveMQ queue format
    payments: "/queue/payments"
    notifications: "/queue/notifications"
  topics:
    events: "/topic/events"       # ActiveMQ topic format
    alerts: "/topic/alerts"
```

### ActiveMQ-Specific Features

- **Queue Format**: `/queue/queue_name`
- **Topic Format**: `/topic/topic_name`
- **Broker Name**: Usually `"localhost"` for standard installations
- **Web Console**: Available at `http://host:8161/admin`
- **Jolokia API**: Used for monitoring at `http://host:8161/api/jolokia`

### ActiveMQ Production Configuration

```yaml
broker:
  type: "activemq"
  host: "activemq.production.com"
  username: "stomp_user"
  password: "${ACTIVEMQ_PASSWORD}"     # Environment variable
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 60                   # Longer heartbeat for production
  broker_name: "production-broker"     # Custom broker name

scaling:
  enabled: true
  interval_secs: 10                    # Less frequent monitoring
  workers:
    order_processing: "4-16"           # Higher capacity
    payment_processing: "2-8"
    notifications: "1-4"
```

## 🔧 Apache Artemis Configuration

### Basic Artemis Setup

```yaml
# Apache Artemis Configuration
broker:
  type: "artemis"                 # Specify Artemis
  host: "10.0.7.127"             # Artemis server
  username: "admin"               # Artemis credentials
  password: "admin"
  stomp_port: 61613              # Standard STOMP port
  web_port: 8161                 # Artemis web console
  heartbeat_secs: 30
  broker_name: "broker"          # Artemis broker name (usually "broker")

destinations:
  queues:
    transactions: "jns.db.transaction"    # Artemis queue format (no prefix)
    orders: "orders.processing"
    payments: "payments.incoming"
  topics:
    events: "events.system"              # Artemis topic format
    notifications: "notifications.user"
```

### Artemis-Specific Features

- **Queue Format**: `queue_name` (no `/queue/` prefix)
- **Topic Format**: `topic_name` (no `/topic/` prefix typically)
- **Broker Name**: Usually `"broker"` for standard installations
- **Web Console**: Available at `http://host:8161/console`
- **Jolokia API**: Used for monitoring at `http://host:8161/console/jolokia`

### Artemis Production Configuration

```yaml
broker:
  type: "artemis"
  host: "artemis-cluster.prod.com"
  username: "service_account"
  password: "${ARTEMIS_PASSWORD}"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 45
  broker_name: "artemis-prod"

destinations:
  queues:
    # Artemis supports various naming conventions
    high_priority: "hp.orders"
    standard: "standard.processing"
    background: "bg.maintenance"
  topics:
    events: "events.business"
    monitoring: "monitor.metrics"
```

## 🔄 Broker Detection

The service automatically detects the broker type based on configuration:

```rust
// Automatic broker detection
match config.broker.broker_type.as_str() {
    "activemq" => {
        info!("🔗 Configuring for ActiveMQ broker");
        Box::new(ActiveMQMonitor::new(config))
    }
    "artemis" => {
        info!("🔗 Configuring for Apache Artemis broker");
        Box::new(ArtemisMonitor::new(config))
    }
    _ => return Err(anyhow!("Unsupported broker type")),
}
```

## 📊 Monitoring Differences

### ActiveMQ Monitoring

- **API Endpoint**: `http://host:8161/api/jolokia/read/org.apache.activemq:type=Broker,brokerName=localhost,destinationType=Queue,destinationName=*`
- **Queue Metrics**: `QueueSize`, `ConsumerCount`, `DequeueCount`
- **Health Check**: Broker status via management API

### Artemis Monitoring

- **API Endpoint**: `http://host:8161/console/jolokia/read/org.apache.activemq.artemis:broker=broker,component=addresses,address=*,subcomponent=queues,routing-type=anycast,queue=*`
- **Queue Metrics**: `MessageCount`, `ConsumerCount`, `MessagesAdded`
- **Health Check**: Broker status via management console API

## 🔧 Configuration Migration

### ActiveMQ to Artemis

```yaml
# Before (ActiveMQ)
broker:
  type: "activemq"
  broker_name: "localhost"
destinations:
  queues:
    orders: "/queue/orders"

# After (Artemis)
broker:
  type: "artemis"
  broker_name: "broker"
destinations:
  queues:
    orders: "orders"              # Remove /queue/ prefix
```

### Artemis to ActiveMQ

```yaml
# Before (Artemis)
broker:
  type: "artemis"
  broker_name: "broker"
destinations:
  queues:
    transactions: "jns.db.transaction"

# After (ActiveMQ)
broker:
  type: "activemq"
  broker_name: "localhost"
destinations:
  queues:
    transactions: "/queue/jns.db.transaction"  # Add /queue/ prefix
```

## 🚀 Multi-Environment Setup

### Development with ActiveMQ

```yaml
# dev-activemq.yaml
broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  broker_name: "localhost"

scaling:
  enabled: false                  # Disable for development
```

### Staging with Artemis

```yaml
# staging-artemis.yaml
broker:
  type: "artemis"
  host: "staging-artemis.company.com"
  username: "staging_user"
  password: "${ARTEMIS_STAGING_PASSWORD}"
  broker_name: "artemis-staging"

scaling:
  enabled: true
  interval_secs: 10
```

### Production Hybrid

Some organizations run both brokers:

```yaml
# production-activemq.yaml
broker:
  type: "activemq"
  host: "activemq-prod.company.com"
  
# production-artemis.yaml  
broker:
  type: "artemis"
  host: "artemis-prod.company.com"
```

## 🔍 Troubleshooting Multi-Broker Issues

### Common ActiveMQ Issues

| Issue | Solution |
|-------|----------|
| **Connection refused to port 8161** | Verify ActiveMQ web console is enabled |
| **Jolokia API not accessible** | Check if Jolokia is enabled in ActiveMQ config |
| **Queue not found** | Verify queue name includes `/queue/` prefix |
| **Authentication failed** | Check username/password in `conf/jetty-realm.properties` |

### Common Artemis Issues

| Issue | Solution |
|-------|----------|
| **Console not accessible** | Verify Artemis web console is enabled |
| **Broker name incorrect** | Check `broker.xml` for actual broker name |
| **Queue format wrong** | Remove `/queue/` prefix for Artemis |
| **Management API disabled** | Enable management in `broker.xml` |

### Debug Commands

```bash
# Test ActiveMQ API
curl -u admin:admin "http://localhost:8161/api/jolokia/read/org.apache.activemq:type=Broker,brokerName=localhost"

# Test Artemis API  
curl -u admin:admin "http://localhost:8161/console/jolokia/read/org.apache.activemq.artemis:broker=broker"

# Check broker connectivity
telnet localhost 61613
```

## 🎯 Best Practices

### 1. Environment-Specific Configurations

Use different config files per environment:
```bash
cargo run -- --config config/dev-activemq.yaml
cargo run -- --config config/prod-artemis.yaml
```

### 2. Broker Health Monitoring

Both brokers support health endpoints:
- **ActiveMQ**: `http://host:8161/admin/`
- **Artemis**: `http://host:8161/console/`

### 3. Security Configuration

```yaml
broker:
  username: "${BROKER_USERNAME}"     # Use environment variables
  password: "${BROKER_PASSWORD}"     # Never hardcode passwords
```

### 4. Network Configuration

Ensure both STOMP and management ports are accessible:
```bash
# Test STOMP connectivity
telnet broker-host 61613

# Test management API
curl -I http://broker-host:8161
```

## 📈 Performance Considerations

### ActiveMQ
- **Memory Usage**: Configure appropriate memory limits
- **Persistence**: Configure KahaDB or other persistence
- **Clustering**: Set up master-slave or network of brokers

### Artemis
- **Journal**: Configure journal for persistence
- **Clustering**: Set up HA with shared store or replication
- **Memory**: Configure global-max-size appropriately

## ⏭️ Next Steps

- Review [Configuration](Configuration.md) for detailed setup options
- Check [API Reference](API-Reference.md) for implementation examples
- See [Deployment](Deployment.md) for production broker configurations