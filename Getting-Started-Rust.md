# Getting Started - Rust

This guide will help you get started with Telelog in your Rust projects.

## Installation

Add Telelog to your `Cargo.toml`:

```toml
[dependencies]
telelog = "0.1.0"
```

### Optional Features

```toml
[dependencies]
telelog = { version = "0.1.0", features = ["async", "system-monitor"] }
```

Available features:
- **`console`** (enabled by default) - Rich console output with colors
- **`system-monitor`** (enabled by default) - System resource monitoring
- **`async`** - Async logging support
- **`python`** - Python bindings (for building Python package)

## Quick Start

### Basic Logging

```rust
use telelog::Logger;

fn main() {
    let logger = Logger::new("my_app");
    
    logger.debug("Debug message");
    logger.info("Application started");
    logger.warning("This is a warning");
    logger.error("An error occurred");
    logger.critical("Critical issue!");
}
```

### Structured Logging

```rust
use telelog::Logger;

fn main() {
    let logger = Logger::new("my_app");
    
    logger.info_with("User logged in", &[
        ("user_id", "12345"),
        ("email", "user@example.com"),
        ("ip_address", "192.168.1.1"),
    ]);
}
```

### Context Management

```rust
use telelog::Logger;

fn main() {
    let logger = Logger::new("my_app");
    
    logger.add_context("user_id", "12345");
    logger.add_context("session_id", "abcdef");
    
    logger.info("Processing request");  // Includes context
    
    logger.remove_context("session_id");
    logger.clear_context();
}
```

### Performance Profiling

```rust
use telelog::Logger;

fn main() {
    let logger = Logger::new("my_app");
    
    {
        let _timer = logger.profile("database_query");
        expensive_operation();
    } // Automatically logs duration
}

fn expensive_operation() {
    std::thread::sleep(std::time::Duration::from_millis(100));
}
```

## Configuration

### Using Config Builder

```rust
use telelog::{Logger, Config, LogLevel};

fn main() {
    let config = Config::new()
        .with_min_level(LogLevel::Debug)
        .with_console_output(true)
        .with_colored_output(true);
    
    let logger = Logger::with_config("my_app", config);
}
```

### File Output

```rust
use telelog::{Logger, Config};

fn main() {
    let config = Config::new()
        .with_file_output("application.log")
        .with_json_format(true);
    
    let logger = Logger::with_config("my_app", config);
}
```

### Preset Configurations

#### Development

```rust
use telelog::{Logger, Config};

fn main() {
    let config = Config::development();
    let logger = Logger::with_config("my_app", config);
    
    // Includes: Debug level, colored console, profiling, component tracking
}
```

#### Production

```rust
use telelog::{Logger, Config};

fn main() {
    let config = Config::production("production.log");
    let logger = Logger::with_config("my_app", config);
    
    // Includes: Info level, JSON format, file output, system monitoring
}
```

#### Performance Analysis

```rust
use telelog::{Logger, Config};

fn main() {
    let config = Config::performance_analysis("./charts");
    let logger = Logger::with_config("my_app", config);
    
    // Includes: Debug level, profiling, monitoring, auto-visualization
}
```

## Component Tracking

```rust
use telelog::Logger;

fn main() {
    let logger = Logger::new("my_app");
    
    {
        let _component = logger.track_component("web_server");
        logger.info("Starting web server");
        
        {
            let _handler = logger.track_component("request_handler");
            logger.info("Processing request");
        }
    }
}
```

## Multi-threaded Usage

```rust
use telelog::Logger;
use std::thread;

fn main() {
    let logger = Logger::new("my_app");
    
    let mut handles = vec![];
    
    for i in 0..5 {
        let logger_clone = logger.clone();
        let handle = thread::spawn(move || {
            logger_clone.info(&format!("Thread {} started", i));
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}
```

## Examples

Run the example files:

```bash
cargo run --example 01_basic_logging
cargo run --example 02_context_management
cargo run --example 03_performance_profiling
cargo run --example 04_component_tracking
cargo run --example 05_visualization
```

## Next Steps

- [Configuration Guide](Configuration-Guide) - Complete configuration options
- [Performance Profiling](Performance-Profiling) - In-depth profiling guide
- [Component Tracking](Component-Tracking) - Component tracking details
- [Rust API Reference](Rust-API-Reference) - Full API documentation
