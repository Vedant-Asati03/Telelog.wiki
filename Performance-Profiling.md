# Performance Profiling

Telelog provides automatic performance profiling with minimal overhead using RAII guards in Rust and context managers in Python.

## Basic Profiling

### Rust - ProfileGuard

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _timer = logger.profile("database_query");
    // Your operation here
    query_database();
} // Automatically logs duration when _timer is dropped

fn query_database() {
    std::thread::sleep(std::time::Duration::from_millis(50));
}
```

Output:
```
Operation completed: database_query (52ms)
```

### Python - Context Manager

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.profile("database_query"):
    # Your operation here
    query_database()
# Automatically logs duration when exiting context

def query_database():
    import time
    time.sleep(0.05)
```

## Nested Profiling

Track timing for nested operations:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _full_request = logger.profile("full_request");
    
    {
        let _db = logger.profile("database");
        query_database();
    }
    
    {
        let _cache = logger.profile("cache_update");
        update_cache();
    }
    
    {
        let _response = logger.profile("build_response");
        build_response();
    }
}
```

Output:
```
Operation completed: database (52ms)
Operation completed: cache_update (12ms)
Operation completed: build_response (5ms)
Operation completed: full_request (69ms)
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.profile("full_request"):
    with logger.profile("database"):
        query_database()
    
    with logger.profile("cache_update"):
        update_cache()
    
    with logger.profile("build_response"):
        build_response()
```

## Profiling with Context

Combine profiling with context for detailed tracking:

### Rust

```rust
use telelog::Logger;

fn process_user_request(logger: &Logger, user_id: &str) {
    logger.add_context("user_id", user_id);
    
    let _timer = logger.profile("process_request");
    
    // All logs include timing and user_id
    logger.info("Processing started");
    do_work();
    logger.info("Processing complete");
    
    logger.clear_context();
}
```

### Python

```python
import telelog as tl

def process_user_request(logger, user_id):
    logger.add_context("user_id", user_id)
    
    with logger.profile("process_request"):
        logger.info("Processing started")
        do_work()
        logger.info("Processing complete")
    
    logger.clear_context()
```

## Performance Thresholds

ProfileGuard automatically adjusts log levels based on duration:

- **< 100ms** → Debug level
- **100ms - 1000ms** → Info level
- **> 1000ms** → Warning level (slow operation)

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _fast = logger.profile("fast_op");
    std::thread::sleep(std::time::Duration::from_millis(50));
} // Logs at DEBUG level

{
    let _medium = logger.profile("medium_op");
    std::thread::sleep(std::time::Duration::from_millis(500));
} // Logs at INFO level

{
    let _slow = logger.profile("slow_op");
    std::thread::sleep(std::time::Duration::from_secs(2));
} // Logs at WARNING level
```

## Structured Profiling Data

Profiling includes structured data for analysis:

```rust
// Logged data includes:
// - operation: name of the operation
// - duration_ms: duration in milliseconds
// - duration_us: duration in microseconds
```

Example JSON output:
```json
{
  "timestamp": "2025-10-01T10:30:00.123Z",
  "level": "INFO",
  "logger": "my_app",
  "message": "Operation completed: database_query (52ms)",
  "operation": "database_query",
  "duration_ms": "52",
  "duration_us": "52000"
}
```

## Use Cases

### 1. API Endpoint Profiling

#### Rust (Axum example)

```rust
use axum::{extract::State, Json};
use telelog::Logger;

async fn get_users(State(logger): State<Logger>) -> Json<Vec<User>> {
    let _timer = logger.profile("get_users_endpoint");
    
    let users = {
        let _db = logger.profile("fetch_users_db");
        fetch_users_from_db().await
    };
    
    Json(users)
}
```

#### Python (FastAPI example)

```python
from fastapi import FastAPI, Depends
import telelog as tl

logger = tl.Logger("api")

@app.get("/users")
async def get_users():
    with logger.profile("get_users_endpoint"):
        with logger.profile("fetch_users_db"):
            users = await fetch_users_from_db()
        return users
```

### 2. Batch Processing

```rust
use telelog::Logger;

fn process_batch(logger: &Logger, items: Vec<Item>) {
    let _batch = logger.profile("batch_processing");
    
    for (i, item) in items.iter().enumerate() {
        logger.add_context("item_index", &i.to_string());
        
        let _item = logger.profile(&format!("process_item_{}", i));
        process_item(item);
        
        logger.remove_context("item_index");
    }
}
```

### 3. Database Operations

```rust
use telelog::Logger;

fn run_query(logger: &Logger, query: &str) -> Result<Vec<Row>, Error> {
    let _timer = logger.profile("database_query");
    
    logger.add_context("query", query);
    let result = execute_query(query)?;
    logger.remove_context("query");
    
    Ok(result)
}
```

## Performance Overhead

Telelog profiling has minimal overhead:

- **RAII guards** (Rust) - Zero-cost abstraction, dropped automatically
- **Context managers** (Python) - Minimal overhead, native Python pattern
- **Timestamp precision** - Microsecond accuracy
- **Conditional logging** - Respects minimum log level

## Advanced Patterns

### Manual Timing

For more control, use `ProfileGuard` methods:

```rust
use telelog::Logger;

let logger = Logger::new("my_app");
let guard = logger.profile("operation");

// Get elapsed time without logging
let elapsed = guard.elapsed();
logger.info(&format!("Halfway: {:?}", elapsed));

// Continue operation
do_more_work();

// Guard logs on drop
```

### Conditional Profiling

```rust
use telelog::{Logger, Config, LogLevel};

let config = Config::new()
    .with_min_level(LogLevel::Info)
    .with_profiling(true);

let logger = Logger::with_config("my_app", config);

// Only profiles if profiling is enabled
if config.performance.profiling_enabled {
    let _timer = logger.profile("expensive_operation");
    expensive_operation();
}
```

## Integration with Component Tracking

Combine profiling with component tracking:

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _component = logger.track_component("data_pipeline");
    let _timer = logger.profile("pipeline_execution");
    
    process_pipeline();
}
// Logs both component completion and timing
```

See [Component Tracking](Component-Tracking) for more details.

## Best Practices

### 1. Profile at Boundaries

```rust
// Good - profile at service boundaries
let _timer = logger.profile("api_call");
let _timer = logger.profile("database_query");
let _timer = logger.profile("cache_fetch");

// Avoid - too granular
let _timer = logger.profile("add_two_numbers");  // Too small
```

### 2. Use Meaningful Names

```rust
// Good
let _timer = logger.profile("fetch_user_profile");
let _timer = logger.profile("calculate_recommendations");

// Avoid
let _timer = logger.profile("operation1");
let _timer = logger.profile("func");
```

### 3. Combine with Context

```rust
logger.add_context("user_id", "12345");
let _timer = logger.profile("generate_report");
// Logs include both timing and user_id
```

### 4. Profile Async Operations

```rust
async fn async_operation(logger: &Logger) {
    let _timer = logger.profile("async_work");
    
    // Async work
    tokio::time::sleep(Duration::from_millis(100)).await;
    
    // Timer logs when dropped
}
```

## Next Steps

- [Component Tracking](Component-Tracking) - Track component relationships
- [System Monitoring](System-Monitoring) - Add CPU/memory metrics
- [Mermaid Visualization](Mermaid-Visualization) - Visualize performance
