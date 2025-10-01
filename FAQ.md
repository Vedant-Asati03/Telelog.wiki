# FAQ

Frequently asked questions about Telelog.

## General Questions

### What is Telelog?

Telelog is a high-performance structured logging library built in Rust with Python bindings. It provides automatic performance profiling, component tracking, system monitoring, and visualization capabilities.

### Why choose Telelog over other logging libraries?

Telelog offers unique features:
- **Automatic performance profiling** with RAII guards/context managers
- **Component tracking** with parent-child relationships
- **Mermaid diagram generation** for architecture visualization
- **Built-in system monitoring** (CPU/memory tracking)
- **Unified API** across Rust and Python
- **High performance** thanks to Rust implementation

### Is Telelog production-ready?

Telelog v0.1.0 is stable for production use. It's battle-tested in web applications, data pipelines, and microservices. However, the API may evolve before v1.0.0.

### What are the performance characteristics?

- **Throughput**: ~2.5M messages/sec (async mode)
- **Latency**: ~0.4 µs per log message
- **Memory**: ~2 MB base + 0.5 MB per 10k messages
- **Profiling overhead**: ~1.0 µs per profiled operation

See [Feature Matrix](Feature-Matrix) for detailed benchmarks.

## Installation & Setup

### How do I install Telelog?

**Python:**
```bash
pip install telelog
```

**Rust:**
```toml
[dependencies]
telelog = "0.1.0"
```

### Do I need Rust installed to use Python bindings?

No, pre-built wheels are available for common platforms. Rust is only needed if building from source.

### What Python versions are supported?

Python 3.8+ is supported on:
- Linux (x86_64, aarch64)
- macOS (x86_64, Apple Silicon)
- Windows (x86_64)

### What Rust versions are supported?

Rust 1.70+ is required. Latest stable is recommended.

### How do I enable optional features?

**Rust:**
```toml
[dependencies]
telelog = { version = "0.1.0", features = ["async", "console", "system-monitor"] }
```

**Python:**
All features are included in the Python package.

## Configuration

### How do I configure multiple outputs?

```python
import telelog as tl

config = (tl.Config()
    .with_console_output(True)
    .with_file_output("app.log")
    .with_rotating_file_output("debug.log", 10_000_000))

logger = tl.Logger.with_config("app", config)
```

### Can I change configuration at runtime?

No, configuration is immutable after logger creation. Create a new logger with different config if needed.

### How do I set different log levels per output?

Currently, all outputs use the same minimum level. Use custom output destinations for per-output filtering:

```python
class FilteredOutput:
    def __init__(self, min_level):
        self.min_level = min_level
    
    def write(self, message):
        # Parse message level and filter
        pass
```

### What's the default configuration?

```python
Config()
    .with_console_output(True)
    .with_min_level(LogLevel.INFO)
    .with_timestamps(True)
    .with_json_format(False)
    .with_colors(True)
```

## Usage

### How do I log structured data?

**Python:**
```python
logger.info("User login", {
    "user_id": "12345",
    "ip": "192.168.1.1",
    "timestamp": "2025-10-01T10:00:00Z"
})
```

**Rust:**
```rust
logger.info_with("User login", &[
    ("user_id", "12345"),
    ("ip", "192.168.1.1"),
    ("timestamp", "2025-10-01T10:00:00Z"),
]);
```

### How does automatic profiling work?

Profiling uses RAII (Rust) or context managers (Python) to automatically measure duration:

```python
with logger.profile("operation"):
    expensive_operation()
# Logs: "operation completed in 1.234s [INFO]"
```

The log level depends on duration:
- < 100ms → DEBUG
- 100-1000ms → INFO  
- 1000-5000ms → WARNING
- > 5000ms → ERROR

### How do I track nested components?

Use parent-child relationships:

```python
with logger.track_component("request"):
    with logger.track_component_with_parent("auth", "request"):
        authenticate()
    with logger.track_component_with_parent("process", "request"):
        process_data()
```

### Can I use Telelog with async code?

Yes, enable async mode:

**Python:**
```python
import asyncio
import telelog as tl

async def main():
    config = tl.Config().with_async(True)
    logger = tl.Logger.with_config("app", config)
    
    with logger.profile("async_op"):
        await async_operation()

asyncio.run(main())
```

**Rust:**
```rust
#[tokio::main]
async fn main() {
    let config = Config::new().with_async(true);
    let logger = Logger::with_config("app", config);
    
    let _timer = logger.profile("async_op");
    async_operation().await;
}
```

### How do I add persistent context?

```python
logger.add_context("request_id", "abc123")
logger.add_context("user_id", "user_456")

logger.info("Processing")  # Includes both context values

logger.remove_context("request_id")
logger.clear_context()  # Remove all
```

