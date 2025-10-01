# Testing Guide

Complete guide for testing applications built with the STOMP ActiveMQ Autoscale library. This covers unit testing, integration testing, and continuous integration setups.

## 🧪 Testing Strategy

### Testing Pyramid

```
    ┌─────────────────┐
    │   E2E Tests     │  ← Few, expensive, slow
    │                 │
    ├─────────────────┤
    │ Integration     │  ← Some, moderate cost
    │ Tests           │
    ├─────────────────┤
    │   Unit Tests    │  ← Many, fast, cheap
    │                 │
    └─────────────────┘
```

### Test Categories

| Test Type | Purpose | Tools | Speed |
|-----------|---------|-------|-------|
| **Unit Tests** | Test individual functions and components | `tokio-test`, `mockall` | Fast |
| **Integration Tests** | Test with real brokers | `testcontainers` | Medium |
| **End-to-End Tests** | Full application scenarios | Docker Compose | Slow |

## 🔨 Unit Testing

### Testing Message Handlers

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tokio_test;
    
    #[tokio::test]
    async fn test_order_processing_success() {
        let order_json = r#"{
            "id": "order-123",
            "customer_id": "customer-456",
            "items": [
                {"name": "Product A", "price": 10.0, "quantity": 2}
            ],
            "total": 20.0
        }"#;
        
        let result = process_order(order_json.to_string()).await;
        assert!(result.is_ok());
    }
    
    #[tokio::test]
    async fn test_order_processing_invalid_json() {
        let invalid_json = "not valid json";
        
        let result = process_order(invalid_json.to_string()).await;
        assert!(result.is_err());
        
        let error = result.unwrap_err();
        assert!(error.to_string().contains("Failed to parse order"));
    }
    
    #[tokio::test]
    async fn test_order_processing_validation_failure() {
        let order_json = r#"{
            "id": "order-123",
            "customer_id": "customer-456",
            "items": [],
            "total": -10.0
        }"#;
        
        let result = process_order(order_json.to_string()).await;
        assert!(result.is_err());
        
        let error = result.unwrap_err();
        assert!(error.to_string().contains("Invalid order"));
    }
}
```

### Testing with Mocks

```rust
use mockall::*;
use std::sync::Arc;

// Define trait for mocking
#[automock]
trait MessageProducer: Send + Sync {
    async fn send_queue(&mut self, queue: &str, message: &str) -> anyhow::Result<()>;
    async fn send_topic(&mut self, topic: &str, message: &str) -> anyhow::Result<()>;
}

// Service that depends on MessageProducer
pub struct OrderService {
    producer: Arc<tokio::sync::Mutex<dyn MessageProducer>>,
}

impl OrderService {
    pub fn new(producer: Arc<tokio::sync::Mutex<dyn MessageProducer>>) -> Self {
        Self { producer }
    }
    
    pub async fn process_order(&self, order: &Order) -> anyhow::Result<()> {
        // Validate order
        if order.total <= 0.0 {
            return Err(anyhow::anyhow!("Invalid order total"));
        }
        
        // Send confirmation
        let confirmation = serde_json::json!({
            "order_id": order.id,
            "status": "confirmed",
            "timestamp": chrono::Utc::now().to_rfc3339()
        });
        
        let mut producer = self.producer.lock().await;
        producer.send_queue("order_confirmations", &confirmation.to_string()).await?;
        
        // Send notification
        producer.send_topic("notifications", 
            &format!("Order {} confirmed", order.id)).await?;
        
        Ok(())
    }
}

#[cfg(test)]
mod service_tests {
    use super::*;
    
    #[tokio::test]
    async fn test_order_service_success() {
        let mut mock_producer = MockMessageProducer::new();
        
        // Set expectations
        mock_producer
            .expect_send_queue()
            .withf(|queue, message| {
                queue == "order_confirmations" && 
                message.contains("order-123") &&
                message.contains("confirmed")
            })
            .times(1)
            .returning(|_, _| Ok(()));
            
        mock_producer
            .expect_send_topic()
            .with(eq("notifications"), eq("Order order-123 confirmed"))
            .times(1)
            .returning(|_, _| Ok(()));
        
        let service = OrderService::new(Arc::new(tokio::sync::Mutex::new(mock_producer)));
        
        let order = Order {
            id: "order-123".to_string(),
            customer_id: "customer-456".to_string(),
            items: vec![],
            total: 99.99,
        };
        
        let result = service.process_order(&order).await;
        assert!(result.is_ok());
    }
    
