# Contributing Guide

Thank you for your interest in contributing to the STOMP ActiveMQ Autoscale library! This guide will help you get started with development and understand our contribution process.

## 📋 Table of Contents

- [Getting Started](#getting-started)
- [Development Environment](#development-environment)
- [Code Standards](#code-standards)
- [Contributing Process](#contributing-process)
- [Testing](#testing)
- [Documentation](#documentation)
- [Release Process](#release-process)
- [Community](#community)

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

```bash
# Rust toolchain (1.70.0 or later)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup update

# Git for version control
git --version

# Docker for testing with brokers
docker --version

# Additional development tools
cargo install cargo-watch cargo-audit cargo-tarpaulin
```

### Fork and Clone

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/stomp-activemq-autoscale.git
cd stomp-activemq-autoscale

# Add upstream remote
git remote add upstream https://github.com/ORIGINAL_OWNER/stomp-activemq-autoscale.git

# Verify remotes
git remote -v
```

### Initial Setup

```bash
# Install dependencies
cargo build

# Run tests to ensure everything works
cargo test

# Start development broker for testing
docker run -d --name activemq-dev \
  -p 61613:61613 -p 8161:8161 \
  apache/activemq-classic:latest
```

## 💻 Development Environment

### Recommended IDE Setup

**VS Code with Rust extensions:**

```json
// .vscode/extensions.json
{
  "recommendations": [
    "rust-lang.rust-analyzer",
    "tamasfe.even-better-toml",
    "serayuzgur.crates",
    "vadimcn.vscode-lldb"
  ]
}
```

**Settings for consistent formatting:**

```json
// .vscode/settings.json
{
  "rust-analyzer.cargo.features": ["all"],
  "rust-analyzer.checkOnSave.command": "clippy",
  "editor.formatOnSave": true,
  "[rust]": {
    "editor.defaultFormatter": "rust-lang.rust-analyzer"
  }
}
```

### Development Scripts

Create useful development scripts:

```bash
#!/bin/bash
# scripts/dev-setup.sh

echo "🔧 Setting up development environment..."

# Start development broker
docker run -d --name activemq-dev \
  -p 61613:61613 -p 8161:8161 \
  apache/activemq-classic:latest

# Wait for broker to start
echo "⏳ Waiting for broker to start..."
sleep 10

# Verify broker is running
curl -I http://localhost:8161/admin/

# Run initial tests
cargo test --all-features

echo "✅ Development environment ready!"
```

```bash
#!/bin/bash
# scripts/dev-clean.sh

echo "🧹 Cleaning development environment..."

# Stop and remove development broker
docker stop activemq-dev
docker rm activemq-dev

# Clean build artifacts
cargo clean

echo "✅ Environment cleaned!"
```

## 📏 Code Standards

### Rust Code Style

We follow standard Rust conventions with some project-specific guidelines:

#### Formatting and Linting

```bash
# Format code
cargo fmt

# Run clippy
cargo clippy --all-features -- -D warnings

# Check for security vulnerabilities
cargo audit
```

#### Code Organization

```rust
// File structure for new modules
pub mod new_module {
    //! Module documentation explaining purpose and usage
    
    use std::collections::HashMap;
    use anyhow::{Context, Result};
    use tracing::{debug, info, warn, error};
    
    // Re-exports at the top
    pub use self::submodule::PublicType;
    
    // Constants
    const DEFAULT_TIMEOUT: u64 = 30;
    
    // Types and structs
    #[derive(Debug, Clone)]
    pub struct NewStruct {
        // Public fields first
        pub id: String,
        // Private fields
        internal_state: HashMap<String, String>,
    }
    
    // Implementations
    impl NewStruct {
        // Constructor pattern
        pub fn new(id: String) -> Self {
            Self {
                id,
                internal_state: HashMap::new(),
            }
        }
        
        // Public methods
        pub async fn process(&mut self) -> Result<()> {
            // Implementation with proper error handling
            self.internal_process()
                .await
                .context("Failed to process")
        }
        
        // Private methods at the end
        async fn internal_process(&self) -> Result<()> {
            // Implementation
            Ok(())
        }
    }
}
```

#### Error Handling

Use `anyhow` for application errors and `thiserror` for library errors:

```rust
use anyhow::{Context, Result};
use thiserror::Error;

// For library errors, use thiserror
#[derive(Error, Debug)]
pub enum ConfigError {
    #[error("Missing required field: {field}")]
    MissingField { field: String },
    
    #[error("Invalid value for {field}: {value}")]
    InvalidValue { field: String, value: String },
    
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
}

// For application code, use anyhow
pub fn load_config(path: &str) -> Result<Config> {
    std::fs::read_to_string(path)
        .with_context(|| format!("Failed to read config file: {}", path))?
        .parse()
        .context("Failed to parse configuration")
}
```

#### Logging

Use structured logging with `tracing`:

```rust
use tracing::{debug, info, warn, error, instrument, Span};

#[instrument(skip(self), fields(id = %self.id))]
pub async fn process_message(&self, message: String) -> Result<()> {
    info!("Processing message");
    
    match self.validate_message(&message) {
        Ok(()) => {
            debug!(message_len = message.len(), "Message validated");
            self.handle_message(message).await
        }
        Err(e) => {
            warn!(error = %e, "Message validation failed");
            Err(e)
        }
    }
}
```

#### Documentation

All public APIs must have documentation:

```rust
/// Represents a connection to a STOMP broker.
///
/// This struct manages the lifecycle of a STOMP connection, including
/// connection establishment, heartbeat management, and graceful shutdown.
///
/// # Examples
///
/// ```rust
/// use stomp_activemq_autoscale::producer::StompProducer;
///
/// # tokio::runtime::Runtime::new().unwrap().block_on(async {
/// let producer = StompProducer::new(config).await?;
/// producer.send_queue("orders", "Hello, World!").await?;
/// # Ok::<(), Box<dyn std::error::Error>>(())
/// # }).unwrap();
/// ```
///
/// # Configuration
///
/// The connection requires a valid [`Config`] with broker details:
///
/// ```yaml
/// broker:
///   host: "localhost"
///   stomp_port: 61613
///   username: "admin"
///   password: "admin"
/// ```
pub struct StompProducer {
    // Fields...
}
```

### Testing Standards

#### Unit Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tokio::test;
    
    #[test]
    fn test_config_parsing() {
        let yaml = r#"
            service:
              name: "test-service"
            broker:
              host: "localhost"
        "#;
        
        let config: Config = serde_yaml::from_str(yaml)
            .expect("Should parse valid config");
        
        assert_eq!(config.service.name, "test-service");
        assert_eq!(config.broker.host, "localhost");
    }
    
    #[tokio::test]
    async fn test_producer_send() -> Result<()> {
        let config = test_config();
        let mut producer = StompProducer::new(config).await?;
        
        producer.send_queue("test", "message").await?;
        
        // Verify message was sent
        Ok(())
    }
    
    // Test helper functions
    fn test_config() -> Config {
        Config {
            service: ServiceConfig {
                name: "test".to_string(),
                version: "1.0.0".to_string(),
                description: Some("Test service".to_string()),
            },
            broker: BrokerConfig {
                host: "localhost".to_string(),
                stomp_port: 61613,
                username: "admin".to_string(),
                password: "admin".to_string(),
                ..Default::default()
            },
            ..Default::default()
        }
    }
}
```

#### Integration Tests

```rust
// tests/integration_tests.rs
use stomp_activemq_autoscale::{config::Config, producer::StompProducer, listener::StompListener};
use testcontainers::*;

#[tokio::test]
async fn test_end_to_end_messaging() -> Result<()> {
    // Start test broker
    let docker = clients::Cli::default();
    let activemq = docker.run(images::generic::GenericImage::new("apache/activemq-classic", "latest")
        .with_exposed_port(61613)
        .with_exposed_port(8161));
    
    let port = activemq.get_host_port_ipv4(61613);
    
    // Test configuration
    let config = Config {
        broker: BrokerConfig {
            host: "localhost".to_string(),
            stomp_port: port,
            ..test_broker_config()
        },
        ..test_config()
    };
    
    // Test messaging flow
    let mut producer = StompProducer::new(&config).await?;
    
    let received_messages = Arc::new(Mutex::new(Vec::new()));
    let messages_clone = received_messages.clone();
    
    let listener = StompListener::new(&config)
        .add_queue("test", move |msg| {
            let messages = messages_clone.clone();
            async move {
                messages.lock().await.push(msg);
                Ok(())
            }
        });
    
    let _handle = listener.run_background();
    
    // Allow time for consumer to connect
    tokio::time::sleep(Duration::from_millis(500)).await;
    
    // Send test message
    producer.send_queue("test", "Hello, Integration Test!").await?;
    
    // Wait for message processing
    tokio::time::sleep(Duration::from_millis(1000)).await;
    
    // Verify message was received
    let messages = received_messages.lock().await;
    assert_eq!(messages.len(), 1);
    assert_eq!(messages[0], "Hello, Integration Test!");
    
    Ok(())
}
```

## 🔄 Contributing Process

### Branch Naming

Use descriptive branch names:

- `feature/add-ssl-support` - New features
- `fix/connection-timeout-issue` - Bug fixes  
- `docs/update-api-examples` - Documentation updates
- `refactor/improve-error-handling` - Code refactoring
- `test/add-scaling-tests` - Test improvements

### Commit Messages

Follow conventional commit format:

```
type(scope): description

[optional body]

[optional footer]
```

Examples:
```
feat(producer): add SSL/TLS connection support

Add SSL configuration options to BrokerConfig and implement
TLS handshake in connection establishment.

Fixes #123
```

```
fix(consumer): handle connection drops gracefully

Previously, connection drops would cause the consumer to panic.
Now implements exponential backoff retry logic.

Closes #456
```

### Pull Request Process

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write code following the style guide
   - Add tests for new functionality
   - Update documentation as needed
   - Run local validation

3. **Local Validation**
   ```bash
   # Format and lint
   cargo fmt
   cargo clippy --all-features -- -D warnings
   
   # Run tests
   cargo test --all-features
   
   # Check documentation
   cargo doc --no-deps --open
   
   # Security audit
   cargo audit
   ```

4. **Commit and Push**
   ```bash
   git add .
   git commit -m "feat: your descriptive message"
   git push origin feature/your-feature-name
   ```

5. **Create Pull Request**
   - Use the PR template
   - Link relevant issues
   - Add clear description of changes
   - Request review from maintainers

### PR Template

```markdown
## Summary
Brief description of the changes made.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring

## Testing
- [ ] Unit tests pass locally
- [ ] Integration tests pass locally
- [ ] Added tests for new functionality
- [ ] Manual testing completed

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new compiler warnings
- [ ] Security considerations addressed

## Related Issues
Fixes #(issue number)

## Additional Context
Any additional information or context about the changes.
```

## 🧪 Testing

### Running Tests

```bash
# Run all tests
cargo test --all-features

# Run specific test suite
cargo test unit_tests
cargo test integration_tests

# Run with output
cargo test -- --nocapture

# Run tests with coverage
cargo tarpaulin --all-features --out html
```

### Test Categories

1. **Unit Tests** - Test individual functions and modules
2. **Integration Tests** - Test component interactions
3. **End-to-End Tests** - Test complete workflows
4. **Performance Tests** - Benchmark critical paths

### Adding New Tests

When adding functionality:

1. Write unit tests for core logic
2. Add integration tests for new APIs
3. Update existing tests if behavior changes
4. Consider edge cases and error conditions

## 📚 Documentation

### Code Documentation

- Document all public APIs
- Include usage examples
- Explain complex algorithms
- Document error conditions

### Wiki Updates

When making significant changes:

1. Update relevant wiki pages
2. Add new pages for new features
3. Update examples and configuration references
4. Keep troubleshooting guide current

### README Updates

Keep the main README.md current with:
- New features
- Configuration changes
- Installation updates
- Usage examples

## 🚀 Release Process

### Versioning

We use Semantic Versioning (SemVer):
- `MAJOR.MINOR.PATCH` (e.g., 1.2.3)
- Breaking changes increment MAJOR
- New features increment MINOR
- Bug fixes increment PATCH

### Release Checklist

For maintainers preparing releases:

1. **Pre-Release Testing**
   ```bash
   # Full test suite
   cargo test --all-features
   
   # Integration tests with different brokers
   ./scripts/test-all-brokers.sh
   
   # Security audit
   cargo audit
   
   # Documentation build
   cargo doc --all-features
   ```

2. **Version Update**
   ```bash
   # Update version in Cargo.toml
   # Update CHANGELOG.md
   # Tag the release
   git tag -a v1.2.3 -m "Release v1.2.3"
   git push origin v1.2.3
   ```

3. **Publish**
   ```bash
   # Publish to crates.io
   cargo publish
   
   # Create GitHub release
   gh release create v1.2.3 --generate-notes
   ```

## 🌟 Community

### Communication Channels

- **GitHub Issues** - Bug reports, feature requests
- **GitHub Discussions** - Questions, ideas, showcase
- **Pull Request Reviews** - Code feedback and discussion

### Code of Conduct

We follow the Rust Code of Conduct:
- Be respectful and inclusive
- Focus on constructive feedback
- Help newcomers learn and contribute
- Maintain professional communication

### Recognition

Contributors are recognized through:
- Contributor mentions in releases
- GitHub contribution graphs
- Community showcase
- Maintainer recognition program

## 💡 Getting Help

### Development Questions

- Check existing issues and discussions
- Read the documentation thoroughly
- Ask specific questions with context
- Provide minimal reproducible examples

### Finding Issues to Work On

Look for issues labeled:
- `good first issue` - Beginner-friendly
- `help wanted` - Needs contributors
- `documentation` - Docs improvements
- `bug` - Bug fixes needed

### Mentorship

New contributors can:
- Ask questions in pull request discussions
- Request code review feedback
- Join pair programming sessions
- Attend community office hours

---

Thank you for contributing to the STOMP ActiveMQ Autoscale library! Your contributions help make messaging in Rust more accessible and reliable for everyone.

← **Previous**: [Troubleshooting](Troubleshooting) | **Home**: [Wiki Home](Home)
