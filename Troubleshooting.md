# Troubleshooting

Common issues and solutions when working with the STOMP ActiveMQ Autoscale library. This guide covers connection problems, configuration issues, and debugging techniques.

## 🔍 Quick Diagnosis

### Health Check Checklist

Run through this checklist to quickly identify common issues:

```bash
# 1. Check if broker is running
curl -I http://localhost:8161/admin/
# Expected: HTTP 200 OK

# 2. Test STOMP port connectivity
telnet localhost 61613
# Expected: Connection successful

# 3. Verify configuration file exists
ls -la config.yaml
# Expected: File exists and readable

# 4. Check Rust toolchain
rustc --version
# Expected: 1.70.0 or later

# 5. Validate dependencies
cargo check
# Expected: No compilation errors
```

## 🔌 Connection Issues

### Issue: "Connection Refused"

**Symptoms:**
```
Error: Connection refused (os error 111)
Error: Failed to connect to localhost:61613
```

**Causes & Solutions:**

1. **Broker Not Running**
   ```bash
   # Check if ActiveMQ is running
   docker ps | grep activemq
   
   # Start ActiveMQ if not running
   docker run -d --name activemq -p 61613:61613 -p 8161:8161 apache/activemq-classic:latest
   ```

2. **Wrong Port Configuration**
   ```yaml
   # Fix: Check config.yaml
   broker:
     host: "localhost"
     stomp_port: 61613  # Ensure this matches your broker
     web_port: 8161
   ```

3. **Firewall Blocking Connections**
   ```bash
   # Check if port is open
   nc -zv localhost 61613
   
   # On Linux, check firewall
   sudo ufw status
   sudo ufw allow 61613
   ```

### Issue: "Authentication Failed"

**Symptoms:**
```
Error: Authentication failed
Error: Access denied for user 'admin'
```

**Solutions:**

1. **Verify Credentials**
   ```yaml
   # config.yaml
   broker:
     username: "admin"      # Default ActiveMQ username
     password: "admin"      # Default ActiveMQ password
   ```

2. **Check Broker Configuration**
   ```xml
   <!-- ActiveMQ: conf/activemq.xml -->
   <simpleAuthenticationPlugin>
     <users>
       <authenticationUser username="admin" password="admin" groups="users,admins"/>
     </users>
   </simpleAuthenticationPlugin>
   ```

3. **Use Environment Variables**
   ```bash
   export STOMP_USERNAME="your_username"
   export STOMP_PASSWORD="your_password"
   ```

### Issue: "Connection Timeout"

**Symptoms:**
```
Error: Operation timed out
Error: Connection timeout after 30 seconds
```

**Solutions:**

1. **Check Network Latency**
   ```bash
   ping broker.example.com
   traceroute broker.example.com
   ```

2. **Increase Timeout Values**
   ```yaml
   # config.yaml
   broker:
     heartbeat_secs: 60    # Increase heartbeat interval
   
   retry:
     max_delay_ms: 60000   # Increase max retry delay
   ```

3. **Network Configuration**
   ```bash
   # Check if broker is accessible
   telnet broker.example.com 61613
   
   # Test with curl
   curl -m 10 http://broker.example.com:8161/admin/
   ```

## ⚙️ Configuration Issues

### Issue: "Invalid Configuration"

**Symptoms:**
```
Error: Failed to parse config file: config.yaml
Error: missing field `service`
```

**Solutions:**

1. **Validate YAML Syntax**
   ```bash
   # Check YAML syntax
   python -c "import yaml; yaml.safe_load(open('config.yaml'))"
   
   # Or use online YAML validator
   # yamllint.com
   ```

2. **Use Complete Configuration Template**
   ```yaml
   service:
     name: "my-service"
     version: "1.0.0"
     description: "Service description"
   
   broker:
     type: "activemq"
     host: "localhost"
     username: "admin"
     password: "admin"
     stomp_port: 61613
     web_port: 8161
     heartbeat_secs: 30
   
   destinations:
     queues: {}
     topics: {}
   
   scaling:
     enabled: false
     interval_secs: 5
     workers: {}
   ```

3. **Check File Permissions**
   ```bash
   # Ensure config file is readable
   chmod 644 config.yaml
   ls -la config.yaml
   ```

### Issue: "Queue/Topic Not Found"

**Symptoms:**
```
Error: Destination '/queue/orders' not found
Error: Failed to subscribe to queue
```

**Solutions:**

1. **Check Destination Configuration**
   ```yaml
   # config.yaml
   destinations:
     queues:
       orders: "/queue/orders"     # Must match exactly
     topics:
       events: "/topic/events"
   ```

2. **Verify Broker Queue Creation**
   ```bash
   # Check ActiveMQ web console
   curl -u admin:admin http://localhost:8161/admin/queues.jsp
   
   # Or via management API
   curl -u admin:admin \
     "http://localhost:8161/api/jolokia/read/org.apache.activemq:brokerName=localhost,type=Broker/Queues"
   ```