    #[tokio::test]
    async fn test_order_service_validation_failure() {
        let mock_producer = MockMessageProducer::new();
        let service = OrderService::new(Arc::new(tokio::sync::Mutex::new(mock_producer)));
        
        let invalid_order = Order {
            id: "order-123".to_string(),
            customer_id: "customer-456".to_string(),
            items: vec![],
            total: -10.0,  // Invalid total
        };
        
        let result = service.process_order(&invalid_order).await;
        assert!(result.is_err());
        assert!(result.unwrap_err().to_string().contains("Invalid order total"));
    }
}
```

### Testing Configuration

```rust
#[cfg(test)]
mod config_tests {
    use super::*;
    use tempfile::NamedTempFile;
    use std::io::Write;
    
    fn create_test_config() -> String {
        r#"
service:
  name: "test-service"
  version: "1.0.0"
  description: "Test service"

broker:
  type: "activemq"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 30

destinations:
  queues:
    orders: "/queue/orders"
  topics:
    events: "/topic/events"

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "1-4"
        "#.to_string()
    }
    
    #[test]
    fn test_config_loading() {
        let config_content = create_test_config();
        let mut temp_file = NamedTempFile::new().unwrap();
        writeln!(temp_file, "{}", config_content).unwrap();
        
        let config = Config::load(temp_file.path().to_str().unwrap()).unwrap();
        
        assert_eq!(config.service.name, "test-service");
        assert_eq!(config.broker.host, "localhost");
        assert_eq!(config.broker.stomp_port, 61613);
    }
    
    #[test]
    fn test_config_validation() {
        let config_content = create_test_config();
        let mut temp_file = NamedTempFile::new().unwrap();
        writeln!(temp_file, "{}", config_content).unwrap();
        
        let config = Config::load(temp_file.path().to_str().unwrap()).unwrap();
        
        // Test worker range parsing
        let worker_range = config.get_queue_worker_range("orders").unwrap();
        assert_eq!(worker_range.min, 1);
        assert_eq!(worker_range.max, 4);
        assert!(!worker_range.is_fixed);
    }
    
    #[test]
    fn test_invalid_config() {
        let invalid_config = r#"
service:
  name: ""  # Invalid: empty name
broker:
  type: "unknown_broker"  # Invalid broker type
        "#;
        
        let mut temp_file = NamedTempFile::new().unwrap();
        writeln!(temp_file, "{}", invalid_config).unwrap();
        
        let result = Config::load(temp_file.path().to_str().unwrap());
        assert!(result.is_err());
    }
}
```

## 🐳 Integration Testing

### Using TestContainers

First, add TestContainers to your `Cargo.toml`:

```toml
[dev-dependencies]
testcontainers = "0.15"
tokio-test = "0.4"
```

### Integration Test Setup

```rust
#[cfg(test)]
mod integration_tests {
    use super::*;
    use testcontainers::*;
    use std::sync::Arc;
    use tokio::sync::Mutex;
    
    struct TestEnvironment {
        _container: Container<'static, clients::Cli, images::generic::GenericImage>,
        config: Config,
    }
    
