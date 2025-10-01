# Configuration Guide

Complete reference for configuring Telelog in Rust and Python.

## Configuration Structure

Telelog configuration is organized into sections:

- **OutputConfig** - Where and how logs are written
- **PerformanceConfig** - Profiling, monitoring, and performance settings
- **VisualizationConfig** - Chart generation settings

## Basic Configuration

### Rust

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Info)
    .with_console_output(true)
    .with_colored_output(true);

let logger = Logger::with_config("my_app", config);
```

### Python

```python
import telelog as tl

config = (tl.Config()
    .with_min_level(tl.LogLevel.INFO)
    .with_console_output(True)
    .with_colored_output(True))

logger = tl.Logger.with_config("my_app", config)
```

## Log Levels

Set minimum log level to filter messages:

```rust
use telelog::{Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Debug);    // Show all logs
    .with_min_level(LogLevel::Info);     // Default
    .with_min_level(LogLevel::Warning);  // Warnings and above
    .with_min_level(LogLevel::Error);    // Errors only
    .with_min_level(LogLevel::Critical); // Critical only
```

## Output Configuration

### Console Output

```rust
let config = Config::new()
    .with_console_output(true)       // Enable console
    .with_colored_output(true);      // Enable colors
```

```python
config = (tl.Config()
    .with_console_output(True)
    .with_colored_output(True))
```

### File Output

```rust
let config = Config::new()
    .with_file_output("application.log")
    .with_json_format(true);         // Use JSON format
```

```python
config = (tl.Config()
    .with_file_output("application.log")
    .with_json_format(True))
```

### File Rotation

```rust
let config = Config::new()
    .with_file_output("app.log")
    .with_file_rotation(
        10 * 1024 * 1024,  // Max file size (10MB)
        5                   // Keep 5 rotated files
    );
```

```python
config = (tl.Config()
    .with_file_output("app.log")
    .with_file_rotation(
        10 * 1024 * 1024,  # Max size
        5                   # Max files
    ))
```

### Multiple Outputs

```rust
let config = Config::new()
    .with_console_output(true)
    .with_file_output("app.log")
    .with_json_format(true);

// Logs go to both console (plain) and file (JSON)
```

## Performance Configuration

### Profiling

```rust
let config = Config::new()
    .with_profiling(true);  // Enable performance profiling
```

```python
config = tl.Config().with_profiling(True)
```

### System Monitoring

```rust
let config = Config::new()
    .with_monitoring(true);  // Enable CPU/memory monitoring
```

```python
config = tl.Config().with_monitoring(True)
```

### Component Tracking

```rust
let config = Config::new()
    .with_component_tracking(true);
```

```python
config = tl.Config().with_component_tracking(True)
```

### Buffering

```rust
let config = Config::new()
    .with_buffering(true)
    .with_buffer_size(1024);  // Buffer 1024 messages
```

```python
config = (tl.Config()
    .with_buffering(True)
    .with_buffer_size(1024))
```

### Async Logging

Requires `async` feature:

```rust
let config = Config::new()
    .with_async(true);
```

```python
config = tl.Config().with_async(True)
```

## Visualization Configuration

### Chart Configuration

```rust
use telelog::{Config, ChartConfig, ChartType};

let chart_config = ChartConfig::new()
    .with_chart_type(ChartType::Flowchart)
    .with_timing(true)
    .with_memory(true);

let config = Config::new()
    .with_chart_config(chart_config)
    .with_auto_generate_charts(true)
    .with_chart_output_directory("./charts");
```

```python
import telelog as tl

config = (tl.Config()
    .with_chart_config(
        tl.ChartConfig()
            .with_chart_type("flowchart")
            .with_timing(True)
            .with_memory(True)
    )
    .with_auto_generate_charts(True)
    .with_chart_output_directory("./charts"))
```

## Preset Configurations

### Development

```rust
let config = Config::development();

// Equivalent to:
Config::new()
    .with_min_level(LogLevel::Debug)
    .with_console_output(true)
    .with_colored_output(true)
    .with_profiling(true)
    .with_component_tracking(true)
```

```python
config = tl.Config.development()
```

### Production

```rust
let config = Config::production("production.log");

// Equivalent to:
Config::new()
    .with_min_level(LogLevel::Info)
    .with_console_output(false)
    .with_file_output("production.log")
    .with_json_format(true)
    .with_colored_output(false)
    .with_monitoring(true)
```

```python
config = tl.Config.production("production.log")
```

### Performance Analysis

```rust
let config = Config::performance_analysis("./charts");

