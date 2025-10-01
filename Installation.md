# Installation Guide

## 📋 Prerequisites

- **Rust 1.70.0 or later**
- **ActiveMQ or Apache Artemis STOMP broker**
- **Broker management console** (for auto-scaling functionality)

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/rajebdev/stomp-activemq-autoscale.git
cd stomp-activemq-autoscale
```

### 2. Verify Rust Installation

```bash
rustc --version
cargo --version
```

If Rust is not installed, visit [rustup.rs](https://rustup.rs/) for installation instructions.

### 3. Build the Project

```bash
# Development build
cargo build

# Production build (optimized)
cargo build --release
```

### 4. Configure the Service

Create or update `config.yaml` with your broker settings:

```yaml
# Service metadata
service:
  name: "stomp-service"
  version: "1.0.0"
  description: "Production STOMP messaging service"

# Broker configuration (supports ActiveMQ and Artemis)
broker:
  type: "activemq"             # Broker type: "activemq" or "artemis"
  host: "localhost"            # Broker server host
  username: "admin"            # STOMP credentials
  password: "admin"
  stomp_port: 61613           # STOMP messaging port
  web_port: 8161             # Web console port (for monitoring)
  heartbeat_secs: 30         # Connection heartbeat
  broker_name: "localhost"   # Broker name (ActiveMQ: "localhost", Artemis: "broker")

# Message destinations
destinations:
  queues:
    default: "/queue/demo"
    api_requests: "/queue/api.requests"
    errors: "/queue/errors"
  topics:
    notifications: "/topic/notifications"
    events: "/topic/events"

# Auto-scaling configuration
scaling:
  enabled: true                 # Enable auto-scaling
  interval_secs: 5             # Monitor every 5 seconds
  workers:
    default: "1-4"             # Auto-scale: 1-4 workers
    api_requests: "2-6"        # Auto-scale: 2-6 workers
    errors: "2"                # Fixed: exactly 2 workers
```

### 5. Run the Service

```bash
# Run with default configuration
cargo run

# Run with custom config file
cargo run -- --config custom_config.yaml

# Run with logging
RUST_LOG=info cargo run
```

## ✅ Verify Installation

### Expected Output

```
🚀 Starting STOMP Auto-Scaling Service
📋 Service: stomp-service v1.0.0
🔗 ActiveMQ: localhost:61613 (Web: 8161)
🎯 Auto-scaling: ENABLED
📊 Queue 'default' workers: 1-4 (auto-scaling)
📊 Queue 'api_requests' workers: 2-6 (auto-scaling)
📊 Queue 'errors' workers: 2 (fixed)
📈 Scaling monitor started (interval: 5s)
✅ All services initialized successfully
```

### Health Check

The service should connect to your broker and display connection status. If you see connection errors, verify:

1. **Broker is running** and accessible
2. **Credentials are correct** in config.yaml
3. **Ports are open** (STOMP and web console ports)
4. **Network connectivity** between service and broker

## 🔧 Development Setup

### Running Tests

```bash
# Run all tests
cargo test

# Run with output
cargo test -- --nocapture

# Run specific test module
cargo test config
```

### Code Formatting

```bash
# Format code
cargo fmt

# Check formatting
cargo fmt -- --check
```

### Linting

```bash
# Run clippy
cargo clippy

# Fix warnings automatically
cargo clippy --fix
```

## 🐳 Docker Setup

### Using Docker

```bash
# Build Docker image
docker build -t stomp-autoscaler .

# Run with Docker
docker run -v $(pwd)/config.yaml:/app/config.yaml stomp-autoscaler
```

### Docker Compose

```yaml
version: '3.8'
services:
  stomp-autoscaler:
    build: .
    volumes:
      - ./config.yaml:/app/config.yaml
    environment:
      - RUST_LOG=info
    depends_on:
      - activemq

  activemq:
    image: apache/activemq-artemis
    ports:
      - "61613:61613"
      - "8161:8161"
```

## 🚨 Troubleshooting Installation

### Common Issues

| Issue | Solution |
|-------|----------|
| **Rust not found** | Install Rust from [rustup.rs](https://rustup.rs/) |
| **Build fails** | Update Rust: `rustup update` |
| **Permission denied** | Check file permissions and ownership |
| **Network errors** | Verify broker connectivity and ports |

### Getting Help

- Check [Troubleshooting](Troubleshooting.md) for detailed solutions
- Review [Configuration](Configuration.md) for setup guidance
- See [FAQ](FAQ.md) for common questions

## ⏭️ Next Steps

After successful installation:

1. **Read [Configuration](Configuration.md)** - Learn about detailed configuration options
2. **Check [Multi-Broker Support](Multi-Broker-Support.md)** - Configure for your specific broker
3. **Explore [API Reference](API-Reference.md)** - Start integrating the service
4. **Review [Deployment](Deployment.md)** - Prepare for production deployment