    impl TestEnvironment {
        async fn setup() -> Self {
            let docker = clients::Cli::default();
            
            // Start ActiveMQ container
            let container = docker.run(
                images::generic::GenericImage::new("apache/activemq-classic", "latest")
                    .with_exposed_port(61613)
                    .with_exposed_port(8161)
                    .with_env_var("ACTIVEMQ_ADMIN_LOGIN", "admin")
                    .with_env_var("ACTIVEMQ_ADMIN_PASSCODE", "admin")
            );
            
            let stomp_port = container.get_host_port_ipv4(61613);
            let web_port = container.get_host_port_ipv4(8161);
            
            // Wait for broker to be ready
            tokio::time::sleep(tokio::time::Duration::from_secs(10)).await;
            
            // Create test configuration
            let config = Config {
                service: ServiceConfig {
                    name: "integration-test".to_string(),
                    version: "1.0.0".to_string(),
                    description: "Integration test service".to_string(),
                },
                broker: BrokerConfig {
                    broker_type: BrokerType::ActiveMQ,
                    host: "localhost".to_string(),
                    username: "admin".to_string(),
                    password: "admin".to_string(),
                    stomp_port,
                    web_port,
                    heartbeat_secs: 10,
                    broker_name: "test-broker".to_string(),
                },
                destinations: DestinationsConfig {
                    queues: {
                        let mut queues = std::collections::HashMap::new();
                        queues.insert("test_queue".to_string(), "/queue/test".to_string());
                        queues
                    },
                    topics: {
                        let mut topics = std::collections::HashMap::new();
                        topics.insert("test_topic".to_string(), "/topic/test".to_string());
                        topics
                    },
                },
                scaling: ScalingConfig {
                    enabled: false,
                    interval_secs: 30,
                    workers: std::collections::HashMap::new(),
                },
                consumers: ConsumersConfig::default(),
                logging: LoggingConfig::default(),
                shutdown: ShutdownConfig::default(),
                retry: RetryConfig::default(),
            };
            
            Self {
                _container: container,
                config,
            }
        }
    }
    
    #[tokio::test]
    #[ignore = "requires docker"]
    async fn test_producer_integration() {
        let env = TestEnvironment::setup().await;
        
        // Test producer
        let mut producer = StompProducer::new(env.config).await.unwrap();
        
        // Send test messages
        producer.send_queue("test_queue", "integration test message").await.unwrap();
        
        // Send with headers
        let mut headers = std::collections::HashMap::new();
        headers.insert("test-header".to_string(), "test-value".to_string());
        
        producer.send_queue_with_headers(
            "test_queue",
            "message with headers",
            headers
        ).await.unwrap();
        
        producer.disconnect().await.unwrap();
    }
    
    #[tokio::test]
    #[ignore = "requires docker"]
    async fn test_consumer_integration() {
        let env = TestEnvironment::setup().await;
        
        // Track received messages
        let received_messages = Arc::new(Mutex::new(Vec::new()));
        let received_clone = received_messages.clone();
        
        // Create consumer
        let listener = StompListener::new(env.config.clone())
            .add_queue("test_queue", move |msg| {
                let received = received_clone.clone();
                async move {
                    received.lock().await.push(msg);
                    Ok(())
                }
            });
        
        let handle = listener.run_background();
        
        // Give consumer time to start
        tokio::time::sleep(tokio::time::Duration::from_secs(2)).await;
        
        // Send test message
        let mut producer = StompProducer::new(env.config).await.unwrap();
        producer.send_queue("test_queue", "consumer integration test").await.unwrap();
        
        // Wait for message processing
        tokio::time::sleep(tokio::time::Duration::from_secs(3)).await;
        
        // Shutdown
        handle.shutdown();
        
        // Verify message was received
        let messages = received_messages.lock().await;
        assert_eq!(messages.len(), 1);
        assert_eq!(messages[0], "consumer integration test");
    }
    
    #[tokio::test]
    #[ignore = "requires docker"]
    async fn test_full_workflow_integration() {
        let env = TestEnvironment::setup().await;
        
        // Track processed orders
        let processed_orders = Arc::new(Mutex::new(Vec::new()));
        let orders_clone = processed_orders.clone();
        
        // Order processing handler
        let order_handler = move |msg: String| {
            let orders = orders_clone.clone();
            async move {
                let order: serde_json::Value = serde_json::from_str(&msg)?;
                orders.lock().await.push(order["id"].as_str().unwrap().to_string());
                Ok(())
            }
        };
        
        // Setup consumer
        let listener = StompListener::new(env.config.clone())
            .add_queue("test_queue", order_handler);
            
        let handle = listener.run_background();
        
        // Wait for setup
        tokio::time::sleep(tokio::time::Duration::from_secs(2)).await;
        
        // Send test orders
        let mut producer = StompProducer::new(env.config).await.unwrap();
        
        for i in 1..=5 {
            let order = serde_json::json!({
                "id": format!("order-{}", i),
                "customer": "test-customer",
                "total": 100.0 * i as f64
            });
            
            producer.send_queue("test_queue", &order.to_string()).await.unwrap();
        }
        
        // Wait for processing
        tokio::time::sleep(tokio::time::Duration::from_secs(5)).await;
        
        // Shutdown
        handle.shutdown();
        
        // Verify all orders were processed
        let orders = processed_orders.lock().await;
        assert_eq!(orders.len(), 5);
        
        for i in 1..=5 {
            assert!(orders.contains(&format!("order-{}", i)));
        }
    }
}
```

### Performance Testing

```rust
#[cfg(test)]
mod performance_tests {
    use super::*;
    use std::sync::atomic::{AtomicU64, Ordering};
    use std::time::Instant;
    
