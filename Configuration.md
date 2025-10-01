# Configuration Reference

Complete configuration guide for the STOMP Auto-Scaling Service.

## 📝 Configuration File Structure

The service uses YAML configuration files. The default file is `config.yaml` in the project root.

### Basic Configuration Template

```yaml
# Service metadata
service:
  name: "stomp-service"
  version: "1.0.0"
  description: "Production STOMP messaging service"

# Broker configuration
broker:
  type: "activemq"              # Required: "activemq" or "artemis"
  host: "localhost"             # Required: Broker hostname
  username: "admin"             # Required: STOMP username
  password: "admin"             # Required: STOMP password
  stomp_port: 61613            # Required: STOMP port
  web_port: 8161               # Required: Web console port
  heartbeat_secs: 30           # Optional: Heartbeat interval
  broker_name: "localhost"     # Required: Broker name for API calls

# Message destinations
destinations:
  queues:                      # Queue definitions
    default: "/queue/demo"
    api_requests: "/queue/api.requests"
    errors: "/queue/errors"
  topics:                      # Topic definitions
    notifications: "/topic/notifications"
    events: "/topic/events"

# Auto-scaling configuration
scaling:
  enabled: true                # Enable/disable auto-scaling
  interval_secs: 5            # Monitor interval in seconds
  workers:                    # Worker configuration per destination
    default: "1-4"            # Range: min-max workers
    api_requests: "2-6"       # Range: min-max workers
    errors: "2"               # Fixed: exact worker count
```

## 🔧 Broker Configuration

### ActiveMQ Configuration

```yaml
broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 30
  broker_name: "localhost"     # ActiveMQ uses "localhost"
```

### Apache Artemis Configuration

```yaml
broker:
  type: "artemis"
  host: "10.0.7.127"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 30
  broker_name: "broker"        # Artemis typically uses "broker"
```

### Broker Configuration Options

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | ✅ | Broker type: `"activemq"` or `"artemis"` |
| `host` | string | ✅ | Broker server hostname or IP |
| `username` | string | ✅ | STOMP authentication username |
| `password` | string | ✅ | STOMP authentication password |
| `stomp_port` | number | ✅ | STOMP messaging port (usually 61613) |
| `web_port` | number | ✅ | Web console port for monitoring |
| `heartbeat_secs` | number | ❌ | Connection heartbeat interval (default: 30) |
| `broker_name` | string | ✅ | Broker name for API queries |

## 📬 Destinations Configuration

### Queue Destinations

Queues use competing consumer pattern - messages are load-balanced across workers.

```yaml
destinations:
  queues:
    # ActiveMQ format
    orders: "/queue/orders"
    payments: "/queue/payments"
    notifications: "/queue/notifications"
    
    # Artemis format (no /queue/ prefix)
    artemis_queue: "jns.db.transaction"
    artemis_orders: "orders.processing"
```

### Topic Destinations

Topics use publish-subscribe pattern - all subscribers receive all messages.

```yaml
destinations:
  topics:
    # ActiveMQ format
    events: "/topic/events"
    alerts: "/topic/alerts"
    broadcasts: "/topic/broadcasts"
    
    # Artemis format (no /topic/ prefix typically)
    artemis_events: "events.system"
```

## ⚡ Auto-Scaling Configuration

### Scaling Options

```yaml
scaling:
  enabled: true                    # Global enable/disable
  interval_secs: 5                # Monitor frequency
  workers:
    # Auto-scaling ranges
    high_volume: "2-8"            # Scale between 2-8 workers
    medium_volume: "1-4"          # Scale between 1-4 workers
    low_volume: "1-2"             # Scale between 1-2 workers
    
    # Fixed worker counts
    critical: "4"                 # Always exactly 4 workers
    background: "1"               # Always exactly 1 worker
```

### Scaling Behavior

| Configuration | Behavior |
|---------------|----------|
| `"1-4"` | Auto-scale between 1 and 4 workers based on queue depth |
| `"2"` | Fixed 2 workers, no auto-scaling |
| `"0-10"` | Can scale down to 0 (pause) or up to 10 workers |

### Scaling Algorithm

1. **Monitor**: Check queue depth every `interval_secs`
2. **Calculate**: Optimal workers = queue_depth / target_messages_per_worker
3. **Constrain**: Apply min/max limits from configuration
4. **Cooldown**: Wait 30 seconds before next scaling action

