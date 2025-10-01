# Installation Guide

This guide covers setting up the STOMP ActiveMQ Autoscale library, including Rust toolchain requirements, message broker configuration, and dependency management.

## 📋 Prerequisites

### Rust Toolchain

- **Rust 1.70.0 or later** (2023 edition features required)
- **Cargo** (bundled with Rust)

#### Install Rust

```bash
# Install Rust via rustup (recommended)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Verify installation
rustc --version
cargo --version
```

#### Update Rust (if already installed)

```bash
rustup update stable
```

### System Dependencies

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install build-essential pkg-config libssl-dev
```

#### Linux (CentOS/RHEL/Fedora)
```bash
# CentOS/RHEL
sudo yum groupinstall "Development Tools"
sudo yum install openssl-devel

# Fedora
sudo dnf groupinstall "Development Tools"  
sudo dnf install openssl-devel
```

#### macOS
```bash
# Install Xcode command line tools
xcode-select --install

# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install OpenSSL
brew install openssl
```

#### Windows
- Install [Visual Studio 2019 or later](https://visualstudio.microsoft.com/downloads/) with C++ build tools
- Or install [Build Tools for Visual Studio 2019](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019)

## 🔧 Library Installation

### Add to Existing Project

```bash
cargo add stomp-activemq-autoscale
```

Or add manually to your `Cargo.toml`:

```toml
[dependencies]
stomp-activemq-autoscale = "0.1.0"
tokio = { version = "1.32", features = ["full", "signal"] }
anyhow = "1.0"
serde = { version = "1.0", features = ["derive"] }
serde_yaml = "0.9"
```

### Create New Project

```bash
cargo new my-stomp-service
cd my-stomp-service

# Add dependencies
cargo add stomp-activemq-autoscale
cargo add tokio --features full,signal
cargo add anyhow
cargo add serde --features derive  
cargo add serde_yaml
```

### Development Dependencies (Optional)

For testing and development:

```toml
[dev-dependencies]
tempfile = "3.0"
tracing-test = "0.2"
```

## 🗄️ Message Broker Setup

### Apache ActiveMQ Classic

#### Quick Setup with Docker

```bash
# Run ActiveMQ with default configuration
docker run -d \
  --name activemq \
  -p 61616:61616 \
  -p 61613:61613 \
  -p 8161:8161 \
  apache/activemq-classic:latest

# Verify it's running
curl http://localhost:8161/admin/
# Default credentials: admin/admin
```

#### Docker Compose Setup

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  activemq:
    image: apache/activemq-classic:latest
    container_name: activemq
    ports:
      - "61616:61616"  # OpenWire
      - "61613:61613"  # STOMP  
      - "8161:8161"    # Web Console
    environment:
      ACTIVEMQ_CONFIG_NAME: amq-broker
      ACTIVEMQ_CONFIG_DEFAULTACCOUNT: false
    volumes:
      - activemq_data:/opt/apache-activemq/data
    restart: unless-stopped

volumes:
  activemq_data:
```

Start with:
```bash
docker-compose up -d
```

#### Manual Installation

