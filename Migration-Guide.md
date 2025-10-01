# Migration Guide

Guide for migrating from other logging libraries to Telelog.

## From Python `logging`

### Basic Migration

**Before (Python logging):**
```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.info("Application started")
logger.error("An error occurred")
```

**After (Telelog):**
```python
import telelog as tl

logger = tl.Logger(__name__)

logger.info("Application started")
logger.error("An error occurred")
```

### Configuration Migration

**Before:**
```python
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    filename='app.log'
)
```

**After:**
```python
config = (tl.Config()
    .with_min_level(tl.LogLevel.DEBUG)
    .with_file_output('app.log')
    .with_json_format(False))

logger = tl.Logger.with_config(__name__, config)
```

### Structured Logging Migration

**Before:**
```python
logger.info("User %s logged in from %s", user_id, ip_address)
```

**After:**
```python
logger.info("User logged in", {
    "user_id": user_id,
    "ip_address": ip_address
})
```

### Adapter Pattern for Gradual Migration

```python
import telelog as tl
import logging

class TelelogHandler(logging.Handler):
    def __init__(self):
        super().__init__()
        self.telelog_logger = tl.Logger("app")
    
    def emit(self, record):
        level_map = {
            logging.DEBUG: self.telelog_logger.debug,
            logging.INFO: self.telelog_logger.info,
            logging.WARNING: self.telelog_logger.warning,
            logging.ERROR: self.telelog_logger.error,
            logging.CRITICAL: self.telelog_logger.critical,
        }
        
        log_func = level_map.get(record.levelno, self.telelog_logger.info)
        log_func(record.getMessage())

# Use both simultaneously during migration
logging.root.addHandler(TelelogHandler())
```

## From `slog` (Rust)

### Basic Migration

**Before (slog):**
```rust
use slog::{Logger, Drain, o};

let decorator = slog_term::TermDecorator::new().build();
let drain = slog_term::FullFormat::new(decorator).build().fuse();
let drain = slog_async::Async::new(drain).build().fuse();
let logger = Logger::root(drain, o!("version" => "1.0"));

slog::info!(logger, "Application started");
```

**After (Telelog):**
```rust
use telelog::Logger;

let logger = Logger::new("app");
logger.add_context("version", "1.0");

logger.info("Application started");
```

### Structured Logging Migration

**Before:**
```rust
slog::info!(logger, "User action"; 
    "user_id" => user_id,
    "action" => "login"
);
```

**After:**
```rust
logger.info_with("User action", &[
    ("user_id", user_id),
    ("action", "login"),
]);
```

## From `tracing` (Rust)

### Basic Migration

**Before (tracing):**
```rust
use tracing::{info, span, Level};

let span = span!(Level::INFO, "my_span");
let _enter = span.enter();

info!("Application started");
```

**After (Telelog):**
```rust
use telelog::Logger;

let logger = Logger::new("app");

{
    let _component = logger.track_component("my_span");
    logger.info("Application started");
}
```

### Instrumentation Migration

**Before:**
```rust
#[tracing::instrument]
async fn fetch_data(id: u32) -> Result<Data, Error> {
    // function body
}
```

**After:**
```rust
async fn fetch_data(logger: &Logger, id: u32) -> Result<Data, Error> {
    let _timer = logger.profile("fetch_data");
    logger.add_context("id", &id.to_string());
    
    // function body
    
    logger.remove_context("id");
}
```

## From `log4rs` (Rust)

### Configuration Migration

**Before (log4rs.yaml):**
```yaml
appenders:
  stdout:
    kind: console
  file:
    kind: file
    path: "log/app.log"
    
root:
  level: info
  appenders:
    - stdout
    - file
```

**After (Telelog):**
```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_min_level(LogLevel::Info)
    .with_console_output(true)
    .with_file_output("log/app.log");

let logger = Logger::with_config("app", config);
```

## From `winston` (Node.js) to Telelog Python

### Basic Migration

**Before (winston):**
```javascript
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'app.log' })
  ]
});

logger.info('Application started');
```

**After (Telelog Python):**
```python
import telelog as tl

config = (tl.Config()
    .with_min_level(tl.LogLevel.INFO)
    .with_file_output('app.log')
    .with_json_format(True))

logger = tl.Logger.with_config('app', config)
logger.info('Application started')
```

## Feature Comparison

### Performance Profiling

