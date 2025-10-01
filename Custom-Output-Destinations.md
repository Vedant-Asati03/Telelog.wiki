# Custom Output Destinations

Create custom output destinations by implementing the `OutputDestination` trait in Rust. This allows you to send logs to custom targets like databases, message queues, external services, or custom formats.

## OutputDestination Trait

```rust
pub trait OutputDestination: Send + Sync {
    fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()>;
    fn flush(&self) -> io::Result<()>;
}
```

## Basic Custom Output

### Example: Custom File Format

```rust
use telelog::{OutputDestination, LogLevel};
use serde_json::Value;
use std::collections::HashMap;
use std::fs::{File, OpenOptions};
use std::io::{self, Write};
use std::sync::Mutex;

pub struct CustomFileOutput {
    file: Mutex<File>,
}

impl CustomFileOutput {
    pub fn new(path: &str) -> io::Result<Self> {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(path)?;
        
        Ok(Self {
            file: Mutex::new(file),
        })
    }
}

impl OutputDestination for CustomFileOutput {
    fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        let mut file = self.file.lock().unwrap();
        
        // Custom format: LEVEL|timestamp|message
        let level_str = level.to_string();
        let timestamp = data.get("timestamp")
            .and_then(|v| v.as_str())
            .unwrap_or("unknown");
        let message = data.get("message")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        
        writeln!(file, "{}|{}|{}", level_str, timestamp, message)?;
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        self.file.lock().unwrap().flush()
    }
}

// Usage
use telelog::Logger;

let custom_output = Box::new(CustomFileOutput::new("custom.log").unwrap());
// Note: Need to integrate with MultiOutput or custom builder
```

## Database Output

### Example: SQLite Logger

```rust
use telelog::{OutputDestination, LogLevel};
use serde_json::Value;
use std::collections::HashMap;
use std::io;
use rusqlite::{Connection, params};
use std::sync::Mutex;

pub struct DatabaseOutput {
    conn: Mutex<Connection>,
}

impl DatabaseOutput {
    pub fn new(db_path: &str) -> io::Result<Self> {
        let conn = Connection::open(db_path)
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        // Create table
        conn.execute(
            "CREATE TABLE IF NOT EXISTS logs (
                id INTEGER PRIMARY KEY,
                timestamp TEXT NOT NULL,
                level TEXT NOT NULL,
                logger TEXT NOT NULL,
                message TEXT NOT NULL,
                data TEXT
            )",
            [],
        ).map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        Ok(Self {
            conn: Mutex::new(conn),
        })
    }
}

impl OutputDestination for DatabaseOutput {
    fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        let conn = self.conn.lock().unwrap();
        
        let timestamp = data.get("timestamp")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        let logger = data.get("logger")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        let message = data.get("message")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        let json_data = serde_json::to_string(data)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
        
        conn.execute(
            "INSERT INTO logs (timestamp, level, logger, message, data) VALUES (?1, ?2, ?3, ?4, ?5)",
            params![timestamp, level.to_string(), logger, message, json_data],
        ).map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        // SQLite auto-commits, but you could force sync here
        Ok(())
    }
}
```

## HTTP/API Output

### Example: Send Logs to External Service

```rust
use telelog::{OutputDestination, LogLevel};
use serde_json::Value;
use std::collections::HashMap;
use std::io;
use reqwest::blocking::Client;

pub struct HttpOutput {
    client: Client,
    endpoint: String,
}

impl HttpOutput {
    pub fn new(endpoint: String) -> io::Result<Self> {
        Ok(Self {
            client: Client::new(),
            endpoint,
        })
    }
}

impl OutputDestination for HttpOutput {
    fn write(&self, _level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        let response = self.client
            .post(&self.endpoint)
            .json(data)
            .send()
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        if !response.status().is_success() {
            return Err(io::Error::new(
                io::ErrorKind::Other,
                format!("HTTP error: {}", response.status()),
            ));
        }
        
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        Ok(())
    }
}

// Usage
let http_output = Box::new(HttpOutput::new(
    "https://logs.example.com/api/logs".to_string()
).unwrap());
```

## Message Queue Output

### Example: Redis Pub/Sub

```rust
use telelog::{OutputDestination, LogLevel};
use serde_json::Value;
use std::collections::HashMap;
use std::io;
use redis::{Client, Commands};
use std::sync::Mutex;

pub struct RedisOutput {
    client: Client,
    channel: String,
}

impl RedisOutput {
    pub fn new(redis_url: &str, channel: String) -> io::Result<Self> {
        let client = Client::open(redis_url)
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        Ok(Self { client, channel })
    }
}

impl OutputDestination for RedisOutput {
    fn write(&self, _level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        let mut conn = self.client.get_connection()
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        let json = serde_json::to_string(data)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
        
        conn.publish::<_, _, ()>(&self.channel, json)
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        Ok(())
    }
}
```

## Filtered Output

### Example: Error-Only File

```rust
use telelog::{OutputDestination, LogLevel};
use serde_json::Value;
use std::collections::HashMap;
use std::io;

pub struct ErrorOnlyOutput {
    inner: Box<dyn OutputDestination>,
}

impl ErrorOnlyOutput {
    pub fn new(inner: Box<dyn OutputDestination>) -> Self {
        Self { inner }
    }
}

impl OutputDestination for ErrorOnlyOutput {
    fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        // Only write errors and critical
        if level >= LogLevel::Error {
            self.inner.write(level, data)?;
        }
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        self.inner.flush()
    }
}

// Usage
use telelog::FileOutput;

let file_output = Box::new(FileOutput::new("errors.log", true).unwrap());
let error_output = Box::new(ErrorOnlyOutput::new(file_output));
```

