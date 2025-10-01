# Testing Guide

Comprehensive testing guide for the STOMP Auto-Scaling Service.

## 🧪 Testing Overview

The service includes multiple types of tests:
- **Unit Tests**: Test individual components and functions
- **Integration Tests**: Test broker connectivity and message flow
- **Load Tests**: Test auto-scaling behavior under load
- **Manual Tests**: Interactive testing with real brokers

## 🔧 Unit Tests

### Running Unit Tests

```bash
# Run all tests
cargo test

# Run with output
cargo test -- --nocapture

# Run specific test module
cargo test config

# Run specific test
cargo test test_config_loading

# Test with logging enabled
RUST_LOG=debug cargo test
```

### Test Categories

#### Configuration Tests
```bash
# Test configuration loading and validation
cargo test config

# Expected output
running 8 tests
test config::tests::test_valid_config ... ok
test config::tests::test_invalid_broker_type ... ok
test config::tests::test_missing_required_field ... ok
test config::tests::test_environment_variable_override ... ok
```

#### Service Tests
```bash
# Test STOMP service functionality
cargo test service

# Test auto-scaling logic
cargo test autoscaler

# Test consumer pool management
cargo test consumer_pool
```

### Writing Unit Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use anyhow::Result;

    #[tokio::test]
    async fn test_message_handler() -> Result<()> {
        let message = r#"{"order_id": 123, "amount": 99.99}"#;
        
        // Test your handler
        let result = handle_order_message(message.to_string()).await;
        
        assert!(result.is_ok());
        Ok(())
    }

    #[test]
    fn test_configuration_validation() {
        let config = Config {
            broker: BrokerConfig {
                broker_type: "invalid".to_string(),
                // ... other fields
            },
            // ... other sections
        };
        
        let result = validate_config(&config);
        assert!(result.is_err());
    }
}
```

## 🔗 Integration Tests

### Prerequisites

For integration tests, you need a running broker:

#### Using Docker (Recommended)

```bash
# Start ActiveMQ
docker run -d --name test-activemq \
  -p 61613:61613 -p 8161:8161 \
  apache/activemq-artemis

# Start Apache Artemis
docker run -d --name test-artemis \
  -p 61613:61613 -p 8161:8161 \
  -e ARTEMIS_USERNAME=admin \
  -e ARTEMIS_PASSWORD=admin \
  apache/activemq-artemis
```

#### Using Local Installation

Ensure your broker is running with:
- STOMP port: 61613
- Web console port: 8161
- Username/password: admin/admin

### Running Integration Tests

```bash
# Run all integration tests
cargo test --test integration

# Run with specific broker
BROKER_TYPE=activemq cargo test --test integration
BROKER_TYPE=artemis cargo test --test integration

# Run with custom broker host
BROKER_HOST=localhost cargo test --test integration
```

### Integration Test Examples

```rust
// tests/integration.rs
use stomp_activemq_autoscale::service::StompService;
use stomp_activemq_autoscale::config::Config;
use std::collections::HashMap;

#[tokio::test]
async fn test_send_receive_message() -> anyhow::Result<()> {
    let config = create_test_config();
    let mut service = StompService::new(config).await?;
    
    // Send a test message
    let message = "test message";
    service.send_queue("test_queue", message, HashMap::new()).await?;
    
    // Verify message was sent (check via broker API)
    let queue_size = get_queue_size("test_queue").await?;
    assert!(queue_size > 0);
    
    Ok(())
}

#[tokio::test]
async fn test_auto_scaling() -> anyhow::Result<()> {
    let config = create_scaling_test_config();
    let runner = StompRunner::new().with_config(config);
    
    // Send multiple messages to trigger scaling
    for i in 0..10 {
        send_test_message(&format!("message_{}", i)).await?;
    }
    
    // Verify scaling occurred
    tokio::time::sleep(Duration::from_secs(10)).await;
    let worker_count = get_worker_count("test_queue").await?;
    assert!(worker_count > 1);
    
    Ok(())
}
```

### Integration Test Configuration

Create `tests/test_config.yaml`:

```yaml
service:
  name: "test-service"

broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  broker_name: "localhost"

destinations:
  queues:
    test_queue: "/queue/test"
  topics:
    test_topic: "/topic/test"

scaling:
  enabled: true
  interval_secs: 2  # Faster for testing
  workers:
    test_queue: "1-3"
```

## 📊 Load Testing

### Setting Up Load Tests

```bash
# Build optimized version
cargo build --release

# Run with performance logging
RUST_LOG=info ./target/release/stomp_activemq_autoscale
```

### Load Test Scripts

Create `scripts/load_test.rs`:

```rust
use std::time::Duration;
use tokio::time::interval;
use std::collections::HashMap;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let config = load_test_config();
    let mut service = StompService::new(config).await?;
    
    let mut interval = interval(Duration::from_millis(100));
    let mut message_count = 0;
    
    loop {
        interval.tick().await;
        
        let message = format!(r#"{{"id": {}, "timestamp": "{}"}}"#, 
            message_count, 
            chrono::Utc::now().to_rfc3339()
        );
        
        service.send_queue("load_test", &message, HashMap::new()).await?;
        message_count += 1;
        
        if message_count % 100 == 0 {
            println!("Sent {} messages", message_count);
        }
        
        if message_count >= 1000 {
            break;
        }
    }
    
    println!("Load test completed: {} messages sent", message_count);
    Ok(())
}
```

### Load Test Configuration

```yaml
# load_test_config.yaml
scaling:
  enabled: true
  interval_secs: 1  # Aggressive scaling for load tests
  workers:
    load_test: "1-10"  # Allow high scaling

