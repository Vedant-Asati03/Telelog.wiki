# Getting Started - Python

This guide will help you get started with Telelog in your Python projects.

## Installation

```bash
pip install telelog-python
```

### From Source

```bash
git clone https://github.com/vedant-asati03/telelog.git
cd telelog
pip install maturin
maturin develop --release
```

**Requirements:** Python 3.8 or higher

## Quick Start

### Basic Logging

```python
import telelog as tl

logger = tl.Logger("my_app")

logger.debug("Debug message")
logger.info("Application started")
logger.warning("This is a warning")
logger.error("An error occurred")
logger.critical("Critical issue!")
```

### Structured Logging

```python
import telelog as tl

logger = tl.Logger("my_app")

logger.info("User logged in", {
    "user_id": "12345",
    "email": "user@example.com",
    "ip_address": "192.168.1.1"
})
```

### Context Management

```python
import telelog as tl

logger = tl.Logger("my_app")

logger.add_context("user_id", "12345")
logger.add_context("session_id", "abcdef")

logger.info("Processing request")  # Includes context

logger.remove_context("session_id")
logger.clear_context()
```

### Performance Profiling

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.profile("database_query"):
    expensive_operation()
# Automatically logs duration

def expensive_operation():
    import time
    time.sleep(0.1)
```

## Configuration

### Using Config Builder

```python
import telelog as tl

config = (tl.Config()
    .with_min_level(tl.LogLevel.DEBUG)
    .with_console_output(True)
    .with_colored_output(True))

logger = tl.Logger.with_config("my_app", config)
```

### File Output

```python
import telelog as tl

config = (tl.Config()
    .with_file_output("application.log")
    .with_json_format(True))

logger = tl.Logger.with_config("my_app", config)
```

### Preset Configurations

#### Development

```python
import telelog as tl

config = tl.Config.development()
logger = tl.Logger.with_config("my_app", config)

# Includes: Debug level, colored console, profiling, component tracking
```

#### Production

```python
import telelog as tl

config = tl.Config.production("production.log")
logger = tl.Logger.with_config("my_app", config)

# Includes: Info level, JSON format, file output, system monitoring
```

#### Performance Analysis

```python
import telelog as tl

config = tl.Config.performance_analysis("./charts")
logger = tl.Logger.with_config("my_app", config)

# Includes: Debug level, profiling, monitoring, auto-visualization
```

## Component Tracking

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("web_server"):
    logger.info("Starting web server")
    
    with logger.track_component("request_handler"):
        logger.info("Processing request")
```

## Visualization

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("data_pipeline"):
    with logger.track_component("extract"):
        logger.info("Extracting data")
    
    with logger.track_component("transform"):
        logger.info("Transforming data")

# Generate diagrams
flowchart = logger.generate_visualization("flowchart")
timeline = logger.generate_visualization("timeline")
gantt = logger.generate_visualization("gantt")
```

## Framework Integration

### Flask

```python
from flask import Flask, request, g
import telelog as tl

app = Flask(__name__)
logger = tl.Logger("flask_app")

@app.before_request
def before_request():
    g.request_id = request.headers.get('X-Request-ID', 'unknown')
    logger.add_context("request_id", g.request_id)
    logger.info("Request started")

@app.after_request
def after_request(response):
    logger.info(f"Request completed: {response.status_code}")
    logger.clear_context()
    return response
```

### FastAPI

```python
from fastapi import FastAPI, Request
import telelog as tl
import uuid

app = FastAPI()
logger = tl.Logger("fastapi_app")

@app.middleware("http")
async def logging_middleware(request: Request, call_next):
    request_id = str(uuid.uuid4())
    logger.add_context("request_id", request_id)
    
    with logger.profile(f"{request.method} {request.url.path}"):
        response = await call_next(request)
    
    logger.clear_context()
    return response
```

## Examples

Run the example files:

```bash
python examples/python/basic_logging.py
python examples/python/context_management.py
python examples/python/performance_profiling.py
python examples/python/component_tracking.py
python examples/python/visualization.py
```

## Next Steps

- [Configuration Guide](Configuration-Guide) - Complete configuration options
- [Performance Profiling](Performance-Profiling) - In-depth profiling guide
- [Component Tracking](Component-Tracking) - Component tracking details
- [Python API Reference](Python-API-Reference) - Full API documentation
- [Framework Integration](Framework-Integration) - More framework examples