    #[tokio::test]
    #[ignore = "performance test"]
    async fn test_producer_throughput() {
        let env = TestEnvironment::setup().await;
        let mut producer = StompProducer::new(env.config).await.unwrap();
        
        const MESSAGE_COUNT: u64 = 1000;
        let start = Instant::now();
        
        for i in 0..MESSAGE_COUNT {
            let message = format!("Performance test message {}", i);
            producer.send_queue("test_queue", &message).await.unwrap();
        }
        
        let duration = start.elapsed();
        let messages_per_second = MESSAGE_COUNT as f64 / duration.as_secs_f64();
        
        println!("Sent {} messages in {:?}", MESSAGE_COUNT, duration);
        println!("Throughput: {:.2} messages/second", messages_per_second);
        
        // Assert minimum throughput (adjust based on your requirements)
        assert!(messages_per_second > 100.0, "Throughput too low: {}", messages_per_second);
    }
    
    #[tokio::test]
    #[ignore = "performance test"]
    async fn test_consumer_throughput() {
        let env = TestEnvironment::setup().await;
        
        const MESSAGE_COUNT: u64 = 1000;
        let processed_count = Arc::new(AtomicU64::new(0));
        let processed_clone = processed_count.clone();
        
        let start = Instant::now();
        let start_clone = start.clone();
        
        // Fast message handler
        let handler = move |_msg: String| {
            let count = processed_clone.clone();
            async move {
                count.fetch_add(1, Ordering::Relaxed);
                Ok(())
            }
        };
        
        // Setup consumer
        let listener = StompListener::new(env.config.clone())
            .add_queue("test_queue", handler);
            
        let handle = listener.run_background();
        tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
        
        // Send messages as fast as possible
        let mut producer = StompProducer::new(env.config).await.unwrap();
        
        for i in 0..MESSAGE_COUNT {
            let message = format!("Throughput test {}", i);
            producer.send_queue("test_queue", &message).await.unwrap();
        }
        
        // Wait for all messages to be processed
        while processed_count.load(Ordering::Relaxed) < MESSAGE_COUNT {
            tokio::time::sleep(tokio::time::Duration::from_millis(100)).await;
        }
        
        let duration = start.elapsed();
        handle.shutdown();
        
        let messages_per_second = MESSAGE_COUNT as f64 / duration.as_secs_f64();
        
        println!("Processed {} messages in {:?}", MESSAGE_COUNT, duration);
        println!("Consumer throughput: {:.2} messages/second", messages_per_second);
        
        assert!(messages_per_second > 200.0, "Consumer throughput too low: {}", messages_per_second);
    }
}
```

## 🎯 End-to-End Testing

### Docker Compose for E2E Tests

```yaml
# docker-compose.e2e.yml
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
      interval: 10s
      timeout: 5s
      retries: 5

  app:
    build:
      context: .
      dockerfile: Dockerfile.test
    depends_on:
      activemq:
        condition: service_healthy
    environment:
      - RUST_LOG=info
      - BROKER_HOST=activemq
      - BROKER_PORT=61613
      - BROKER_USERNAME=admin
      - BROKER_PASSWORD=admin
    volumes:
      - ./config.e2e.yaml:/app/config.yaml

  test-runner:
    build:
      context: .
      dockerfile: Dockerfile.test
    depends_on:
      - app
      - activemq
    command: ["cargo", "test", "--features", "e2e-tests"]
    environment:
      - RUST_LOG=debug
    volumes:
      - ./:/workspace
    working_dir: /workspace