3. **Auto-Create Queues**
   ```xml
   <!-- ActiveMQ: conf/activemq.xml -->
   <destinationPolicy>
     <policyMap>
       <policyEntries>
         <policyEntry queue=">" producerFlowControl="false"/>
       </policyEntries>
     </policyMap>
   </destinationPolicy>
   ```

## 📨 Message Issues

### Issue: "Messages Not Being Received"

**Symptoms:**
```
Producer sends messages successfully
Consumer handler never called
No error messages
```

**Solutions:**

1. **Check Consumer Startup Order**
   ```rust
   // Ensure consumer starts before producer
   let listener = StompListener::new(config)
       .add_queue("orders", handle_order);
   
   let handle = listener.run_background();
   
   // Wait for consumer to be ready
   tokio::time::sleep(Duration::from_secs(2)).await;
   
   // Now send messages
   let mut producer = StompProducer::new(config).await?;
   producer.send_queue("orders", "test message").await?;
   ```

2. **Verify Queue Names Match**
   ```rust
   // Producer and consumer must use same queue name
   producer.send_queue("orders", "message").await?;  // ✅
   
   // Consumer
   .add_queue("orders", handle_message)              // ✅ Same name
   ```

3. **Check Message Acknowledgment**
   ```yaml
   # config.yaml
   consumers:
     ack_mode: "client_individual"  # Ensure proper ACK mode
   ```

4. **Enable Debug Logging**
   ```rust
   // Add to main()
   tracing_subscriber::fmt()
       .with_env_filter("stomp_activemq_autoscale=debug")
       .init();
   ```

### Issue: "Message Handler Errors"

**Symptoms:**
```
Error: Message processing failed
Error: Handler returned error: ...
Messages being redelivered repeatedly
```

**Solutions:**

1. **Implement Proper Error Handling**
   ```rust
   async fn handle_order(message: String) -> Result<()> {
       match process_order(&message).await {
           Ok(()) => {
               info!("✅ Order processed successfully");
               Ok(())  // ACK the message
           }
           Err(e) if is_retriable_error(&e) => {
               warn!("⚠️ Temporary error, will retry: {}", e);
               Err(e)  // NACK - message will be redelivered
           }
           Err(e) => {
               error!("❌ Permanent error, sending to DLQ: {}", e);
               send_to_dlq(&message, &e).await?;
               Ok(())  // ACK to prevent redelivery
           }
       }
   }
   ```

2. **Add Timeout to Handlers**
   ```rust
   async fn handle_with_timeout(message: String) -> Result<()> {
       tokio::time::timeout(
           Duration::from_secs(30),
           process_message(message)
       ).await
       .map_err(|_| anyhow::anyhow!("Handler timeout"))?
   }
   ```

3. **Use Dead Letter Queue**
   ```yaml
   # config.yaml
   destinations:
     queues:
       orders: "/queue/orders"
       dlq: "/queue/DLQ"
   ```

## 🔄 Auto-Scaling Issues

### Issue: "Auto-Scaling Not Working"

**Symptoms:**
```
Workers not scaling up despite queue depth
Always running minimum workers
No scaling log messages
```

**Solutions:**

1. **Verify Scaling Configuration**
   ```yaml
   # config.yaml
   scaling:
     enabled: true              # Must be true
     interval_secs: 5          # Check frequently enough
     workers:
       orders: "1-4"            # Range format for auto-scaling
   ```

2. **Check Broker API Access**
   ```bash
   # Test broker management API
   curl -u admin:admin \
     "http://localhost:8161/api/jolokia/read/org.apache.activemq:brokerName=localhost,type=Broker,destinationType=Queue,destinationName=orders/QueueSize"
   ```

3. **Enable Scaling Debug Logs**
   ```rust
   tracing_subscriber::fmt()
       .with_env_filter("stomp_activemq_autoscale::scaling=debug")
       .init();
   ```

4. **Check Queue Name Mapping**
   ```rust
   // Ensure queue config key matches scaling config
   let config = Config::load("config.yaml")?;
   
   // This should match
   assert_eq!(
       config.get_queue_config("orders"),           // Queue config
       Some(&"/queue/orders".to_string())
   );
   
   // This should exist
   assert!(config.get_queue_worker_range("orders").is_some());  // Scaling config
   ```

## 🐛 Debugging Techniques

### Enable Comprehensive Logging

```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

fn init_logging() {
    tracing_subscriber::registry()
        .with(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| {
                    "stomp_activemq_autoscale=debug,info".into()
                })
        )
        .with(tracing_subscriber::fmt::layer())
        .init();
}

#[tokio::main]
async fn main() -> Result<()> {
    init_logging();
    
    // Your application code
    Ok(())
}
```

### Environment Variables for Debugging

```bash
# Enable debug logging
export RUST_LOG="stomp_activemq_autoscale=debug"

# Enable trace logging (very verbose)
export RUST_LOG="stomp_activemq_autoscale=trace"

# Debug specific modules
export RUST_LOG="stomp_activemq_autoscale::client=debug,stomp_activemq_autoscale::scaling=debug"
```

### Network Debugging

