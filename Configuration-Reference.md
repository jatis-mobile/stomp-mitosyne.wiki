# Configuration Reference

Complete reference for configuring the STOMP ActiveMQ Autoscale library. Configuration is managed through YAML files with strong typing and validation.

## 📋 Configuration Structure

```yaml
service:          # Service identification
  name: string
  version: string
  description: string

broker:           # Message broker connection
  type: enum
  host: string
  username: string
  password: string
  stomp_port: number
  web_port: number
  heartbeat_secs: number
  broker_name: string

destinations:     # Queue and topic definitions
  queues: map
  topics: map

scaling:          # Auto-scaling configuration
  enabled: boolean
  interval_secs: number
  workers: map

consumers:        # Consumer behavior settings
  ack_mode: string

logging:          # Logging configuration
  level: string
  output: string

shutdown:         # Graceful shutdown settings
  timeout_secs: number
  grace_period_secs: number

retry:            # Retry and resilience settings
  max_attempts: number
  initial_delay_ms: number
  max_delay_ms: number
  backoff_multiplier: number
```

## 🏢 Service Configuration

Identifies your service and provides metadata.

```yaml
service:
  name: "order-processing-service"     # Service identifier
  version: "1.2.3"                     # Semantic version
  description: "Handles order processing and notifications"
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `String` | Yes | Unique service identifier |
| `version` | `String` | Yes | Service version (semver recommended) |
| `description` | `String` | Yes | Human-readable service description |

## 🔗 Broker Configuration

Configure connection to your message broker (ActiveMQ or Artemis).

```yaml
broker:
  type: "activemq"                     # Broker type: "activemq" or "artemis"
  host: "broker.example.com"           # Broker hostname or IP
  username: "service_user"             # STOMP authentication username
  password: "secure_password"          # STOMP authentication password
  stomp_port: 61613                    # STOMP protocol port
  web_port: 8161                       # Management/monitoring port
  heartbeat_secs: 30                   # Heartbeat interval
  broker_name: "production-broker"     # Logical broker name
```

### Broker Types

#### ActiveMQ Classic
```yaml
broker:
  type: "activemq"
  host: "localhost"
  stomp_port: 61613
  web_port: 8161
```

#### Apache Artemis
```yaml
broker:
  type: "artemis"
  host: "localhost" 
  stomp_port: 61613
  web_port: 8161
```

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | `Enum` | Yes | - | Broker type: `activemq` or `artemis` |
| `host` | `String` | Yes | - | Broker hostname or IP address |
| `username` | `String` | Yes | - | STOMP authentication username |
| `password` | `String` | Yes | - | STOMP authentication password |
| `stomp_port` | `u16` | Yes | - | STOMP protocol port (usually 61613) |
| `web_port` | `u16` | Yes | - | Web management port (usually 8161) |
| `heartbeat_secs` | `u32` | Yes | - | Heartbeat interval in seconds |
| `broker_name` | `String` | No | `"localhost"` | Logical name for the broker |

### Environment Variable Support

For security, use environment variables for sensitive data:

```yaml
broker:
  username: "${STOMP_USERNAME}"
  password: "${STOMP_PASSWORD}"
  host: "${BROKER_HOST:-localhost}"
```

## 📬 Destinations Configuration

Define queues and topics that your service will use.

```yaml
destinations:
  queues:
    # Queue name -> STOMP destination path
    orders: "/queue/orders"
    priority_orders: "/queue/priority.orders"
    dead_letters: "/queue/DLQ"
    notifications: "/queue/user.notifications"
    
  topics:
    # Topic name -> STOMP destination path  
    events: "/topic/system.events"
    alerts: "/topic/monitoring.alerts"
    broadcasts: "/topic/public.announcements"
```

### Automatic Prefix Handling

The library automatically handles `/queue/` and `/topic/` prefixes for backward compatibility:

```yaml
destinations:
  queues:
    # Both formats work identically (clean format recommended):
    modern_queue: "orders"              # ✅ Clean format (recommended)
    legacy_queue: "/queue/orders"       # ⚠️ Legacy format (auto-normalized)
  topics:
    modern_topic: "events"              # ✅ Clean format (recommended) 
    legacy_topic: "/topic/events"       # ⚠️ Legacy format (auto-normalized)