**Python logging (manual):**
```python
import time
start = time.time()
expensive_operation()
duration = time.time() - start
logger.info(f"Operation took {duration}s")
```

**Telelog (automatic):**
```python
with logger.profile("expensive_operation"):
    expensive_operation()
# Automatically logs duration
```

### Component Tracking

**tracing (Rust):**
```rust
let span = span!(Level::INFO, "component");
let _enter = span.enter();
// work
```

**Telelog:**
```rust
{
    let _component = logger.track_component("component");
    // work
} // Automatically completes
```

## Migration Checklist

### Python Migration

- [ ] Replace `import logging` with `import telelog as tl`
- [ ] Replace `logging.getLogger()` with `tl.Logger()`
- [ ] Update configuration from `basicConfig()` to `Config()`
- [ ] Convert format strings to structured logging
- [ ] Replace custom handlers with custom output destinations
- [ ] Add profiling with `with logger.profile()`
- [ ] Add component tracking for architecture visualization

### Rust Migration

- [ ] Replace logging dependency in `Cargo.toml`
- [ ] Update imports from old library to `telelog`
- [ ] Convert macros to method calls
- [ ] Update structured logging syntax
- [ ] Replace manual timing with `ProfileGuard`
- [ ] Add component tracking with `ComponentGuard`
- [ ] Update configuration from files to `Config` builder

## Common Migration Patterns

### Pattern 1: Request Logging

**Before (various libraries):**
```python
logger.info(f"Request: {method} {path} - Status: {status}")
```

**After:**
```python
logger.add_context("method", method)
logger.add_context("path", path)
logger.add_context("status", str(status))
logger.info("Request completed")
logger.clear_context()
```

### Pattern 2: Error Handling

**Before:**
```rust
if let Err(e) = operation() {
    error!("Operation failed: {}", e);
}
```

**After:**
```rust
if let Err(e) = operation() {
    logger.error_with("Operation failed", &[
        ("error", &e.to_string()),
        ("error_type", &format!("{:?}", e)),
    ]);
}
```

### Pattern 3: Performance Measurement

**Before:**
```rust
let start = Instant::now();
operation();
let duration = start.elapsed();
info!("Operation took {:?}", duration);
```

**After:**
```rust
{
    let _timer = logger.profile("operation");
    operation();
} // Automatically logs duration
```

## Gradual Migration Strategy

### Phase 1: Parallel Running

Run both logging systems simultaneously:

```python
# Python
import logging
import telelog as tl

# Keep old logger
old_logger = logging.getLogger(__name__)

# Add new logger
new_logger = tl.Logger(__name__)

# Log to both during migration
old_logger.info("Message")
new_logger.info("Message")
```

### Phase 2: Component-by-Component

Migrate one component at a time:

```rust
// Old components still use old logger
mod legacy {
    use log::info;
    
    pub fn old_function() {
        info!("Using old logger");
    }
}

// New components use Telelog
mod new {
    use telelog::Logger;
    
    pub fn new_function(logger: &Logger) {
        logger.info("Using Telelog");
    }
}
```

### Phase 3: Complete Migration

Remove old logging library entirely:

```toml
# Cargo.toml - Remove old dependency
[dependencies]
# log = "0.4"  # Remove
telelog = "0.1.0"
```

## Troubleshooting Migration

### Issue: Different Log Levels

Some libraries have different level names.

**Solution:**
```python
# Map old levels to Telelog levels
level_map = {
    'NOTSET': tl.LogLevel.DEBUG,
    'DEBUG': tl.LogLevel.DEBUG,
    'INFO': tl.LogLevel.INFO,
    'WARNING': tl.LogLevel.WARNING,
    'ERROR': tl.LogLevel.ERROR,
    'CRITICAL': tl.LogLevel.CRITICAL,
}
```

### Issue: Custom Formatters

Old custom formatters need conversion.

**Solution:**
Create custom output destination (see [Custom Output Destinations](Custom-Output-Destinations))

### Issue: Performance Regression

**Solution:**
Enable async logging and buffering:

```rust
let config = Config::new()
    .with_async(true)
    .with_buffering(true)
    .with_buffer_size(2048);
```

## Next Steps

- [Configuration Guide](Configuration-Guide) - Configure Telelog
- [Custom Output Destinations](Custom-Output-Destinations) - Custom handlers
- [Cookbook and Recipes](Cookbook-and-Recipes) - Best practices