## Visualization

### How do I generate Mermaid diagrams?

```python
# Track components
with logger.track_component("main"):
    with logger.track_component_with_parent("sub", "main"):
        work()

# Generate diagram
flowchart = logger.generate_mermaid("flowchart")
print(flowchart)

# Save to file
with open("diagram.mmd", "w") as f:
    f.write(flowchart)
```

### What diagram types are supported?

- **Flowchart**: Component relationships and flow
- **Timeline**: Temporal sequence of components
- **Gantt**: Component duration and scheduling

```python
flowchart = logger.generate_mermaid("flowchart")
timeline = logger.generate_mermaid("timeline")
gantt = logger.generate_mermaid("gantt")
```

### How do I view Mermaid diagrams?

1. **Online**: Copy to [mermaid.live](https://mermaid.live)
2. **VS Code**: Install Mermaid extension
3. **GitHub**: Paste in markdown files
4. **Documentation**: Include in docs (Sphinx, MkDocs support Mermaid)

### Can I customize diagram appearance?

```python
config = (tl.ChartConfig()
    .with_chart_type("flowchart")
    .with_title("My Architecture")
    .with_orientation("LR"))  # Left to right

diagram = logger.generate_mermaid_with_config(config)
```

## System Monitoring

### How do I enable system monitoring?

```python
config = (tl.Config()
    .with_system_monitor(True)
    .with_memory_tracking(True))

logger = tl.Logger.with_config("app", config)
```

### What metrics are tracked?

- **CPU usage**: Process CPU percentage
- **Memory usage**: Process memory in bytes
- **Memory delta**: Change in memory usage
- **Component metrics**: Per-component resource usage

### How accurate is the monitoring?

Monitoring uses platform-specific APIs:
- **Linux**: `/proc` filesystem
- **macOS**: `sysctl` and `task_info`
- **Windows**: Windows API

Accuracy: ~1% for CPU, exact for memory.

### Does monitoring impact performance?

Minimal impact:
- CPU: ~50 µs per reading
- Memory: ~10 µs per reading
- Updates only on component boundaries

## Performance

### How fast is Telelog?

See benchmarks in [Feature Matrix](Feature-Matrix):
- 2-5x faster than Python logging libraries
- Comparable to `log` crate in Rust
- Async mode provides 3x throughput increase

### How do I optimize performance?

1. **Enable async logging:**
```python
config = Config().with_async(True)
```

2. **Increase buffer size:**
```python
config = Config().with_buffer_size(4096)
```

3. **Reduce log level in production:**
```python
config = Config().with_min_level(LogLevel.WARNING)
```

4. **Profile selectively:**
```python
# Profile only critical paths
with logger.profile("critical_operation"):
    important_work()
```

### Does JSON formatting impact performance?

Yes, JSON adds ~0.2 µs per message. Use text format in performance-critical paths:

```python
config = Config().with_json_format(False)  # Faster
```

### How does buffering work?

Buffering batches log messages before writing:

```python
config = Config()
    .with_buffering(True)
    .with_buffer_size(2048)  # Bytes
```

Flush behavior:
- Automatic: Buffer full or periodic (1 sec)
- Manual: Call flush on custom output
- On exit: Automatic flush

## Integration

### How do I integrate with Flask?

```python
from flask import Flask, request
import telelog as tl

app = Flask(__name__)
logger = tl.Logger("web")

@app.before_request
def before():
    logger.add_context("request_id", request.headers.get("X-Request-ID"))
    logger.add_context("path", request.path)

@app.after_request
def after(response):
    logger.info("Request", {"status": response.status_code})
    logger.clear_context()
    return response
```

See [Framework Integration](Framework-Integration) for more examples.

### How do I integrate with FastAPI?

```python
from fastapi import FastAPI, Depends
import telelog as tl

app = FastAPI()
logger = tl.Logger("api")

def get_logger():
    return logger

@app.get("/")
async def root(logger: tl.Logger = Depends(get_logger)):
    logger.info("Endpoint called")
    return {"status": "ok"}
```

### Can I use Telelog with Django?

Yes, configure in `settings.py`:

```python
import telelog as tl

TELELOG_CONFIG = tl.Config().with_file_output("django.log")
TELELOG_LOGGER = tl.Logger.with_config("django", TELELOG_CONFIG)
```

Then import in views:

```python
from django.conf import settings

logger = settings.TELELOG_LOGGER
```

### How do I integrate with existing logging?

Use adapter pattern during migration:

```python
import logging
import telelog as tl

class TelelogHandler(logging.Handler):
    def __init__(self):
        super().__init__()
        self.telelog = tl.Logger("app")
    
    def emit(self, record):
        level_map = {
            logging.INFO: self.telelog.info,
            logging.WARNING: self.telelog.warning,
            logging.ERROR: self.telelog.error,
        }
        level_map.get(record.levelno, self.telelog.info)(record.getMessage())

logging.root.addHandler(TelelogHandler())
```

## Advanced Topics

### Can I create custom output destinations?

Yes, implement the `OutputDestination` trait (Rust) or create a class with `write()` and `flush()` methods:

```python
class CustomOutput:
    def write(self, message: str):
        # Custom write logic
        pass
    
    def flush(self):
        # Custom flush logic
        pass

config = Config().with_custom_output(CustomOutput())
```

See [Custom Output Destinations](Custom-Output-Destinations) for examples.

### How do I log to a database?

```python
import telelog as tl
import sqlite3

class DatabaseOutput:
    def __init__(self, db_path):
        self.conn = sqlite3.connect(db_path)
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS logs (
                timestamp TEXT,
                level TEXT,
                message TEXT,
                data TEXT
            )
        """)
    
    def write(self, message: str):
        # Parse and insert message
        self.conn.execute("INSERT INTO logs VALUES (?, ?, ?, ?)", (...))
    
    def flush(self):
        self.conn.commit()

config = tl.Config().with_custom_output(DatabaseOutput("logs.db"))
```

### How do I filter logs based on content?

Create a filtering output destination:

```python
class FilteredOutput:
    def __init__(self, wrapped_output, exclude_patterns):
        self.output = wrapped_output
        self.exclude = exclude_patterns
    
    def write(self, message: str):
        if not any(pattern in message for pattern in self.exclude):
            self.output.write(message)
    
    def flush(self):
        self.output.flush()
```

### Can I use Telelog in libraries?

Yes, but follow best practices:

```python
# In library code
import telelog as tl

class MyLibrary:
    def __init__(self, logger=None):
        self.logger = logger or tl.Logger("mylib")
    
    def do_work(self):
        self.logger.debug("Library work")
```

Allow users to inject their logger instance.

## Troubleshooting

### Why aren't my logs appearing?

1. Check minimum log level
2. Verify output destination
3. Ensure message level >= min level

See [Troubleshooting](Troubleshooting) for detailed solutions.

### Why is performance slow?

1. Enable async mode
2. Increase buffer size
3. Reduce log level
4. Profile selectively

### How do I debug Telelog itself?

```python
config = (tl.Config()
    .with_min_level(tl.LogLevel.DEBUG)
    .with_console_output(True))

logger = tl.Logger.with_config("debug", config)
logger.debug("Debug enabled")
```

## Migration

### How do I migrate from Python logging?

See [Migration Guide](Migration-Guide) for step-by-step instructions.

Key changes:
- `logging.getLogger()` → `tl.Logger()`
- `basicConfig()` → `Config()`
- Format strings → Structured data
- Manual timing → `with logger.profile()`

### How do I migrate from other Rust loggers?

See migration examples for:
- `log` crate
- `tracing`
- `slog`
- `env_logger`

All covered in [Migration Guide](Migration-Guide).

### Can I run Telelog alongside existing loggers?

Yes, both can coexist during gradual migration:

```python
import logging
import telelog as tl

old_logger = logging.getLogger(__name__)
new_logger = tl.Logger(__name__)

# Use both during transition
old_logger.info("Old style")
new_logger.info("New style")
```

## Roadmap & Contributing

### What features are planned?

**v0.2.0:**
- Distributed tracing
- OpenTelemetry export
- Web dashboard
- Log aggregation

**v1.0.0:**
- ML anomaly detection
- Real-time alerting
- Cloud integrations

See [Feature Matrix](Feature-Matrix) for full roadmap.

### How can I contribute?

1. Fork repository on GitHub
2. Create feature branch
3. Add tests
4. Submit pull request

See `CONTRIBUTING.md` in repository.

### How do I report bugs?

1. Check [Troubleshooting](Troubleshooting)
2. Search existing GitHub issues
3. Create new issue with reproduction example
4. Include version and platform info

### Is commercial support available?

Community support is available via GitHub issues. For commercial support, contact the maintainers.

## Licensing

### What license does Telelog use?

Telelog is open source under the MIT License.

### Can I use Telelog in commercial projects?

Yes, the MIT License allows commercial use.

### Do I need to attribute Telelog?

Attribution is appreciated but not required under MIT License.

## Next Steps

- [Getting Started - Rust](Getting-Started-Rust) - Start with Rust
- [Getting Started - Python](Getting-Started-Python) - Start with Python
- [Troubleshooting](Troubleshooting) - Common issues
- [Migration Guide](Migration-Guide) - Migrate from other libraries
- [Cookbook and Recipes](Cookbook-and-Recipes) - Real-world examples