// Equivalent to:
Config::new()
    .with_min_level(LogLevel::Debug)
    .with_console_output(true)
    .with_profiling(true)
    .with_monitoring(true)
    .with_component_tracking(true)
    .with_chart_config(
        ChartConfig::new()
            .with_chart_type(ChartType::Timeline)
            .with_timing(true)
            .with_memory(true)
    )
    .with_auto_generate_charts(true)
    .with_chart_output_directory("./charts")
```

```python
config = tl.Config.performance_analysis("./charts")
```

## Configuration Examples

### Development Environment

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Debug)
    .with_console_output(true)
    .with_colored_output(true)
    .with_file_output("dev.log")
    .with_json_format(false);

let logger = Logger::with_config("my_app", config);
```

### Production Environment

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Info)
    .with_console_output(false)
    .with_file_output("/var/log/myapp/app.log")
    .with_json_format(true)
    .with_file_rotation(50 * 1024 * 1024, 10)
    .with_monitoring(true);

let logger = Logger::with_config("my_app", config);
```

### Testing Environment

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Debug)
    .with_console_output(true)
    .with_colored_output(false)  // For CI/CD logs
    .with_file_output("test.log")
    .with_json_format(true);

let logger = Logger::with_config("test", config);
```

### High-Performance Environment

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Warning)  // Minimal logging
    .with_console_output(false)
    .with_file_output("app.log")
    .with_async(true)                   // Non-blocking
    .with_buffering(true)               // Batch writes
    .with_buffer_size(2048)
    .with_json_format(true);

let logger = Logger::with_config("my_app", config);
```

## Configuration from Environment

### Rust

```rust
use telelog::{Logger, Config, LogLevel};
use std::env;

let log_level = env::var("LOG_LEVEL")
    .unwrap_or_else(|_| "info".to_string())
    .parse::<LogLevel>()
    .unwrap_or(LogLevel::Info);

let log_file = env::var("LOG_FILE")
    .unwrap_or_else(|_| "app.log".to_string());

let config = Config::new()
    .with_min_level(log_level)
    .with_file_output(log_file);

let logger = Logger::with_config("my_app", config);
```

### Python

```python
import os
import telelog as tl

log_level_str = os.getenv("LOG_LEVEL", "INFO")
log_level = getattr(tl.LogLevel, log_level_str.upper())

log_file = os.getenv("LOG_FILE", "app.log")

config = (tl.Config()
    .with_min_level(log_level)
    .with_file_output(log_file))

logger = tl.Logger.with_config("my_app", config)
```

## Updating Configuration

Configuration can be updated at runtime (with limitations):

```rust
let logger = Logger::new("my_app");

// Update configuration
let new_config = Config::new()
    .with_min_level(LogLevel::Debug);

logger.set_config(new_config);
```

**Note:** Some settings like output destinations require creating a new logger instance to take full effect.

## Configuration Validation

Config is validated automatically:

```rust
let config = Config::new()
    .with_file_output("")  // Invalid empty path
    .with_buffer_size(0);  // Invalid buffer size

// Panics with validation error
let logger = Logger::with_config("my_app", config);
```

## All Configuration Options

### OutputConfig

| Option            | Type            | Default | Description                |
| ----------------- | --------------- | ------- | -------------------------- |
| `console_enabled` | bool            | true    | Enable console output      |
| `colored_output`  | bool            | true    | Enable colored console     |
| `file_enabled`    | bool            | false   | Enable file output         |
| `file_path`       | Option<PathBuf> | None    | Path to log file           |
| `json_format`     | bool            | false   | Use JSON format            |
| `max_file_size`   | u64             | 10MB    | Max file size for rotation |
| `max_files`       | u32             | 5       | Number of rotated files    |

### PerformanceConfig

| Option                       | Type  | Default | Description                   |
| ---------------------------- | ----- | ------- | ----------------------------- |
| `profiling_enabled`          | bool  | true    | Enable profiling              |
| `monitoring_enabled`         | bool  | false   | Enable system monitoring      |
| `component_tracking_enabled` | bool  | false   | Enable component tracking     |
| `buffer_size`                | usize | 1024    | Buffer size for async logging |
| `buffering_enabled`          | bool  | false   | Enable buffered output        |
| `async_enabled`              | bool  | false   | Enable async logging          |

### VisualizationConfig

| Option                 | Type                | Default | Description            |
| ---------------------- | ------------------- | ------- | ---------------------- |
| `chart_config`         | Option<ChartConfig> | None    | Chart configuration    |
| `auto_generate_charts` | bool                | false   | Auto-generate charts   |
| `output_directory`     | Option<PathBuf>     | None    | Chart output directory |

## Next Steps

- [Output Destinations](Output-Destinations) - Learn about output options
- [Performance Profiling](Performance-Profiling) - Configure profiling
- [Custom Output Destinations](Custom-Output-Destinations) - Build custom outputs
