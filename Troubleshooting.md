# Troubleshooting

Common issues and solutions when using Telelog.

## Installation Issues

### Python: "No module named 'telelog'"

**Problem:**
```bash
ImportError: No module named 'telelog'
```

**Solutions:**

1. **Verify installation:**
```bash
pip list | grep telelog
```

2. **Install/reinstall:**
```bash
pip install --upgrade telelog
```

3. **Check Python environment:**
```bash
which python
pip --version
# Ensure pip matches Python version
```

4. **Virtual environment issues:**
```bash
# Activate virtual environment first
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
pip install telelog
```

### Rust: Compilation Errors

**Problem:**
```
error: failed to compile telelog
```

**Solutions:**

1. **Update Rust toolchain:**
```bash
rustup update stable
```

2. **Check Cargo.toml syntax:**
```toml
[dependencies]
telelog = "0.1.0"  # Ensure correct version
```

3. **Clear build cache:**
```bash
cargo clean
cargo build
```

4. **Check feature flags:**
```toml
[dependencies]
telelog = { version = "0.1.0", features = ["async", "console"] }
```

### Python: Build from Source Fails

**Problem:**
```bash
error: can't find Rust compiler
```

**Solutions:**

1. **Install Rust:**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

2. **Install maturin:**
```bash
pip install maturin
```

3. **Build with maturin:**
```bash
maturin develop --release
```

## Configuration Issues

### Logs Not Appearing

**Problem:** No log output visible.

**Solutions:**

1. **Check log level:**
```python
# Too high minimum level
config = Config().with_min_level(LogLevel.ERROR)  # Won't show INFO logs

# Fix: Lower the level
config = Config().with_min_level(LogLevel.DEBUG)
```

2. **Verify output destination:**
```python
# No output configured
config = Config()  # Default has console output

# Explicitly enable
config = Config().with_console_output(True)
```

3. **Check message level:**
```python
config = Config().with_min_level(LogLevel.WARNING)
logger = Logger.with_config("app", config)
logger.debug("This won't show")  # DEBUG < WARNING
logger.warning("This will show")  # WARNING >= WARNING
```

### File Output Not Working

**Problem:** Log file not created or empty.

**Solutions:**

1. **Check file path:**
```python
# Relative path - ensure working directory is correct
config = Config().with_file_output("logs/app.log")

# Absolute path - more reliable
import os
log_path = os.path.join(os.getcwd(), "logs", "app.log")
os.makedirs(os.path.dirname(log_path), exist_ok=True)
config = Config().with_file_output(log_path)
```

2. **Verify write permissions:**
```bash
# Check directory permissions
ls -la logs/
# Ensure process has write access
chmod 755 logs/
```

3. **Check disk space:**
```bash
df -h
```

4. **Flush logs:**
```python
# For buffered output
config = Config().with_buffering(False)
# Or manually flush (if custom output)
```

### JSON Format Issues

**Problem:** Invalid JSON in log output.

**Solutions:**

1. **Enable JSON format:**
```python
config = Config().with_json_format(True)
```

2. **Check structured data:**
```python
# Invalid: Non-serializable objects
logger.info("Message", {"obj": some_object})

# Valid: Convert to string
logger.info("Message", {"obj": str(some_object)})
```

3. **Verify JSON parsing:**
```python
import json

# Read and validate
with open("app.log") as f:
    for line in f:
        try:
            json.loads(line)
        except json.JSONDecodeError as e:
            print(f"Invalid JSON: {e}")
```

## Performance Issues

### High Memory Usage

**Problem:** Application consuming excessive memory.

**Solutions:**

1. **Enable buffering with limits:**
```python
config = Config()
    .with_buffering(True)
    .with_buffer_size(1024)  # Smaller buffer
```

2. **Use rotating file output:**
```python
config = Config().with_rotating_file_output("app.log", 10_000_000)  # 10MB max
```

3. **Disable system monitoring if unused:**
```python
config = Config().with_system_monitor(False)
```

4. **Clear component tracking:**
```python
# Don't accumulate too many components
# Complete them properly
with logger.track_component("task"):
    work()
# Component auto-completes and releases memory
```

5. **Profile memory usage:**
```python
config = Config().with_memory_tracking(True)
logger = Logger.with_config("app", config)

with logger.track_component("memory_test"):
    # Monitor memory delta
    heavy_operation()
```

### Slow Logging

**Problem:** Logging causing performance degradation.

**Solutions:**

