# Output Destinations

Telelog supports multiple output destinations with flexible configuration. You can write logs to the console, files, or create custom output handlers.

## Console Output

### Basic Console

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_console_output(true)
    .with_colored_output(true);

let logger = Logger::with_config("my_app", config);
logger.info("Hello, console!");
```

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_console_output(True)
    .with_colored_output(True))

logger = tl.Logger.with_config("my_app", config)
logger.info("Hello, console!")
```

### Colored vs. Plain Output

```rust
// Colored output (default)
let config = Config::new().with_colored_output(true);

// Plain output (no colors)
let config = Config::new().with_colored_output(false);
```

## File Output

### Basic File Output

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_file_output("application.log")
    .with_json_format(false);  // Plain text format

let logger = Logger::with_config("my_app", config);
logger.info("Writing to file");
```

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_file_output("application.log")
    .with_json_format(False))

logger = tl.Logger.with_config("my_app", config)
logger.info("Writing to file")
```

### JSON File Output

#### Rust

```rust
let config = Config::new()
    .with_file_output("app.log")
    .with_json_format(true);

let logger = Logger::with_config("my_app", config);
logger.info_with("Event occurred", &[("event_type", "user_action")]);
```

Output in `app.log`:
```json
{"timestamp":"2025-10-01T10:30:00.123Z","level":"INFO","logger":"my_app","message":"Event occurred","event_type":"user_action"}
```

## Rotating File Output

Automatically rotate log files when they reach a specified size.

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_file_output("app.log")
    .with_file_rotation(
        10 * 1024 * 1024,  // 10 MB max file size
        5                   // Keep 5 rotated files
    );

let logger = Logger::with_config("my_app", config);
```

This creates files:
- `app.log` - Current log file
- `app.1.log` - Previous rotation
- `app.2.log` - Older rotation
- ... up to `app.5.log`

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_file_output("app.log")
    .with_file_rotation(
        10 * 1024 * 1024,  # 10 MB
        5                   # Keep 5 files
    ))

logger = tl.Logger.with_config("my_app", config)
```

## Multiple Outputs

Log to both console and file simultaneously:

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_console_output(true)
    .with_colored_output(true)
    .with_file_output("app.log")
    .with_json_format(true);

let logger = Logger::with_config("my_app", config);
logger.info("Goes to both console and file");
```

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_console_output(True)
    .with_colored_output(True)
    .with_file_output("app.log")
    .with_json_format(True))

logger = tl.Logger.with_config("my_app", config)
logger.info("Goes to both console and file")
```

## Buffered Output

Enable buffering for high-throughput scenarios:

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_file_output("app.log")
    .with_buffering(true)
    .with_buffer_size(1024);  // Buffer up to 1024 messages

let logger = Logger::with_config("my_app", config);

for i in 0..10000 {
    logger.info(&format!("Message {}", i));
}
// Buffer automatically flushed when full or on logger drop
```

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_file_output("app.log")
    .with_buffering(True)
    .with_buffer_size(1024))

logger = tl.Logger.with_config("my_app", config)

for i in range(10000):
    logger.info(f"Message {i}")
```

## Async Output

Enable async logging for non-blocking I/O (requires `async` feature):

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_file_output("app.log")
    .with_async(true);

let logger = Logger::with_config("my_app", config);
logger.info("Non-blocking log write");
```

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_file_output("app.log")
    .with_async(True))

logger = tl.Logger.with_config("my_app", config)
logger.info("Non-blocking log write")
```

## Output Configuration Patterns

### Development Setup

```rust
let config = Config::new()
    .with_console_output(true)
    .with_colored_output(true)
    .with_min_level(LogLevel::Debug);

let logger = Logger::with_config("my_app", config);
```

### Production Setup

```rust
let config = Config::new()
    .with_console_output(false)
    .with_file_output("/var/log/myapp/app.log")
    .with_json_format(true)
    .with_file_rotation(50 * 1024 * 1024, 10)
    .with_min_level(LogLevel::Info);

let logger = Logger::with_config("my_app", config);
```

### High-Performance Setup

```rust
let config = Config::new()
    .with_file_output("app.log")
    .with_async(true)
    .with_buffering(true)
    .with_buffer_size(2048)
    .with_json_format(true);

let logger = Logger::with_config("my_app", config);
```

## Custom Output Destinations

You can create custom output destinations by implementing the `OutputDestination` trait (Rust only).

See [Custom Output Destinations](Custom-Output-Destinations) for detailed information.

## Output Formats

### Plain Text Format

```
2025-10-01T10:30:00Z [INFO] my_app: Application started
2025-10-01T10:30:01Z [ERROR] my_app: Connection failed
```

### JSON Format

```json
{"timestamp":"2025-10-01T10:30:00Z","level":"INFO","logger":"my_app","message":"Application started"}
{"timestamp":"2025-10-01T10:30:01Z","level":"ERROR","logger":"my_app","message":"Connection failed"}
```

### Colored Console (ANSI)

```
[32m2025-10-01T10:30:00Z [INFO] my_app: Application started[0m
[31m2025-10-01T10:30:01Z [ERROR] my_app: Connection failed[0m
```

## File Permissions

Ensure your application has write permissions to the log directory:

```rust
// Create parent directories if needed
let config = Config::new()
    .with_file_output("/var/log/myapp/app.log");

// Telelog automatically creates parent directories
let logger = Logger::with_config("my_app", config);
```

## Performance Considerations

### 1. Use Async for High Throughput

```rust
// Non-blocking writes
let config = Config::new()
    .with_file_output("app.log")
    .with_async(true);
```

### 2. Enable Buffering

```rust
// Batch writes for better performance
let config = Config::new()
    .with_buffering(true)
    .with_buffer_size(1024);
```

### 3. Disable Console in Production

```rust
// Avoid console overhead in production
let config = Config::new()
    .with_console_output(false)
    .with_file_output("app.log");
```

### 4. Use JSON for Machine Processing

```rust
// Easier to parse and query
let config = Config::new()
    .with_json_format(true);
```

## Next Steps

- [Configuration Guide](Configuration-Guide) - Complete configuration reference
- [Custom Output Destinations](Custom-Output-Destinations) - Build custom outputs
- [Performance Profiling](Performance-Profiling) - Add timing to logs