```

**Effect**: The library strips prefixes internally and formats destinations appropriately for each broker type:
- **ActiveMQ**: Uses full STOMP paths (`/queue/orders`, `/topic/events`)
- **Artemis**: Uses clean names (`orders`, `events`)

### Queue Naming Conventions

| Pattern | Example | Use Case |
|---------|---------|----------|
| Simple | `/queue/orders` | Basic queues |
| Hierarchical | `/queue/payment.processing` | Organized by domain |
| Environment | `/queue/prod.orders` | Environment-specific |
| Service-specific | `/queue/orderservice.orders` | Multi-service setup |

### Topic Naming Conventions

| Pattern | Example | Use Case |
|---------|---------|----------|
| Domain-based | `/topic/user.events` | User-related events |
| System-wide | `/topic/system.alerts` | System notifications |
| Broadcast | `/topic/public.announcements` | Public broadcasts |

## ⚖️ Auto-Scaling Configuration

Configure intelligent auto-scaling based on queue metrics.

```yaml
scaling:
  enabled: true                        # Enable/disable auto-scaling
  interval_secs: 5                     # Monitoring interval
  workers:
    # Auto-scaling workers (min-max range)
    high_volume_queue: "2-8"           # Scale between 2-8 workers
    medium_queue: "1-4"                # Scale between 1-4 workers
    
    # Fixed workers (no scaling)
    critical_queue: "3"                # Always 3 workers
    low_volume_queue: "1"              # Always 1 worker
```

### Worker Configuration Patterns

| Format | Example | Behavior |
|--------|---------|----------|
| Range | `"1-4"` | Auto-scale between 1-4 workers |
| Fixed | `"2"` | Always maintain 2 workers |
| High capacity | `"5-20"` | Scale up to 20 workers for high load |

### Auto-Scaling Algorithm

The library uses a simple but effective algorithm:

1. **Monitor**: Query queue depth every `interval_secs`
2. **Calculate**: Determine optimal worker count based on queue depth
3. **Scale**: Adjust workers within configured min-max range
4. **Cool-down**: Wait 30 seconds before next scaling action

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | `Boolean` | No | `true` | Enable auto-scaling functionality |
| `interval_secs` | `u64` | Yes | - | Queue monitoring interval in seconds |
| `workers` | `Map<String, String>` | Yes | - | Queue-specific worker configurations |

## 👥 Consumer Configuration

Configure message acknowledgment and consumer behavior.

```yaml
consumers:
  ack_mode: "client_individual"        # Acknowledgment mode
```

### Acknowledgment Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `client_individual` | Acknowledge each message individually | Maximum reliability, slower throughput |
| `client` | Acknowledge messages in batches | Balanced reliability and performance |
| `auto` | Automatic acknowledgment | Maximum performance, less reliable |

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `ack_mode` | `String` | No | `"client_individual"` | Message acknowledgment strategy |

## 📝 Logging Configuration

Configure application logging behavior.

```yaml
logging:
  level: "info"                        # Log level
  output: "stdout"                     # Output destination
```

### Log Levels

| Level | Description | When to Use |
|-------|-------------|-------------|
| `error` | Error messages only | Production (minimal logging) |
| `warn` | Warnings and errors | Production (moderate logging) |
| `info` | Informational messages | Production (standard logging) |
| `debug` | Debug information | Development |
| `trace` | Detailed tracing | Development (verbose) |

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `level` | `String` | No | `"info"` | Minimum log level to output |
| `output` | `String` | No | `"stdout"` | Log output destination |

## 🛑 Shutdown Configuration

Configure graceful shutdown behavior.

```yaml
shutdown:
  timeout_secs: 30                     # Maximum shutdown time
  grace_period_secs: 5                 # Grace period for cleanup
```

### Shutdown Process

1. **Signal Reception**: Receive shutdown signal (SIGTERM, SIGINT)
2. **Graceful Stop**: Stop accepting new messages
3. **Processing**: Complete in-flight message processing
4. **Grace Period**: Allow final cleanup operations
5. **Force Stop**: Force termination after timeout

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `timeout_secs` | `u32` | No | `30` | Maximum time to wait for graceful shutdown |
| `grace_period_secs` | `u32` | No | `5` | Additional time for cleanup operations |

## 🔄 Retry Configuration

Configure retry behavior and resilience patterns.

```yaml
retry:
  max_attempts: -1                     # Maximum retry attempts (-1 = infinite)
  initial_delay_ms: 1000               # Initial retry delay
  max_delay_ms: 30000                  # Maximum retry delay
  backoff_multiplier: 2.0              # Exponential backoff multiplier
```

### Retry Strategies

#### Infinite Retries (Default)
```yaml
retry:
  max_attempts: -1                     # Never give up
  initial_delay_ms: 1000
  max_delay_ms: 30000
  backoff_multiplier: 2.0
```

#### Limited Retries
```yaml
retry:
  max_attempts: 5                      # Try maximum 5 times
  initial_delay_ms: 500
  max_delay_ms: 10000
  backoff_multiplier: 1.5
```

#### Fast Retry (Testing)
```yaml
retry:
  max_attempts: 3
  initial_delay_ms: 100
  max_delay_ms: 1000
  backoff_multiplier: 2.0