1. **Enable async logging:**
```python
config = Config().with_async(True)
logger = Logger.with_config("app", config)
```

```rust
let config = Config::new().with_async(true);
let logger = Logger::with_config("app", config);
```

2. **Reduce log level in production:**
```python
import os
env = os.getenv("ENV", "development")

if env == "production":
    level = LogLevel.WARNING
else:
    level = LogLevel.DEBUG

config = Config().with_min_level(level)
```

3. **Optimize structured data:**
```python
# Avoid expensive computations in log data
# Bad:
logger.info("Data", {"result": expensive_computation()})

# Good:
if logger.min_level <= LogLevel.INFO:
    result = expensive_computation()
    logger.info("Data", {"result": result})
```

4. **Use profiling wisely:**
```python
# Don't profile everything
# Bad:
for i in range(10000):
    with logger.profile(f"iteration_{i}"):
        small_operation()

# Good:
with logger.profile("all_iterations"):
    for i in range(10000):
        small_operation()
```

### File I/O Bottleneck

**Problem:** File writing slowing down application.

**Solutions:**

1. **Enable buffering:**
```python
config = Config()
    .with_buffering(True)
    .with_buffer_size(4096)
```

2. **Use async file output:**
```python
config = Config()
    .with_async(True)
    .with_file_output("app.log")
```

3. **Consider memory-mapped files (custom output):**
```python
# See Custom Output Destinations guide
```

## Component Tracking Issues

### Components Not Completing

**Problem:** Components stuck in "running" state.

**Solutions:**

1. **Use context managers (Python):**
```python
# Bad: Manual completion
component = logger.track_component("task")
do_work()
# Forgot to complete!

# Good: Auto-completion
with logger.track_component("task"):
    do_work()
# Automatically completes
```

2. **Use RAII guards (Rust):**
```rust
// Bad: Manual tracking
logger.start_component("task");
do_work();
// Forgot to complete!

// Good: Auto-completion
{
    let _component = logger.track_component("task");
    do_work();
} // Automatically completes
```

3. **Handle exceptions:**
```python
try:
    with logger.track_component("risky"):
        risky_operation()
except Exception as e:
    logger.fail_component("risky", str(e))
    raise
```

### Visualization Not Generated

**Problem:** `generate_mermaid()` returns empty or invalid diagram.

**Solutions:**

1. **Track components first:**
```python
# Bad: No components tracked
flowchart = logger.generate_mermaid("flowchart")  # Empty

# Good: Track components
with logger.track_component("main"):
    with logger.track_component_with_parent("sub", "main"):
        work()
flowchart = logger.generate_mermaid("flowchart")  # Has content
```

2. **Check chart type:**
```python
# Valid types: "flowchart", "timeline", "gantt"
flowchart = logger.generate_mermaid("flowchart")  # ✓
timeline = logger.generate_mermaid("timeline")    # ✓
invalid = logger.generate_mermaid("invalid")      # ✗
```

3. **Verify component hierarchy:**
```python
# Parent must exist
with logger.track_component("parent"):
    with logger.track_component_with_parent("child", "parent"):  # ✓
        work()

# This will fail:
with logger.track_component_with_parent("orphan", "nonexistent"):  # ✗
    work()
```

## System Monitoring Issues

### System Monitor Unavailable

**Problem:** `get_system_monitor()` returns `None`.

**Solutions:**

1. **Check feature compilation (Rust):**
```toml
[dependencies]
telelog = { version = "0.1.0", features = ["system-monitor"] }
```

2. **Enable in configuration:**
```python
config = Config().with_system_monitor(True)
logger = Logger.with_config("app", config)
```

3. **Platform support:**
```python
# System monitoring may not work on all platforms
monitor = logger.get_system_monitor()
if monitor is None:
    logger.warning("System monitoring not available on this platform")
```

### Inaccurate CPU/Memory Readings

**Problem:** System metrics seem incorrect.

**Solutions:**

1. **Update readings:**
```python
monitor = logger.get_system_monitor()
if monitor:
    monitor.update()  # Refresh metrics
    cpu = monitor.cpu_usage()
    memory = monitor.memory_usage()
```

2. **Account for process vs system metrics:**
```python
# Telelog tracks process-specific metrics, not system-wide
# High CPU in logs = high CPU for this process
```

3. **Memory delta interpretation:**
```python
# Delta can be negative (memory freed)
delta = monitor.memory_delta()
if delta > 0:
    logger.warning(f"Memory increased by {delta} bytes")
else:
    logger.debug(f"Memory decreased by {abs(delta)} bytes")
```

