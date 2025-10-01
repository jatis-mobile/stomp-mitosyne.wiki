# STOMP Auto-Scaling Service Wiki

Welcome to the **STOMP Auto-Scaling Service** documentation! This service is a production-ready STOMP messaging service implemented in Rust with intelligent auto-scaling capabilities, comprehensive error handling, and automatic reconnection features.

## 🚀 What is STOMP Auto-Scaling Service?

A powerful Rust-based messaging service that supports both **ActiveMQ** and **Apache Artemis** brokers with intelligent auto-scaling capabilities.

## ✨ Key Features

### 🎯 Auto-Scaling Engine
- **Dynamic Worker Management**: Automatically scale consumer workers based on real-time queue metrics
- **Multi-Broker Support**: Works with both ActiveMQ and Apache Artemis
- **Real-time Monitoring**: Monitors via broker's Jolokia REST API
- **Smart Scaling Logic**: Configurable thresholds with cooldown periods to prevent flapping
- **Flexible Configuration**: Set min/max worker limits per queue with fallback to static mode

### 🔄 Reliability & Resilience
- **Auto-Reconnection**: Exponential backoff strategy with configurable retry limits
- **Connection Recovery**: Seamless subscription restoration after network failures
- **Graceful Shutdown**: Clean shutdown handling with proper connection cleanup
- **Error Handling**: Comprehensive error management with structured logging

### 🏗️ Architecture
- **Multi-Subscriber Support**: Load distribution for queues, broadcasting for topics
- **Modular Design**: Clean separation of concerns with async/await patterns
- **YAML Configuration**: Flexible configuration with environment variable overrides
- **Production Ready**: Heartbeat management, timeout handling, and monitoring

### How Auto-Scaling Works

1. **Monitor**: Query broker every 5 seconds (configurable) for queue metrics
2. **Decide**: Compare queue depth with current worker count
3. **Scale**: Dynamically spawn/stop workers while maintaining connections
4. **Cool Down**: 30-second cooldown prevents rapid scaling changes

## 📚 Documentation Structure

| Page | Description |
|------|-------------|
| **[Installation](Installation.md)** | Setup, prerequisites, and quick start guide |
| **[Configuration](Configuration.md)** | Complete configuration reference and examples |
| **[Multi Broker Support](Multi-Broker-Support.md)** | ActiveMQ and Apache Artemis configuration |
| **[API Reference](API-Reference.md)** | Complete API usage guide and examples |
| **[Testing](Testing.md)** | Unit tests, integration tests, and manual testing |
| **[Deployment](Deployment.md)** | Production deployment guides for Docker, K8s, etc. |
| **[Monitoring](Monitoring.md)** | Health checks, metrics, and troubleshooting |
| **[Dependencies](Dependencies.md)** | Complete dependency list and versions |
| **[Contributing](Contributing.md)** | How to contribute to the project |
| **[FAQ](FAQ.md)** | Frequently asked questions |
| **[Troubleshooting](Troubleshooting.md)** | Common issues and solutions |

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/rajebdev/stomp-activemq-autoscale.git
   cd stomp-activemq-autoscale
   ```

2. **Configure the service** - See [Configuration](Configuration.md)

3. **Build and run**
   ```bash
   cargo build --release
   cargo run
   ```

## 🤝 Need Help?

- Check the [FAQ](FAQ.md) for common questions
- See [Troubleshooting](Troubleshooting.md) for problem solving
- Read [API Reference](API-Reference.md) for usage examples

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.

## 🏷️ Version

- **v0.1.0** - Development version with multi-broker support and auto-scaling
- See [Releases](https://github.com/rajebdev/stomp-activemq-autoscale/releases) for changelog