1. **Download ActiveMQ** from [Apache ActiveMQ Downloads](http://activemq.apache.org/downloads.html)

2. **Extract and Start**:
   ```bash
   tar -xzf apache-activemq-*.tar.gz
   cd apache-activemq-*
   bin/activemq start
   ```

3. **Verify Installation**:
   - Web Console: http://localhost:8161/admin
   - STOMP Port: 61613
   - Default credentials: `admin/admin`

### Apache Artemis

#### Quick Setup with Docker

```bash
# Run Artemis with default configuration
docker run -d \
  --name artemis \
  -p 61616:61616 \
  -p 61613:61613 \
  -p 8161:8161 \
  apache/activemq-artemis:latest
```

#### Docker Compose Setup

```yaml
version: '3.8'
services:
  artemis:
    image: apache/activemq-artemis:latest
    container_name: artemis
    ports:
      - "61616:61616"  # AMQP
      - "61613:61613"  # STOMP
      - "8161:8161"    # Web Console
    environment:
      ARTEMIS_USERNAME: admin
      ARTEMIS_PASSWORD: admin
    volumes:
      - artemis_data:/var/lib/artemis-instance
    restart: unless-stopped

volumes:
  artemis_data:
```

#### Manual Installation

1. **Download Artemis** from [Apache Artemis Downloads](https://activemq.apache.org/components/artemis/download/)

2. **Create Broker Instance**:
   ```bash
   tar -xzf apache-artemis-*.tar.gz
   cd apache-artemis-*
   bin/artemis create mybroker
   cd mybroker
   bin/artemis run
   ```

## ⚙️ Basic Configuration

Create a `config.yaml` file:

```yaml
service:
  name: "my-stomp-service"
  version: "1.0.0"
  description: "My STOMP messaging service"

broker:
  type: "activemq"        # or "artemis"
  host: "localhost"
  username: "admin"
  password: "admin"
  stomp_port: 61613
  web_port: 8161
  heartbeat_secs: 30
  broker_name: "localhost"

destinations:
  queues:
    orders: "/queue/orders"
    notifications: "/queue/notifications"
    errors: "/queue/errors"
  topics:
    events: "/topic/events"
    alerts: "/topic/alerts"

scaling:
  enabled: true
  interval_secs: 5
  workers:
    orders: "1-4"         # Auto-scale between 1-4 workers
    notifications: "2"    # Fixed 2 workers

consumers:
  ack_mode: "client_individual"

logging:
  level: "info"
  output: "stdout"

shutdown:
  timeout_secs: 30
  grace_period_secs: 5

retry:
  max_attempts: -1        # Infinite retries
  initial_delay_ms: 1000
  max_delay_ms: 30000
  backoff_multiplier: 2.0
```

## 🧪 Verify Installation

### Test Connection

Create `test_connection.rs`:

```rust
use stomp_activemq_autoscale::config::Config;
use stomp_activemq_autoscale::stomp_producer::StompProducer;
use anyhow::Result;

#[tokio::main]
async fn main() -> Result<()> {
    println!("🔍 Testing STOMP connection...");
    
    let config = Config::load("config.yaml")?;
    println!("✅ Configuration loaded");
    
    let mut producer = StompProducer::new(config).await?;
    println!("✅ Connected to broker");
    
    producer.send_queue("test", "Hello STOMP!").await?;
    println!("✅ Message sent successfully");
    
    producer.disconnect().await?;
    println!("✅ Disconnected cleanly");
    
    println!("🎉 All tests passed!");
    Ok(())
}
```

Run the test:
```bash
cargo run --bin test_connection
```

### Health Check Script

```bash
#!/bin/bash
# health_check.sh

echo "🏥 STOMP Health Check"

# Check if ActiveMQ is responding
if curl -s http://localhost:8161/admin/ > /dev/null; then
    echo "✅ ActiveMQ Web Console accessible"
else
    echo "❌ ActiveMQ Web Console not accessible"
    exit 1
fi

# Check if STOMP port is open
if nc -z localhost 61613; then
    echo "✅ STOMP port 61613 is open"
else
    echo "❌ STOMP port 61613 is not accessible"
    exit 1
fi

echo "🎉 All health checks passed!"
```

## 🐳 Docker Development Environment

### Complete Stack

Create `docker-compose.dev.yml`:

```yaml
version: '3.8'

services:
  # ActiveMQ Message Broker
  activemq:
    image: apache/activemq-classic:latest
    container_name: dev-activemq
    ports:
      - "61613:61613"    # STOMP
      - "8161:8161"      # Web Console
    environment:
      ACTIVEMQ_CONFIG_DEFAULTACCOUNT: false
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8161/admin/ || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Your Rust Application (example)
  app:
    build: .
    depends_on:
      activemq:
        condition: service_healthy
    environment:
      - RUST_LOG=info
    volumes:
      - ./config.docker.yaml:/app/config.yaml
    restart: unless-stopped

networks:
  default:
    name: stomp-network
```

### Development Dockerfile

```dockerfile
# Dockerfile.dev
FROM rust:1.75-slim

WORKDIR /app

# Install dependencies
RUN apt-get update && apt-get install -y \
    pkg-config \
    libssl-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy source
COPY . .

# Build application
RUN cargo build --release

# Run application
CMD ["cargo", "run", "--release"]
```

## 🔧 IDE Setup

### VS Code Extensions

```json
{
  "recommendations": [
    "rust-lang.rust-analyzer",
    "serayuzgur.crates",
    "vadimcn.vscode-lldb",
    "tamasfe.even-better-toml",
    "redhat.vscode-yaml"
  ]
}
```

### IntelliJ IDEA / CLion

Install the [Rust Plugin](https://www.jetbrains.com/rust/) for full Rust support.

## 🔒 Security Considerations

### Production Configuration

For production deployments:

1. **Change default credentials**:
   ```yaml
   broker:
     username: "${STOMP_USERNAME}"
     password: "${STOMP_PASSWORD}"
   ```

2. **Enable TLS** (if supported by broker)
3. **Use environment variables** for sensitive data
4. **Configure firewall** to restrict broker access
5. **Enable authentication** and authorization on the broker

### Environment Variables

```bash
# .env
STOMP_USERNAME=production_user
STOMP_PASSWORD=secure_password_here
BROKER_HOST=broker.production.com
```

## 🏁 Next Steps

1. **[Configure your service](Configuration-Reference.md)** - Detailed configuration options
2. **[Explore the API](API-Documentation.md)** - Learn about available methods
3. **[Run examples](Examples-and-Usage.md)** - Try comprehensive examples
4. **[Learn best practices](Best-Practices.md)** - Optimal usage patterns

---

← **Previous**: [Home](Home.md) | **Next**: [Configuration Reference](Configuration-Reference.md) →