# Python API Reference

Complete API documentation for Telelog Python bindings.

## Core Classes

### `Logger`

Main logging interface.

#### Constructor

```python
def __init__(self, name: str)
```

Creates a new logger with default configuration.

```python
import telelog as tl

logger = tl.Logger("my_app")
```

#### `with_config`

```python
@classmethod
def with_config(cls, name: str, config: Config) -> Logger
```

Creates a logger with custom configuration.

```python
config = tl.Config().with_min_level(tl.LogLevel.DEBUG)
logger = tl.Logger.with_config("my_app", config)
```

#### Logging Methods

```python
def debug(self, message: str, data: dict = None)
def info(self, message: str, data: dict = None)
def warning(self, message: str, data: dict = None)
def error(self, message: str, data: dict = None)
def critical(self, message: str, data: dict = None)
```

Log messages at different levels.

```python
logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message")
logger.critical("Critical message")
```

#### Structured Logging

```python
logger.info("User action", {
    "user_id": "12345",
    "action": "login",
    "ip": "192.168.1.1"
})
```

#### Context Management

```python
def add_context(self, key: str, value: str)
def remove_context(self, key: str)
def clear_context(self)
```

Manage persistent context.

```python
logger.add_context("request_id", "abc123")
logger.info("Processing request")  # Includes request_id
logger.remove_context("request_id")
```

#### Performance Profiling

```python
def profile(self, name: str) -> ProfileContext
```

Start performance profiling. Returns context manager.

```python
with logger.profile("database_query"):
    execute_query()
# Automatically logs duration
```

#### Component Tracking

```python
def track_component(self, name: str) -> ComponentContext
def track_component_with_parent(self, name: str, parent: str) -> ComponentContext
```

Track architectural components.

```python
with logger.track_component("api_handler"):
    handle_request()
# Automatically completes component
```

```python
with logger.track_component("request"):
    with logger.track_component_with_parent("auth", "request"):
        authenticate()
```

#### Component Finalization

```python
def complete_component(self, name: str, status: ComponentStatus)
def fail_component(self, name: str, error: str)
def cancel_component(self, name: str)
```

Manually finalize components.

```python
logger.complete_component("task", tl.ComponentStatus.SUCCESS)
logger.fail_component("task", "Database connection failed")
logger.cancel_component("task")
```

#### Visualization

```python
def generate_mermaid(self, chart_type: str) -> str
def generate_mermaid_with_config(self, config: ChartConfig) -> str
```

Generate Mermaid diagrams.

```python
flowchart = logger.generate_mermaid("flowchart")
print(flowchart)

config = tl.ChartConfig().with_chart_type("timeline").with_title("Request Flow")
timeline = logger.generate_mermaid_with_config(config)
```

#### System Monitoring

```python
def get_system_monitor(self) -> SystemMonitor | None
```

Access system monitoring (requires installation with system-monitor support).

```python
monitor = logger.get_system_monitor()
if monitor:
    logger.info("System stats", {
        "cpu_usage": monitor.cpu_usage(),
        "memory_mb": monitor.memory_usage()
    })
```

### `Config`

Configuration builder.

#### Constructor

```python
def __init__(self)
```

Create default configuration.

```python
config = tl.Config()
```

#### Output Configuration

```python
def with_console_output(self, enabled: bool) -> Config
def with_file_output(self, path: str) -> Config
def with_rotating_file_output(self, path: str, max_size: int) -> Config
```

Configure output destinations.

```python
config = (tl.Config()
    .with_console_output(True)
    .with_file_output("app.log")
    .with_rotating_file_output("app.log", 10_000_000))
```

#### Log Level

```python
def with_min_level(self, level: LogLevel) -> Config
```

Set minimum log level.

```python
config = tl.Config().with_min_level(tl.LogLevel.WARNING)
```

#### Format Options

```python
def with_json_format(self, enabled: bool) -> Config
def with_timestamps(self, enabled: bool) -> Config
def with_colors(self, enabled: bool) -> Config
```

Configure output format.

```python
config = (tl.Config()
    .with_json_format(True)
    .with_timestamps(True)
    .with_colors(False))
```