```

### E2E Test Implementation

```rust
#[cfg(feature = "e2e-tests")]
mod e2e_tests {
    use super::*;
    use reqwest;
    use serde_json::Value;
    
    async fn wait_for_broker(host: &str, port: u16, timeout_secs: u64) -> anyhow::Result<()> {
        let client = reqwest::Client::new();
        let url = format!("http://{}:{}/admin/", host, port);
        
        for _ in 0..timeout_secs {
            if let Ok(response) = client.get(&url).send().await {
                if response.status().is_success() {
                    return Ok(());
                }
            }
            tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
        }
        
        Err(anyhow::anyhow!("Broker not ready after {} seconds", timeout_secs))
    }
    
    #[tokio::test]
    async fn test_complete_application_flow() {
        // Wait for broker to be ready
        wait_for_broker("localhost", 8161, 30).await.unwrap();
        
        // Load production-like configuration
        let config = Config::load("config.e2e.yaml").unwrap();
        
        // Test the complete flow: produce -> consume -> process
        let processed_orders = Arc::new(Mutex::new(Vec::new()));
        let orders_clone = processed_orders.clone();
        
        // Setup realistic message handler
        let order_processor = move |msg: String| {
            let orders = orders_clone.clone();
            async move {
                // Simulate real processing time
                tokio::time::sleep(tokio::time::Duration::from_millis(100)).await;
                
                let order: Value = serde_json::from_str(&msg)?;
                let order_id = order["id"].as_str().unwrap().to_string();
                
                // Simulate validation and processing
                if order["total"].as_f64().unwrap() > 0.0 {
                    orders.lock().await.push(order_id);
                    println!("✅ Processed order: {}", order["id"]);
                } else {
                    return Err(anyhow::anyhow!("Invalid order total"));
                }
                
                Ok(())
            }
        };
        
        // Start consumer
        let listener = StompListener::new(config.clone())
            .add_queue("orders", order_processor);
            
        let handle = listener.run_background();
        
        // Wait for consumer to be ready
        tokio::time::sleep(tokio::time::Duration::from_secs(3)).await;
        
        // Send realistic test data
        let mut producer = StompProducer::new(config).await.unwrap();
        
        let test_orders = vec![
            serde_json::json!({
                "id": "e2e-order-1",
                "customer_id": "customer-123",
                "items": [{"name": "Product A", "price": 29.99, "quantity": 2}],
                "total": 59.98,
                "timestamp": chrono::Utc::now().to_rfc3339()
            }),
            serde_json::json!({
                "id": "e2e-order-2",
                "customer_id": "customer-456",
                "items": [{"name": "Product B", "price": 49.99, "quantity": 1}],
                "total": 49.99,
                "timestamp": chrono::Utc::now().to_rfc3339()
            }),
        ];
        
        // Send orders with realistic timing
        for order in &test_orders {
            producer.send_queue("orders", &order.to_string()).await.unwrap();
            tokio::time::sleep(tokio::time::Duration::from_millis(500)).await;
        }
        
        // Wait for processing
        tokio::time::sleep(tokio::time::Duration::from_secs(5)).await;
        
        // Verify results
        let processed = processed_orders.lock().await;
        assert_eq!(processed.len(), 2);
        assert!(processed.contains(&"e2e-order-1".to_string()));
        assert!(processed.contains(&"e2e-order-2".to_string()));
        
        // Graceful shutdown
        handle.shutdown_and_wait().await.unwrap();
        
        println!("🎉 E2E test completed successfully");
    }
}
```

## 🔄 Continuous Integration

### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  CARGO_TERM_COLOR: always

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Rust
      uses: actions-rs/toolchain@v1
      with:
        toolchain: stable
        override: true
        components: rustfmt, clippy
    
    - name: Cache cargo
      uses: actions/cache@v3
      with:
        path: |
          ~/.cargo/registry
          ~/.cargo/git
          target
        key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}
    
    - name: Check formatting
      run: cargo fmt -- --check
    
    - name: Run clippy
      run: cargo clippy -- -D warnings
    
    - name: Run unit tests
      run: cargo test --lib
    
  integration-tests:
    runs-on: ubuntu-latest
    
    services:
      activemq:
        image: apache/activemq-classic:latest
        ports:
          - 61613:61613
          - 8161:8161
        env:
          ACTIVEMQ_ADMIN_LOGIN: admin
          ACTIVEMQ_ADMIN_PASSCODE: admin
        options: >-
          --health-cmd "curl -f http://localhost:8161/admin/ || exit 1"
          --health-interval 30s
          --health-timeout 10s
          --health-retries 3
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Rust
      uses: actions-rs/toolchain@v1
      with:
        toolchain: stable
        override: true
    
    - name: Wait for ActiveMQ
      run: |
        for i in {1..30}; do
          if curl -f http://localhost:8161/admin/; then
            echo "ActiveMQ is ready"
            break
          fi
          echo "Waiting for ActiveMQ... ($i/30)"
          sleep 2
        done
    
    - name: Run integration tests
      run: cargo test integration_tests
      env:
        BROKER_HOST: localhost
        BROKER_PORT: 61613
        BROKER_USERNAME: admin
        BROKER_PASSWORD: admin
  
  e2e-tests:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Rust
      uses: actions-rs/toolchain@v1
      with:
        toolchain: stable
        override: true
    
    - name: Build test image
      run: docker build -f Dockerfile.test -t stomp-test .
    
    - name: Run E2E tests
      run: |
        docker-compose -f docker-compose.e2e.yml up --build --abort-on-container-exit
        docker-compose -f docker-compose.e2e.yml down
```

