# System Monitoring

Telelog integrates with system monitoring to track CPU and memory usage alongside your logs. This requires the `system-monitor` feature (enabled by default).

## Installation

### Rust

```toml
[dependencies]
telelog = { version = "0.1.0", features = ["system-monitor"] }
```

### Python

System monitoring is included by default in the Python package.

## Basic Usage

System monitoring is automatically integrated with component tracking:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _component = logger.track_component("data_processing");
    
    // CPU and memory are tracked automatically
    process_large_dataset();
    
} // Logs memory delta when component completes
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("data_processing"):
    # CPU and memory are tracked automatically
    process_large_dataset()
# Logs memory delta when component completes
```

## Manual System Monitoring

Access the system monitor directly:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

// Access system monitor
let monitor = logger.system_monitor();
let mut monitor_guard = monitor.write();

monitor_guard.refresh();

let memory_usage = monitor_guard.memory_usage();
let cpu_usage = monitor_guard.cpu_usage();

logger.info_with("System metrics", &[
    ("memory_percent", &memory_usage.to_string()),
    ("cpu_percent", &cpu_usage.to_string()),
]);
```

## Component Memory Tracking

Components automatically track memory deltas:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let component = logger.track_component("memory_intensive");
    
    // Allocate memory
    let large_vec: Vec<u8> = vec![0; 10_000_000]; // 10MB
    
    // Manually update memory usage
    component.update_memory_usage().unwrap();
    
    // Use the data
    process_data(&large_vec);
    
} // Logs memory delta on drop
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("memory_intensive") as component:
    # Allocate memory
    large_list = [0] * 10_000_000  # Approx 10MB
    
    # Manually update memory usage
    component.update_memory_usage()
    
    # Use the data
    process_data(large_list)
# Logs memory delta on exit
```

## Monitoring Configuration

Enable or disable system monitoring:

### Rust

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_monitoring(true);  // Enable system monitoring

let logger = Logger::with_config("my_app", config);
```

### Python

```python
import telelog as tl

config = tl.Config().with_monitoring(True)
logger = tl.Logger.with_config("my_app", config)
```

## Performance Analysis Preset

Use the performance analysis preset for comprehensive monitoring:

### Rust

```rust
use telelog::{Logger, Config};

let config = Config::performance_analysis("./analysis");
let logger = Logger::with_config("my_app", config);

// Includes:
// - System monitoring enabled
// - Component tracking enabled
// - Performance profiling enabled
// - Auto-generate visualizations
```

### Python

```python
import telelog as tl

config = tl.Config.performance_analysis("./analysis")
logger = tl.Logger.with_config("my_app", config)
```

## Monitoring Metrics

### Available Metrics

1. **Memory Usage** - Percentage of total system memory used
2. **Process Memory** - Memory used by the current process (bytes)
3. **CPU Usage** - Global CPU usage percentage
4. **Memory Delta** - Memory change during component execution

### Structured Output

```json
{
  "timestamp": "2025-10-01T10:30:00Z",
  "level": "INFO",
  "logger": "my_app",
  "component": "data_processing",
  "memory_bytes": 10485760,
  "memory_delta": "+10MB"
}
```

## Use Cases

### 1. Memory Leak Detection

```rust
use telelog::Logger;

fn process_items(logger: &Logger, items: Vec<Item>) {
    for item in items {
        let _component = logger.track_component(&format!("item_{}", item.id));
        process_item(item);
        // Monitor memory growth over iterations
    }
}
```

### 2. Performance Bottleneck Identification

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _pipeline = logger.track_component("pipeline");
    
    {
        let _step1 = logger.track_component("step1");
        step1(); // Check memory usage
    }
    
    {
        let _step2 = logger.track_component("step2");
        step2(); // Compare memory with step1
    }
}
```

### 3. Resource-Intensive Operations

```rust
use telelog::Logger;

async fn process_large_file(logger: &Logger, file_path: &str) {
    let _component = logger.track_component("file_processing");
    
    logger.info(&format!("Processing file: {}", file_path));
    
    let data = load_file(file_path).await;
    let processed = process_data(data);
    save_results(processed).await;
    
    // Memory usage logged automatically
}
```

## Monitoring Best Practices

### 1. Enable for Development and Analysis

```rust
// Development - enable monitoring
let config = Config::development();

// Production - disable if not needed
let config = Config::production("app.log")
    .with_monitoring(false);
```

### 2. Combine with Profiling

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _timer = logger.profile("operation");
    let _component = logger.track_component("operation");
    
    expensive_operation();
    
    // Logs both timing and memory usage
}
```

### 3. Track Memory-Intensive Components

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _component = logger.track_component("ml_training");
    
    // Memory-intensive ML training
    train_model();
    
    // Automatically tracks memory delta
}
```

### 4. Monitor Long-Running Processes

```rust
use telelog::Logger;
use std::time::Duration;

let logger = Logger::new("my_app");

{
    let _component = logger.track_component("batch_job");
    
    for i in 0..1000 {
        process_batch_item(i);
        
        if i % 100 == 0 {
            // Periodic memory check
            let monitor = logger.system_monitor();
            let mut m = monitor.write();
            m.refresh();
            logger.info_with("Progress", &[
                ("items", &i.to_string()),
                ("memory_percent", &m.memory_usage().to_string()),
            ]);
        }
    }
}
```

## Platform Support

System monitoring is supported on:
- Linux
- macOS
- Windows

Different platforms may provide different levels of detail for system metrics.

## Performance Impact

System monitoring has minimal overhead:

- **Memory tracking** - Captured at component start/end only
- **CPU tracking** - Sampled when requested
- **Process memory** - Fast system call

Disable in production if not needed to eliminate any overhead.

## Troubleshooting

### Issue: Memory metrics not available

**Solution:** Ensure the `system-monitor` feature is enabled:

```toml
telelog = { version = "0.1.0", features = ["system-monitor"] }
```

### Issue: High monitoring overhead

**Solution:** Disable system monitoring in production:

```rust
let config = Config::new().with_monitoring(false);
```

### Issue: Inaccurate memory deltas

**Solution:** Ensure garbage collection (Python) or allocator behavior is considered. Memory tracking shows process-level memory, which may not immediately reflect allocations/deallocations.

## Next Steps

- [Component Tracking](Component-Tracking) - Track component relationships
- [Performance Profiling](Performance-Profiling) - Add timing information
- [Mermaid Visualization](Mermaid-Visualization) - Visualize with metrics