#### Performance Options

```python
def with_async(self, enabled: bool) -> Config
def with_buffering(self, enabled: bool) -> Config
def with_buffer_size(self, size: int) -> Config
```

Configure performance features.

```python
config = (tl.Config()
    .with_async(True)
    .with_buffering(True)
    .with_buffer_size(2048))
```

#### Profile Thresholds

```python
def with_profile_thresholds(self, debug_ms: int, info_ms: int, warning_ms: int) -> Config
```

Set profiling thresholds (default: 100ms, 1000ms, 5000ms).

```python
config = tl.Config().with_profile_thresholds(50, 500, 2000)
```

#### System Monitoring

```python
def with_system_monitor(self, enabled: bool) -> Config
def with_memory_tracking(self, enabled: bool) -> Config
```

Enable system monitoring.

```python
config = (tl.Config()
    .with_system_monitor(True)
    .with_memory_tracking(True))
```

### `LogLevel`

Log level enumeration.

```python
class LogLevel(Enum):
    DEBUG = auto()
    INFO = auto()
    WARNING = auto()
    ERROR = auto()
    CRITICAL = auto()
```

Ordered from lowest to highest severity.

```python
import telelog as tl

config = tl.Config().with_min_level(tl.LogLevel.INFO)
```

### `ComponentStatus`

Component completion status.

```python
class ComponentStatus(Enum):
    SUCCESS = auto()
    FAILED = auto()
    CANCELLED = auto()
```

Used for component finalization.

```python
logger.complete_component("task", tl.ComponentStatus.SUCCESS)
```

## Context Managers

### `ProfileContext`

Context manager for performance profiling.

Automatically logs duration when exiting.

```python
with logger.profile("operation"):
    expensive_operation()
# Duration logged here
```

### `ComponentContext`

Context manager for component tracking.

Automatically completes component when exiting.

```python
with logger.track_component("service"):
    run_service()
# Component completed here
```

## Visualization Classes

### `ChartConfig`

Configuration for Mermaid chart generation.

```python
class ChartConfig:
    def __init__(self)
    def with_chart_type(self, chart_type: str) -> ChartConfig
    def with_title(self, title: str) -> ChartConfig
    def with_orientation(self, orientation: str) -> ChartConfig
```

Configure chart generation.

```python
config = (tl.ChartConfig()
    .with_chart_type("flowchart")
    .with_title("Request Flow")
    .with_orientation("TD"))
```

### Chart Types

Available chart types for `generate_mermaid()`:

- `"flowchart"` - Component flowchart
- `"timeline"` - Temporal timeline
- `"gantt"` - Gantt chart

```python
flowchart = logger.generate_mermaid("flowchart")
timeline = logger.generate_mermaid("timeline")
gantt = logger.generate_mermaid("gantt")
```

## System Monitoring

### `SystemMonitor`

System resource monitoring.

```python
class SystemMonitor:
    def cpu_usage(self) -> float
    def memory_usage(self) -> int
    def memory_delta(self) -> int
    def update(self)
```

Access system metrics.

```python
monitor = logger.get_system_monitor()
if monitor:
    monitor.update()
    cpu = monitor.cpu_usage()
    memory = monitor.memory_usage()
    delta = monitor.memory_delta()
```

## Installation

### Basic Installation

```bash
pip install telelog
```

### From Source

```bash
git clone https://github.com/yourusername/telelog
cd telelog
pip install .
```

### Development Installation

```bash
pip install maturin
maturin develop
```

## Presets

### Development

```python
logger = tl.Logger.with_config("app", tl.Config.development())
```

- Console output
- Debug level
- Colors enabled
- Timestamps enabled

### Production

```python
logger = tl.Logger.with_config("app", tl.Config.production())
```

- File output (app.log)
- Info level
- JSON format
- Async enabled
- System monitoring

### Performance Analysis

```python
logger = tl.Logger.with_config("app", tl.Config.performance_analysis())
```

- Debug level
- Profiling enabled
- System monitoring
- Memory tracking

## Type Hints

Telelog supports type hints for better IDE integration.

