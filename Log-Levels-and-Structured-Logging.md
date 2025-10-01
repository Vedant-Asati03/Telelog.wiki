# Log Levels and Structured Logging

Telelog provides five standard log levels and powerful structured logging capabilities.

## Log Levels

### Level Hierarchy

```rust
LogLevel::Debug     // 0 - Detailed debugging information
LogLevel::Info      // 1 - General informational messages
LogLevel::Warning   // 2 - Warning messages
LogLevel::Error     // 3 - Error conditions
LogLevel::Critical  // 4 - Critical errors
```

Levels are ordered by severity. Setting a minimum level filters out lower-priority messages.

### Using Log Levels

#### Rust

```rust
use telelog::{Logger, LogLevel};

let logger = Logger::new("my_app");

logger.debug("Detailed debug info");
logger.info("General information");
logger.warning("Something unexpected");
logger.error("Error occurred");
logger.critical("Critical failure");
```

#### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

logger.debug("Detailed debug info")
logger.info("General information")
logger.warning("Something unexpected")
logger.error("Error occurred")
logger.critical("Critical failure")
```

### Setting Minimum Level

#### Rust

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new().with_min_level(LogLevel::Warning);
let logger = Logger::with_config("my_app", config);

logger.debug("Not logged");  // Below minimum level
logger.info("Not logged");   // Below minimum level
logger.warning("Logged");    // At or above minimum level
```

#### Python

```python
import telelog as tl

config = tl.Config().with_min_level(tl.LogLevel.WARNING)
logger = tl.Logger.with_config("my_app", config)

logger.debug("Not logged")
logger.info("Not logged")
logger.warning("Logged")
```

## Structured Logging

Add key-value data to your log messages for rich, queryable logs.

### Basic Structured Data

#### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

logger.info_with("User action", &[
    ("user_id", "12345"),
    ("action", "login"),
    ("timestamp", "2025-10-01T10:30:00Z"),
]);

logger.error_with("Database error", &[
    ("error_code", "E1001"),
    ("table", "users"),
    ("query", "SELECT * FROM users"),
]);
```

#### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

logger.info("User action", {
    "user_id": "12345",
    "action": "login",
    "timestamp": "2025-10-01T10:30:00Z"
})

logger.error("Database error", {
    "error_code": "E1001",
    "table": "users",
    "query": "SELECT * FROM users"
})
```

### JSON Output

Enable JSON format for machine-readable logs:

#### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_file_output("app.log")
    .with_json_format(true);

let logger = Logger::with_config("my_app", config);
logger.info_with("Event occurred", &[("event_type", "user_signup")]);
```

Output:
```json
{
  "timestamp": "2025-10-01T10:30:00.123Z",
  "level": "INFO",
  "logger": "my_app",
  "message": "Event occurred",
  "event_type": "user_signup"
}
```

#### Python

```python
import telelog as tl

config = (tl.Config()
    .with_file_output("app.log")
    .with_json_format(True))

logger = tl.Logger.with_config("my_app", config)
logger.info("Event occurred", {"event_type": "user_signup"})
```

## Best Practices

### 1. Use Appropriate Levels

```rust
// Debug - Detailed information for debugging
logger.debug("Cache hit for key: user_12345");

// Info - General application flow
logger.info("Server started on port 8080");

// Warning - Unexpected but handled situations
logger.warning("API rate limit approaching: 95%");

// Error - Errors that need attention
logger.error("Failed to connect to database");

// Critical - Severe errors requiring immediate action
logger.critical("Out of memory - shutting down");
```

### 2. Add Context to Errors

```rust
logger.error_with("Payment processing failed", &[
    ("user_id", "12345"),
    ("amount", "99.99"),
    ("currency", "USD"),
    ("error", "Gateway timeout"),
]);
```

### 3. Use Structured Data for Metrics

```rust
logger.info_with("Request completed", &[
    ("method", "GET"),
    ("path", "/api/users"),
    ("status", "200"),
    ("duration_ms", "45"),
]);
```

### 4. Consistent Field Names

```rust
// Good - consistent naming
logger.info_with("Event A", &[("user_id", "123")]);
logger.info_with("Event B", &[("user_id", "456")]);

// Avoid - inconsistent naming
logger.info_with("Event A", &[("user_id", "123")]);
logger.info_with("Event B", &[("userId", "456")]);  // Different format
```

## Log Level Colors

When using console output with colors enabled:

- **Debug** - Cyan
- **Info** - Green
- **Warning** - Yellow
- **Error** - Red
- **Critical** - Bright Red

```rust
let config = Config::new().with_colored_output(true);
let logger = Logger::with_config("my_app", config);
```

## Next Steps

- [Context Management](Context-Management) - Add persistent metadata
- [Output Destinations](Output-Destinations) - Configure where logs go
- [Configuration Guide](Configuration-Guide) - All configuration options