```

### Exponential Backoff

The retry delay is calculated as:
```
delay = min(initial_delay * (multiplier ^ attempt), max_delay)
```

Example with default settings:
- Attempt 1: 1,000ms
- Attempt 2: 2,000ms  
- Attempt 3: 4,000ms
- Attempt 4: 8,000ms
- Attempt 5+: 30,000ms (capped)

### Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `max_attempts` | `i32` | No | `-1` | Maximum retry attempts (-1 = infinite) |
| `initial_delay_ms` | `u64` | No | `1000` | Initial retry delay in milliseconds |
| `max_delay_ms` | `u64` | No | `30000` | Maximum retry delay in milliseconds |
| `backoff_multiplier` | `f64` | No | `2.0` | Exponential backoff multiplier |

## 📁 Complete Configuration Examples

### Development Configuration

```yaml
# config.dev.yaml
service:
  name: "my-service-dev"
  version: "0.1.0"
  description: "Development environment"

broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 10

destinations:
  queues:
    test: "/queue/test"
  topics:
    events: "/topic/test.events"

scaling:
  enabled: false
  interval_secs: 30
  workers:
    test: "1"

logging:
  level: "debug"
  output: "stdout"

shutdown:
  timeout_secs: 5
  grace_period_secs: 1

retry:
  max_attempts: 3
  initial_delay_ms: 100
  max_delay_ms: 1000
  backoff_multiplier: 2.0
```

### Production Configuration

```yaml
# config.prod.yaml
service:
  name: "order-processing-service"
  version: "1.0.0"
  description: "Production order processing service"

broker:
  type: "activemq"
  host: "${BROKER_HOST}"
  username: "${STOMP_USERNAME}"
  password: "${STOMP_PASSWORD}"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 30
  broker_name: "production-cluster"

destinations:
  queues:
    orders: "/queue/orders"
    priority_orders: "/queue/priority.orders"
    notifications: "/queue/notifications"
    dead_letters: "/queue/DLQ"
  topics:
    events: "/topic/order.events"
    alerts: "/topic/system.alerts"

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "2-10"
    priority_orders: "1-5"
    notifications: "1-3"
    dead_letters: "1"

consumers:
  ack_mode: "client_individual"

logging:
  level: "info"
  output: "stdout"

shutdown:
  timeout_secs: 45
  grace_period_secs: 10

retry:
  max_attempts: -1
  initial_delay_ms: 1000
  max_delay_ms: 60000
  backoff_multiplier: 2.0
```

### High-Throughput Configuration

```yaml
# config.highload.yaml
service:
  name: "high-throughput-processor"
  version: "2.0.0"
  description: "High-throughput message processor"

broker:
  type: "artemis"
  host: "artemis-cluster.internal"
  username: "${ARTEMIS_USER}"
  password: "${ARTEMIS_PASSWORD}"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 60

destinations:
  queues:
    bulk_processing: "/queue/bulk"
    real_time: "/queue/realtime"
    batch_jobs: "/queue/batch"

scaling:
  enabled: true
  interval_secs: 3
  workers:
    bulk_processing: "5-50"        # Heavy scaling for bulk work
    real_time: "10-20"             # Always maintain high capacity
    batch_jobs: "1-5"              # Moderate scaling

consumers:
  ack_mode: "client"               # Batch acknowledgments for performance

logging:
  level: "warn"                    # Minimal logging for performance

shutdown:
  timeout_secs: 120                # Allow time for bulk operations
  grace_period_secs: 30

retry:
  max_attempts: 10
  initial_delay_ms: 500
  max_delay_ms: 30000
  backoff_multiplier: 1.8
```

## 🔧 Configuration Management

### Loading Configuration

```rust
use stomp_activemq_autoscale::config::Config;

// Load from file
let config = Config::load("config.yaml")?;

// Access configuration values
println!("Service: {}", config.service.name);
println!("Broker: {}:{}", config.broker.host, config.broker.stomp_port);
```

### Environment Variable Substitution

The library supports environment variable substitution in configuration files:

```yaml
broker:
  host: "${BROKER_HOST:-localhost}"      # Default to "localhost"
  username: "${STOMP_USER}"              # Required environment variable
  password: "${STOMP_PASS}"              # Required environment variable
```

### Validation

Configuration is validated at load time:

- Required fields must be present
- Port numbers must be valid (1-65535)
- Enum values must match allowed options
- Worker configurations must be valid (e.g., "1-4" or "2")

### Configuration in Code

```rust
use stomp_activemq_autoscale::config::*;

// Access queue configuration
if let Some(queue_path) = config.get_queue_config("orders") {
    println!("Orders queue: {}", queue_path);
}

// Get worker scaling configuration
if let Some(worker_range) = config.get_queue_worker_range("orders") {
    println!("Orders workers: {}-{} (fixed: {})", 
        worker_range.min, worker_range.max, worker_range.is_fixed);
}

// Check if auto-scaling is enabled
if config.is_auto_scaling_enabled() {
    println!("Auto-scaling is enabled");
}
```

---

← **Previous**: [Installation Guide](Installation-Guide) | **Next**: [API Documentation](API-Documentation) →