## Integration Issues

### Framework Middleware Not Working

**Problem:** Logs not appearing in web framework.

**Solutions:**

1. **Ensure middleware is registered (Flask):**
```python
from flask import Flask
import telelog as tl

app = Flask(__name__)
logger = tl.Logger("web")

@app.before_request
def log_request():
    logger.info("Request started")

@app.after_request
def log_response(response):
    logger.info("Request completed")
    return response
```

2. **Check dependency injection (FastAPI):**
```python
from fastapi import FastAPI, Depends
import telelog as tl

logger = tl.Logger("api")

def get_logger():
    return logger

@app.get("/")
async def root(logger: tl.Logger = Depends(get_logger)):
    logger.info("Endpoint called")
    return {"status": "ok"}
```

3. **Verify middleware order (Axum):**
```rust
use axum::{Router, middleware};

let app = Router::new()
    .route("/", get(handler))
    .layer(middleware::from_fn(logging_middleware))  // Add layer
    .with_state(logger);
```

### Context Not Preserved Across Async

**Problem:** Context lost in async operations.

**Solutions:**

1. **Python: Use context managers:**
```python
import asyncio
import telelog as tl

logger = tl.Logger("async")

async def task():
    logger.add_context("task_id", "123")
    await asyncio.sleep(1)
    logger.info("After sleep")  # Context preserved
    logger.remove_context("task_id")

asyncio.run(task())
```

2. **Rust: Pass logger reference:**
```rust
async fn task(logger: &Logger) {
    logger.add_context("task_id", "123");
    tokio::time::sleep(Duration::from_secs(1)).await;
    logger.info("After sleep");  // Context preserved
    logger.remove_context("task_id");
}
```

## Error Messages

### Common Error Messages

#### "Failed to initialize logger"

**Cause:** Invalid configuration or missing permissions.

**Solution:**
```python
# Check configuration
config = Config()
    .with_file_output("/valid/path/app.log")  # Ensure path exists
logger = Logger.with_config("app", config)
```

#### "Output destination error"

**Cause:** Custom output destination failure.

**Solution:**
```python
# Implement error handling in custom output
class CustomOutput:
    def write(self, message: str):
        try:
            # Write logic
            pass
        except Exception as e:
            print(f"Output error: {e}")
            # Fallback behavior
```

#### "Component not found"

**Cause:** Trying to complete non-existent component.

**Solution:**
```python
# Ensure component was started
with logger.track_component("task"):
    work()

# Don't complete manually if using context manager
# logger.complete_component("task", ...)  # Not needed
```

## Debug Mode

### Enable Debug Logging

**Python:**
```python
config = Config()
    .with_min_level(LogLevel.DEBUG)
    .with_console_output(True)
logger = Logger.with_config("app", config)

logger.debug("Debug message visible")
```

**Rust:**
```rust
let config = Config::new()
    .with_min_level(LogLevel::Debug)
    .with_console_output(true);
let logger = Logger::with_config("app", config);

logger.debug("Debug message visible");
```

### Environment-based Configuration

```python
import os
import telelog as tl

def create_logger():
    env = os.getenv("ENV", "development")
    
    if env == "development":
        config = tl.Config.development()
    elif env == "production":
        config = tl.Config.production()
    else:
        config = tl.Config()
    
    return tl.Logger.with_config("app", config)
```

## Getting Help

### Collect Debug Information

```python
import telelog as tl
import sys
import platform

print(f"Python: {sys.version}")
print(f"Platform: {platform.platform()}")
print(f"Telelog: {tl.__version__}")

config = tl.Config()
    .with_min_level(tl.LogLevel.DEBUG)
    .with_console_output(True)

logger = tl.Logger.with_config("debug", config)
logger.debug("Debug info collected")
```

### Report Issues

1. Check existing issues on GitHub
2. Provide minimal reproduction example
3. Include debug information above
4. Describe expected vs actual behavior

### Community Support

- GitHub Issues: [github.com/yourusername/telelog/issues](https://github.com/yourusername/telelog/issues)
- Documentation: [telelog.readthedocs.io](https://telelog.readthedocs.io)
- Examples: See `examples/` directory in repository

## Next Steps

- [FAQ](FAQ) - Frequently asked questions
- [Configuration Guide](Configuration-Guide) - Configuration reference
- [Rust API Reference](Rust-API-Reference) - Rust API docs
- [Python API Reference](Python-API-Reference) - Python API docs