### Test Configuration Files

```yaml
# config.test.yaml
service:
  name: "test-service"
  version: "0.1.0"
  description: "Test configuration"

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
    test_queue: "/queue/test"
    orders: "/queue/orders"
  topics:
    test_topic: "/topic/test"

scaling:
  enabled: false
  interval_secs: 30
  workers: {}

retry:
  max_attempts: 3
  initial_delay_ms: 100
  max_delay_ms: 1000
  backoff_multiplier: 2.0
```

### Test Dockerfile

```dockerfile
# Dockerfile.test
FROM rust:1.75-slim

WORKDIR /app

# Install dependencies
RUN apt-get update && apt-get install -y \
    pkg-config \
    libssl-dev \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy source code
COPY . .

# Build tests
RUN cargo test --no-run

# Default command for tests
CMD ["cargo", "test"]
```

## 📊 Test Metrics and Coverage

### Code Coverage with Tarpaulin

```bash
# Install tarpaulin
cargo install cargo-tarpaulin

# Generate coverage report
cargo tarpaulin --out html --output-dir coverage/

# Generate coverage with exclusions
cargo tarpaulin \
    --exclude-files "examples/*" \
    --exclude-files "tests/*" \
    --out html \
    --output-dir coverage/
```

### Makefile for Common Test Tasks

```makefile
# Makefile
.PHONY: test test-unit test-integration test-e2e coverage clean

test: test-unit test-integration

test-unit:
	cargo test --lib

test-integration:
	docker-compose -f docker-compose.test.yml up -d activemq
	sleep 10
	cargo test integration_tests
	docker-compose -f docker-compose.test.yml down

test-e2e:
	docker-compose -f docker-compose.e2e.yml up --build --abort-on-container-exit
	docker-compose -f docker-compose.e2e.yml down

coverage:
	cargo tarpaulin --out html --output-dir coverage/

clean:
	cargo clean
	docker-compose -f docker-compose.test.yml down -v
	docker-compose -f docker-compose.e2e.yml down -v

bench:
	cargo bench

lint:
	cargo fmt --check
	cargo clippy -- -D warnings

ci: lint test coverage
```

## 🎯 Best Practices Summary

### DO ✅

- **Write fast unit tests** for business logic
- **Use mocks** to isolate components under test
- **Test error conditions** and edge cases
- **Use TestContainers** for integration tests
- **Test configuration loading** and validation
- **Measure performance** in tests
- **Use descriptive test names** that explain the scenario

### DON'T ❌

- **Don't test external dependencies** directly in unit tests
- **Don't make tests dependent** on external network conditions
- **Don't ignore flaky tests** - fix them or remove them
- **Don't test implementation details** - test behavior
- **Don't forget to test error paths**
- **Don't skip performance regression tests**

---

← **Previous**: [Multi-Broker Support](Multi-Broker-Support.md) | **Next**: [Troubleshooting](Troubleshooting.md) →