## Async Output Wrapper

### Example: Tokio Channel Output

```rust
use telelog::{OutputDestination, LogLevel};
use serde_json::Value;
use std::collections::HashMap;
use std::io;
use tokio::sync::mpsc;

pub struct AsyncChannelOutput {
    sender: mpsc::UnboundedSender<(LogLevel, HashMap<String, Value>)>,
}

impl AsyncChannelOutput {
    pub fn new() -> (Self, mpsc::UnboundedReceiver<(LogLevel, HashMap<String, Value>)>) {
        let (tx, rx) = mpsc::unbounded_channel();
        (Self { sender: tx }, rx)
    }
}

impl OutputDestination for AsyncChannelOutput {
    fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        self.sender.send((level, data.clone()))
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        Ok(())
    }
}

// Process logs asynchronously
async fn process_logs(mut rx: mpsc::UnboundedReceiver<(LogLevel, HashMap<String, Value>)>) {
    while let Some((level, data)) = rx.recv().await {
        // Process log asynchronously
        println!("[{}] {:?}", level, data);
    }
}
```

## Combining Multiple Custom Outputs

```rust
use telelog::MultiOutput;

let db_output = Box::new(DatabaseOutput::new("logs.db").unwrap());
let http_output = Box::new(HttpOutput::new(
    "https://logs.example.com/api/logs".to_string()
).unwrap());
let redis_output = Box::new(RedisOutput::new(
    "redis://127.0.0.1/",
    "logs".to_string()
).unwrap());

let multi_output = MultiOutput::new()
    .add_output(db_output)
    .add_output(http_output)
    .add_output(redis_output);

// All logs go to database, HTTP endpoint, and Redis
```

## Best Practices

### 1. Thread Safety

Always use `Mutex` or other sync primitives:

```rust
pub struct CustomOutput {
    state: Mutex<InternalState>,
}
```

### 2. Error Handling

Handle errors gracefully without panicking:

```rust
fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
    if let Err(e) = self.process(data) {
        eprintln!("Log write failed: {}", e);
        return Err(io::Error::new(io::ErrorKind::Other, e));
    }
    Ok(())
}
```

### 3. Buffering for Performance

Implement buffering for high-throughput scenarios:

```rust
pub struct BufferedCustomOutput {
    buffer: Mutex<Vec<LogEntry>>,
    buffer_size: usize,
}
```

### 4. Graceful Shutdown

Implement `Drop` to flush on shutdown:

```rust
impl Drop for CustomOutput {
    fn drop(&mut self) {
        let _ = self.flush();
    }
}
```

### 5. Format Flexibility

Support multiple output formats:

```rust
pub enum OutputFormat {
    Json,
    PlainText,
    Custom(Box<dyn Fn(&HashMap<String, Value>) -> String>),
}
```

## Integration Examples

### Syslog Output

```rust
use syslog::{Facility, Formatter3164};

pub struct SyslogOutput {
    logger: syslog::Logger<syslog::LoggerBackend, Formatter3164>,
}

impl OutputDestination for SyslogOutput {
    fn write(&self, level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        let message = data.get("message")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        
        match level {
            LogLevel::Debug => self.logger.debug(message),
            LogLevel::Info => self.logger.info(message),
            LogLevel::Warning => self.logger.warning(message),
            LogLevel::Error => self.logger.err(message),
            LogLevel::Critical => self.logger.crit(message),
        };
        
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        Ok(())
    }
}
```

### Cloud Logging (AWS CloudWatch)

```rust
use aws_sdk_cloudwatchlogs::{Client, types::InputLogEvent};

pub struct CloudWatchOutput {
    client: Client,
    log_group: String,
    log_stream: String,
}

impl OutputDestination for CloudWatchOutput {
    fn write(&self, _level: LogLevel, data: &HashMap<String, Value>) -> io::Result<()> {
        let message = serde_json::to_string(data)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
        
        let timestamp = chrono::Utc::now().timestamp_millis();
        
        let event = InputLogEvent::builder()
            .message(message)
            .timestamp(timestamp)
            .build();
        
        // Send to CloudWatch (async operation, simplified here)
        // In reality, you'd want to batch and send asynchronously
        
        Ok(())
    }
    
    fn flush(&self) -> io::Result<()> {
        Ok(())
    }
}
```

## Testing Custom Outputs

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_custom_output() {
        let output = CustomFileOutput::new("test.log").unwrap();
        
        let mut data = HashMap::new();
        data.insert("timestamp".to_string(), Value::String("2025-10-01".to_string()));
        data.insert("message".to_string(), Value::String("Test".to_string()));
        
        assert!(output.write(LogLevel::Info, &data).is_ok());
        assert!(output.flush().is_ok());
    }
}
```

## Next Steps

- [Output Destinations](Output-Destinations) - Learn about built-in outputs
- [Configuration Guide](Configuration-Guide) - Configure outputs
- [Cookbook and Recipes](Cookbook-and-Recipes) - More examples