```python
from typing import Dict, Optional
import telelog as tl

def setup_logger(name: str, config: Optional[tl.Config] = None) -> tl.Logger:
    if config is None:
        config = tl.Config()
    return tl.Logger.with_config(name, config)

def log_user_action(logger: tl.Logger, action: str, data: Dict[str, str]) -> None:
    logger.info(f"User {action}", data)
```

## Examples

### Basic Setup

```python
import telelog as tl

def main():
    config = (tl.Config()
        .with_min_level(tl.LogLevel.DEBUG)
        .with_console_output(True))
    
    logger = tl.Logger.with_config("my_app", config)
    logger.info("Application started")

if __name__ == "__main__":
    main()
```

### Web Application

```python
import telelog as tl
from flask import Flask, request

app = Flask(__name__)
logger = tl.Logger("web_app")

@app.before_request
def before_request():
    logger.add_context("request_id", request.headers.get("X-Request-ID", "unknown"))
    logger.add_context("path", request.path)
    logger.add_context("method", request.method)

@app.after_request
def after_request(response):
    logger.info("Request completed", {
        "status": response.status_code
    })
    logger.clear_context()
    return response

@app.route("/api/users/<user_id>")
def get_user(user_id):
    with logger.profile("get_user"):
        with logger.track_component("database"):
            user = fetch_user(user_id)
        return {"user": user}
```

### Async Application

```python
import asyncio
import telelog as tl

async def main():
    config = (tl.Config()
        .with_async(True)
        .with_console_output(True))
    
    logger = tl.Logger.with_config("async_app", config)
    
    with logger.track_component("async_task"):
        with logger.profile("async_operation"):
            await async_operation()
        
        logger.info("Async operation completed")
    
    # Generate visualization
    flowchart = logger.generate_mermaid("flowchart")
    with open("async_flow.mmd", "w") as f:
        f.write(flowchart)

if __name__ == "__main__":
    asyncio.run(main())
```

### Data Processing Pipeline

```python
import telelog as tl
import pandas as pd

def process_data(logger: tl.Logger):
    with logger.track_component("data_pipeline"):
        with logger.profile("load_data"):
            df = pd.read_csv("data.csv")
            logger.info("Data loaded", {"rows": len(df)})
        
        with logger.profile("transform_data"):
            df = transform(df)
            logger.info("Data transformed", {"rows": len(df)})
        
        with logger.profile("save_data"):
            df.to_csv("output.csv")
            logger.info("Data saved")
    
    # Generate timeline
    timeline = logger.generate_mermaid("timeline")
    print(timeline)
```

### Error Handling

```python
import telelog as tl

def risky_operation(logger: tl.Logger):
    try:
        with logger.track_component("risky_op"):
            with logger.profile("operation"):
                # Risky code
                result = perform_operation()
                logger.info("Operation successful", {"result": result})
                return result
    except Exception as e:
        logger.error("Operation failed", {
            "error": str(e),
            "error_type": type(e).__name__
        })
        logger.fail_component("risky_op", str(e))
        raise
```

## Testing Support

### Mock Logger

```python
import telelog as tl
from unittest.mock import Mock

def test_logging():
    # Create logger with memory output for testing
    logger = tl.Logger("test")
    
    # Log some messages
    logger.info("Test message", {"key": "value"})
    
    # Verify (implementation-specific)
    # In actual tests, you'd capture output or use custom destination
```

### Integration Testing

```python
import telelog as tl
import tempfile
import os

def test_file_output():
    with tempfile.TemporaryDirectory() as tmpdir:
        log_file = os.path.join(tmpdir, "test.log")
        
        config = tl.Config().with_file_output(log_file)
        logger = tl.Logger.with_config("test", config)
        
        logger.info("Test message")
        
        with open(log_file) as f:
            content = f.read()
            assert "Test message" in content
```

## Next Steps

- [Rust API Reference](Rust-API-Reference) - Rust library API
- [Configuration Guide](Configuration-Guide) - Configuration details
- [Cookbook and Recipes](Cookbook-and-Recipes) - Usage patterns
