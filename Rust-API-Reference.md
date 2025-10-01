# Rust API Reference

Complete API documentation for Telelog Rust library.

## Core Types

### `Logger`

Main logging interface.

#### Constructor

```rust
pub fn new(name: &str) -> Self
```

Creates a new logger with default configuration.

```rust
let logger = Logger::new("my_app");
```

#### `with_config`

```rust
pub fn with_config(name: &str, config: Config) -> Self
```

Creates a logger with custom configuration.

```rust
let config = Config::new().with_min_level(LogLevel::Debug);
let logger = Logger::with_config("my_app", config);
```

#### Logging Methods

```rust
pub fn debug(&self, message: &str)
pub fn info(&self, message: &str)
pub fn warning(&self, message: &str)
pub fn error(&self, message: &str)
pub fn critical(&self, message: &str)
```

Basic logging at different levels.

```rust
logger.debug("Debug message");
logger.info("Info message");
logger.warning("Warning message");
logger.error("Error message");
logger.critical("Critical message");
```

#### `debug_with`, `info_with`, etc.

```rust
pub fn info_with(&self, message: &str, data: &[(&str, impl ToString)])
```

Log with structured data.

```rust
logger.info_with("User action", &[
    ("user_id", "12345"),
    ("action", "login"),
    ("ip", "192.168.1.1"),
]);
```

#### Context Management

```rust
pub fn add_context(&self, key: &str, value: impl ToString)
pub fn remove_context(&self, key: &str)
pub fn clear_context(&self)
```

Manage persistent context across logs.

```rust
logger.add_context("request_id", "abc123");
logger.info("Processing request");  // Includes request_id
logger.remove_context("request_id");
```

#### Performance Profiling

```rust
pub fn profile(&self, name: &str) -> ProfileGuard
```

Start performance profiling. Returns RAII guard.

```rust
{
    let _timer = logger.profile("database_query");
    execute_query();
} // Automatically logs duration
```

#### Component Tracking

```rust
pub fn track_component(&self, name: &str) -> ComponentGuard
pub fn track_component_with_parent(&self, name: &str, parent: &str) -> ComponentGuard
```

Track architectural components.

```rust
{
    let _component = logger.track_component("api_handler");
    handle_request();
} // Automatically completes component
```

```rust
{
    let _parent = logger.track_component("request");
    {
        let _child = logger.track_component_with_parent("auth", "request");
        authenticate();
    }
}
```

#### Component Finalization

```rust
pub fn complete_component(&self, name: &str, status: ComponentStatus)
pub fn fail_component(&self, name: &str, error: &str)
pub fn cancel_component(&self, name: &str)
```

Manually finalize components.

```rust
logger.complete_component("task", ComponentStatus::Success);
logger.fail_component("task", "Database connection failed");
logger.cancel_component("task");
```

#### Visualization

```rust
pub fn generate_mermaid(&self, chart_type: &str) -> String
pub fn generate_mermaid_with_config(&self, config: ChartConfig) -> String
```

Generate Mermaid diagrams.

```rust
let flowchart = logger.generate_mermaid("flowchart");
println!("{}", flowchart);

let config = ChartConfig::new()
    .with_chart_type("timeline")
    .with_title("Request Flow");
let timeline = logger.generate_mermaid_with_config(config);
```

#### System Monitoring

```rust
pub fn get_system_monitor(&self) -> Option<SystemMonitor>
```

Access system monitoring (requires `system-monitor` feature).

```rust
if let Some(monitor) = logger.get_system_monitor() {
    logger.info_with("System stats", &[
        ("cpu_usage", &monitor.cpu_usage().to_string()),
        ("memory_mb", &monitor.memory_usage().to_string()),
    ]);
}
```

### `Config`

Configuration builder.

#### Constructor

```rust
pub fn new() -> Self
```

Create default configuration.

```rust
let config = Config::new();
```

#### Output Configuration

```rust
pub fn with_console_output(self, enabled: bool) -> Self
pub fn with_file_output(self, path: impl Into<String>) -> Self
pub fn with_rotating_file_output(self, path: impl Into<String>, max_size: u64) -> Self
pub fn with_custom_output(self, output: Box<dyn OutputDestination>) -> Self
```

Configure output destinations.

```rust
let config = Config::new()
    .with_console_output(true)
    .with_file_output("app.log")
    .with_rotating_file_output("app.log", 10_000_000);
```

#### Log Level

```rust
pub fn with_min_level(self, level: LogLevel) -> Self
```

Set minimum log level.

```rust
let config = Config::new().with_min_level(LogLevel::Warning);
```

#### Format Options

```rust
pub fn with_json_format(self, enabled: bool) -> Self
pub fn with_timestamps(self, enabled: bool) -> Self
pub fn with_colors(self, enabled: bool) -> Self
```

Configure output format.

```rust
let config = Config::new()
    .with_json_format(true)
    .with_timestamps(true)
    .with_colors(false);
```

#### Performance Options

```rust
pub fn with_async(self, enabled: bool) -> Self
pub fn with_buffering(self, enabled: bool) -> Self
pub fn with_buffer_size(self, size: usize) -> Self
```

Configure performance features.

```rust
let config = Config::new()
    .with_async(true)
    .with_buffering(true)
    .with_buffer_size(2048);
```

#### Profile Thresholds

```rust
pub fn with_profile_thresholds(self, debug_ms: u64, info_ms: u64, warning_ms: u64) -> Self
```

Set profiling thresholds (default: 100ms, 1000ms, 5000ms).

```rust
let config = Config::new()
    .with_profile_thresholds(50, 500, 2000);
```