broker:
  heartbeat_secs: 10  # Shorter heartbeat for quick detection
```

### Monitoring During Load Tests

```bash
# Monitor service logs
tail -f service.log | grep -E "(Scaling|workers|queue_size)"

# Monitor broker via web console
# ActiveMQ: http://localhost:8161/admin
# Artemis: http://localhost:8161/console

# Monitor system resources
htop
```

### Expected Load Test Results

```
📈 Scaling up queue 'load_test': adding 2 workers (queue_size: 50, current: 1)
✅ Scaled up queue 'load_test': added 2 workers
📈 Scaling up queue 'load_test': adding 3 workers (queue_size: 120, current: 3)
✅ Scaled up queue 'load_test': added 3 workers
📉 Scaling down queue 'load_test': removing 2 workers (queue_size: 5, current: 6)
✅ Scaled down queue 'load_test': removed 2 workers
```

## 🖱️ Manual Testing

### Interactive Testing Setup

1. **Start the service with debug logging**:
   ```bash
   RUST_LOG=debug cargo run
   ```

2. **Open broker web console**:
   - ActiveMQ: http://localhost:8161/admin (admin/admin)
   - Artemis: http://localhost:8161/console (admin/admin)

3. **Send test messages via web console**:
   - Navigate to "Send" or "Produce Message"
   - Send to configured queues/topics
   - Observe service logs for message processing

### Manual Test Scenarios

#### Scenario 1: Basic Message Flow
1. Send 1 message to `orders` queue
2. Verify message is processed
3. Check logs for processing confirmation

#### Scenario 2: Auto-Scaling Trigger
1. Send 10+ messages rapidly to a queue
2. Observe scaling up in logs
3. Wait for queue to empty
4. Observe scaling down

#### Scenario 3: Connection Recovery
1. Stop the broker while service is running
2. Observe reconnection attempts in logs
3. Restart broker
4. Verify service reconnects and resumes processing

#### Scenario 4: Topic Broadcasting
1. Send message to a topic
2. Verify all subscribers receive the message
3. Check for duplicate processing

### Manual Testing Checklist

- [ ] Service starts successfully
- [ ] Connects to broker
- [ ] Processes queue messages
- [ ] Processes topic messages  
- [ ] Auto-scaling works (up and down)
- [ ] Reconnects after broker restart
- [ ] Graceful shutdown works
- [ ] Configuration validation works
- [ ] Error handling works
- [ ] Logs are informative

## 🔍 Test Debugging

### Common Test Issues

| Issue | Symptoms | Solution |
|-------|----------|----------|
| **Tests hang** | Tests never complete | Check broker connectivity, increase timeouts |
| **Connection refused** | Cannot connect to broker | Verify broker is running on correct ports |
| **Authentication failed** | 401 errors | Check test credentials match broker config |
| **Scaling not triggered** | Workers don't scale up | Verify web console is accessible, check API endpoints |
| **Messages not received** | Handlers not called | Check queue/topic names, verify subscriptions |

### Test Debugging Commands

```bash
# Check if broker is running
telnet localhost 61613

# Test broker API access
curl -u admin:admin "http://localhost:8161/api/jolokia/version"

# Run single test with full output
cargo test test_name -- --nocapture

# Run tests with environment variables
RUST_LOG=debug BROKER_HOST=localhost cargo test
```

### Debug Test Configuration

```yaml
# debug_test_config.yaml
service:
  name: "debug-test"

broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  broker_name: "localhost"
  heartbeat_secs: 5  # Short heartbeat for quick feedback

destinations:
  queues:
    debug_queue: "/queue/debug"

scaling:
  enabled: true
  interval_secs: 1  # Very frequent for debugging
  workers:
    debug_queue: "1-2"  # Simple scaling range

logging:
  level: "trace"  # Maximum verbosity
```

## 📈 Test Metrics and Reporting

### Test Coverage

```bash
# Install coverage tool
cargo install cargo-tarpaulin

# Run tests with coverage
cargo tarpaulin --out Html

# Open coverage report
open tarpaulin-report.html
```

### Performance Benchmarks

```bash
# Install benchmarking tool
cargo install cargo-criterion

# Run benchmarks
cargo bench

# View benchmark results
open target/criterion/report/index.html
```

### Continuous Integration

Example `.github/workflows/test.yml`:

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      activemq:
        image: apache/activemq-artemis
        ports:
          - 61613:61613
          - 8161:8161
        env:
          ARTEMIS_USERNAME: admin
          ARTEMIS_PASSWORD: admin
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Install Rust
      uses: actions-rs/toolchain@v1
      with:
        toolchain: stable
        
    - name: Run tests
      run: |
        cargo test --verbose
        cargo test --test integration --verbose
      env:
        RUST_LOG: info
        BROKER_HOST: localhost
```

## ⏭️ Next Steps

After running tests successfully:

1. **Review [Deployment](Deployment.md)** - Prepare for production deployment
2. **Check [Monitoring](Monitoring.md)** - Set up production monitoring
3. **See [API Reference](API-Reference.md)** - Integrate the service into your application