## 🔧 Advanced Configuration

### Consumer Behavior (Optional)

```yaml
consumers:
  ack_mode: "client_individual"    # Message acknowledgment mode
  prefetch_count: 10               # Number of messages to prefetch
  max_redeliveries: 3              # Maximum redelivery attempts
```

### Retry/Reconnection Settings (Optional)

```yaml
retry:
  max_attempts: -1                 # Infinite retries (-1) or max attempts
  initial_delay_ms: 1000          # Start with 1 second delay
  max_delay_ms: 30000             # Cap at 30 seconds
  backoff_multiplier: 2.0         # Exponential backoff factor
```

### Graceful Shutdown (Optional)

```yaml
shutdown:
  timeout_secs: 30                # Maximum shutdown time
  grace_period_secs: 5            # Grace period for cleanup
  force_after_secs: 60            # Force shutdown after timeout
```

### Logging Configuration (Optional)

```yaml
logging:
  level: "info"                   # Log level: trace, debug, info, warn, error
  output: "stdout"                # Output destination
  format: "json"                  # Log format: json, text
```

## 🌍 Environment Variables

Override any configuration value using environment variables:

### Broker Settings
```bash
export ACTIVEMQ_HOST=production.activemq.com
export ACTIVEMQ_STOMP_PORT=61613
export ACTIVEMQ_USERNAME=prod_user
export ACTIVEMQ_PASSWORD=secure_password
export ACTIVEMQ_WEB_PORT=8161
```

### Scaling Settings
```bash
export SCALING_ENABLED=true
export SCALING_INTERVAL_SECS=10
```

### Service Settings
```bash
export SERVICE_NAME=production-stomp
export SERVICE_VERSION=2.0.0
```

### Logging
```bash
export RUST_LOG=info                    # Global log level
export RUST_LOG=stomp_service=debug     # Component-specific logging
```

## 📋 Configuration Examples

### High-Throughput Configuration

```yaml
service:
  name: "high-throughput-stomp"

broker:
  type: "activemq"
  host: "activemq-cluster.prod.com"
  heartbeat_secs: 60               # Less frequent heartbeats

scaling:
  enabled: true
  interval_secs: 3                 # More frequent monitoring
  workers:
    high_volume: "8-32"            # Higher maximum workers
    medium_volume: "4-16"
    batch_processing: "16"         # High fixed worker count

consumers:
  prefetch_count: 50               # Higher prefetch for throughput
```

### Low-Latency Configuration

```yaml
service:
  name: "low-latency-stomp"

broker:
  type: "artemis"
  host: "artemis.prod.com"
  heartbeat_secs: 10               # Quick failure detection

scaling:
  enabled: true
  interval_secs: 1                 # Very frequent monitoring
  workers:
    realtime: "4-8"                # Keep workers ready
    priority: "8"                  # Always high worker count

consumers:
  prefetch_count: 1                # Low prefetch for latency
```

### Development Configuration

```yaml
service:
  name: "dev-stomp"

broker:
  type: "activemq"
  host: "localhost"

scaling:
  enabled: false                   # Disable auto-scaling for dev
  workers:
    test_queue: "1"                # Single worker for testing

logging:
  level: "debug"                   # Verbose logging for development
```

## ✅ Configuration Validation

The service validates configuration on startup:

- **Required fields** must be present
- **Broker type** must be valid (`activemq` or `artemis`)
- **Ports** must be valid numbers
- **Worker ranges** must be properly formatted
- **Scaling intervals** must be positive numbers

### Validation Errors

```bash
❌ Error: Missing required field 'broker.host'
❌ Error: Invalid broker type 'invalid' - must be 'activemq' or 'artemis'
❌ Error: Invalid worker range 'abc' - use format 'min-max' or 'fixed'
```

## 🔍 Configuration Testing

### Validate Configuration

```bash
# Dry run to validate config
cargo run -- --dry-run

# Test with specific config file
cargo run -- --config test_config.yaml --dry-run
```

### Configuration Schema

The service expects a specific schema. Here's a minimal valid configuration:

```yaml
broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  broker_name: "localhost"
```

## ⏭️ Next Steps

- Learn about [Multi-Broker Support](Multi-Broker-Support.md)
- Check [API Reference](API-Reference.md) for usage examples
- See [Deployment](Deployment.md) for production configurations