#### System Monitoring

```rust
pub fn with_system_monitor(self, enabled: bool) -> Self
pub fn with_memory_tracking(self, enabled: bool) -> Self
```

Enable system monitoring (requires feature).

```rust
let config = Config::new()
    .with_system_monitor(true)
    .with_memory_tracking(true);
```

### `LogLevel`

Log level enumeration.

```rust
pub enum LogLevel {
    Debug,
    Info,
    Warning,
    Error,
    Critical,
}
```

Ordered from lowest to highest severity.

```rust
use telelog::LogLevel;

let config = Config::new().with_min_level(LogLevel::Info);
```

### `ComponentStatus`

Component completion status.

```rust
pub enum ComponentStatus {
    Success,
    Failed,
    Cancelled,
}
```

Used for component finalization.

```rust
logger.complete_component("task", ComponentStatus::Success);
```

### `ProfileGuard`

RAII guard for performance profiling.

Automatically logs duration when dropped.

```rust
{
    let _guard = logger.profile("operation");
    expensive_operation();
} // Duration logged here
```

### `ComponentGuard`

RAII guard for component tracking.

Automatically completes component when dropped.

```rust
{
    let _guard = logger.track_component("service");
    run_service();
} // Component completed here
```

## Traits

### `OutputDestination`

Trait for custom output destinations.

```rust
pub trait OutputDestination: Send + Sync {
    fn write(&self, message: &str);
    fn flush(&self);
}
```

Implement for custom outputs.

```rust
use telelog::OutputDestination;

struct DatabaseOutput {
    // fields
}

impl OutputDestination for DatabaseOutput {
    fn write(&self, message: &str) {
        // Write to database
    }
    
    fn flush(&self) {
        // Flush pending writes
    }
}
```

## Visualization Types

### `ChartConfig`

Configuration for Mermaid chart generation.

```rust
pub struct ChartConfig {
    // private fields
}
```

#### Methods

```rust
pub fn new() -> Self
pub fn with_chart_type(self, chart_type: impl Into<String>) -> Self
pub fn with_title(self, title: impl Into<String>) -> Self
pub fn with_orientation(self, orientation: impl Into<String>) -> Self
```

Configure chart generation.

```rust
let config = ChartConfig::new()
    .with_chart_type("flowchart")
    .with_title("Request Flow")
    .with_orientation("TD");
```

### Chart Types

Available chart types for `generate_mermaid()`:

- `"flowchart"` - Component flowchart
- `"timeline"` - Temporal timeline
- `"gantt"` - Gantt chart

```rust
let flowchart = logger.generate_mermaid("flowchart");
let timeline = logger.generate_mermaid("timeline");
let gantt = logger.generate_mermaid("gantt");
```

## System Monitoring

### `SystemMonitor`

System resource monitoring (requires `system-monitor` feature).

```rust
pub struct SystemMonitor {
    // private fields
}
```

#### Methods

```rust
pub fn cpu_usage(&self) -> f32
pub fn memory_usage(&self) -> u64
pub fn memory_delta(&self) -> i64
pub fn update(&mut self)
```

Access system metrics.

```rust
if let Some(mut monitor) = logger.get_system_monitor() {
    monitor.update();
    let cpu = monitor.cpu_usage();
    let memory = monitor.memory_usage();
    let delta = monitor.memory_delta();
}
```

## Feature Flags

### Default Features

```toml
[dependencies]
telelog = "0.1.0"
```

Includes: `console`, `system-monitor`

### Async Support

```toml
[dependencies]
telelog = { version = "0.1.0", features = ["async"] }
```

Enables async logging.

### Python Bindings

```toml
[dependencies]
telelog = { version = "0.1.0", features = ["python"] }
```

Enables Python FFI.

### All Features

```toml
[dependencies]
telelog = { version = "0.1.0", features = ["async", "python", "console", "system-monitor"] }
```

## Presets

### Development

```rust
let logger = Logger::with_config("app", Config::development());
```

- Console output
- Debug level
- Colors enabled
- Timestamps enabled

### Production

```rust
let logger = Logger::with_config("app", Config::production());
```

- File output (app.log)
- Info level
- JSON format
- Async enabled
- System monitoring

### Performance Analysis

```rust
let logger = Logger::with_config("app", Config::performance_analysis());
```

- Debug level
- Profiling enabled
- System monitoring
- Memory tracking

## Examples

### Basic Setup

```rust
use telelog::{Logger, Config, LogLevel};

fn main() {
    let config = Config::new()
        .with_min_level(LogLevel::Debug)
        .with_console_output(true);
    
    let logger = Logger::with_config("my_app", config);
    
    logger.info("Application started");
}
```

### Full-Featured Application

```rust
use telelog::{Logger, Config, LogLevel, ComponentStatus};

fn main() {
    let config = Config::new()
        .with_min_level(LogLevel::Debug)
        .with_console_output(true)
        .with_file_output("app.log")
        .with_async(true)
        .with_system_monitor(true);
    
    let logger = Logger::with_config("app", config);
    
    logger.add_context("env", "production");
    
    {
        let _component = logger.track_component("main");
        
        {
            let _timer = logger.profile("startup");
            initialize_app(&logger);
        }
        
        run_app(&logger);
    }
    
    let flowchart = logger.generate_mermaid("flowchart");
    std::fs::write("architecture.mmd", flowchart).ok();
}
```

## Next Steps

- [Python API Reference](Python-API-Reference) - Python bindings
- [Configuration Guide](Configuration-Guide) - Configuration details
- [Custom Output Destinations](Custom-Output-Destinations) - Custom outputs