```bash
# Monitor network traffic
tcpdump -i lo port 61613

# Check established connections
netstat -an | grep 61613

# Monitor with Wireshark (GUI)
# Filter: tcp.port == 61613
```

### STOMP Protocol Debugging

Enable STOMP frame logging:

```rust
// Custom STOMP client with frame logging
use tracing::debug;

async fn log_stomp_frame(frame: &str) {
    debug!("STOMP Frame: {}", frame);
}
```

## 🔧 Performance Issues

### Issue: "Low Message Throughput"

**Solutions:**

1. **Optimize Connection Settings**
   ```yaml
   broker:
     heartbeat_secs: 60    # Reduce heartbeat frequency
   
   consumers:
     ack_mode: "client"    # Batch acknowledgments
   ```

2. **Increase Worker Count**
   ```yaml
   scaling:
     workers:
       high_volume: "10-20"  # More workers for high load
   ```

3. **Batch Processing**
   ```rust
   async fn process_batch(messages: Vec<String>) -> Result<()> {
       // Process multiple messages at once
       for chunk in messages.chunks(10) {
           process_chunk(chunk).await?;
       }
       Ok(())
   }
   ```

### Issue: "High Memory Usage"

**Solutions:**

1. **Limit Message Prefetch**
   ```yaml
   # Broker-specific configuration
   consumers:
     prefetch_size: 10     # Limit prefetched messages
   ```

2. **Process Messages Immediately**
   ```rust
   async fn handle_message(message: String) -> Result<()> {
       // Process immediately, don't accumulate
       let result = process_immediately(&message).await?;
       
       // Don't hold onto message data
       drop(message);
       
       Ok(())
   }
   ```

## 🚨 Emergency Procedures

### Service Recovery

```bash
#!/bin/bash
# emergency_restart.sh

echo "🚨 Emergency service recovery procedure"

# 1. Stop application gracefully
pkill -TERM my-stomp-service
sleep 10

# 2. Force kill if still running
pkill -KILL my-stomp-service

# 3. Check broker status
curl -f http://localhost:8161/admin/ || {
    echo "❌ Broker not responding, restarting..."
    docker restart activemq
    sleep 30
}

# 4. Clear any stuck queues (if safe to do)
# curl -X DELETE -u admin:admin \
#   "http://localhost:8161/admin/deleteQueue.action?JMSDestination=/queue/stuck_queue"

# 5. Restart service
nohup ./my-stomp-service > service.log 2>&1 &

echo "✅ Recovery procedure completed"
```

### Queue Purging

```bash
# Purge specific queue
curl -X POST -u admin:admin \
  "http://localhost:8161/admin/purgeQueue.action?JMSDestination=/queue/orders"

# Check queue depth after purge
curl -u admin:admin \
  "http://localhost:8161/api/jolokia/read/org.apache.activemq:brokerName=localhost,type=Broker,destinationType=Queue,destinationName=orders/QueueSize"
```

## 📋 Support Information

### Gather Diagnostic Information

```bash
#!/bin/bash
# collect_diagnostics.sh

echo "🔍 Collecting diagnostic information..."

# System information
echo "=== System Info ===" > diagnostics.txt
uname -a >> diagnostics.txt
date >> diagnostics.txt

# Rust toolchain
echo "=== Rust Info ===" >> diagnostics.txt
rustc --version >> diagnostics.txt
cargo --version >> diagnostics.txt

# Network connectivity
echo "=== Network Info ===" >> diagnostics.txt
nc -zv localhost 61613 >> diagnostics.txt 2>&1
curl -I http://localhost:8161/admin/ >> diagnostics.txt 2>&1

# Application logs
echo "=== Recent Logs ===" >> diagnostics.txt
tail -100 application.log >> diagnostics.txt

# Configuration (sanitized)
echo "=== Configuration ===" >> diagnostics.txt
sed 's/password: .*/password: [REDACTED]/' config.yaml >> diagnostics.txt

# Process information
echo "=== Processes ===" >> diagnostics.txt
ps aux | grep -E "(activemq|stomp)" >> diagnostics.txt

echo "✅ Diagnostics saved to diagnostics.txt"
```

### Common Error Patterns

| Error Pattern | Likely Cause | Quick Fix |
|---------------|--------------|-----------|
| `Connection refused` | Broker not running | Start broker |
| `Authentication failed` | Wrong credentials | Check config |
| `Destination not found` | Queue misconfiguration | Verify queue names |
| `Handler timeout` | Slow message processing | Add timeouts |
| `Memory allocation error` | Resource exhaustion | Restart service |
| `SSL/TLS handshake failed` | Certificate issues | Check TLS config |

### Getting Help

1. **Check the logs** with debug level enabled
2. **Verify configuration** against working examples
3. **Test with minimal setup** to isolate issues
4. **Search existing issues** on GitHub
5. **Provide diagnostic information** when reporting issues

Include this information when reporting bugs:
- Library version
- Rust version
- Broker type and version
- Operating system
- Configuration (sanitized)
- Error messages and logs
- Steps to reproduce

---

← **Previous**: [Testing Guide](Testing-Guide.md) | **Next**: [Contributing Guide](Contributing-Guide.md) →