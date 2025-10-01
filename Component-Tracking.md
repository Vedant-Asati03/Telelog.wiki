# Component Tracking

Component tracking allows you to track architectural components and their relationships, execution flow, and resource usage. This is particularly useful for understanding complex application behavior and generating visualizations.

## Basic Usage

### Rust - ComponentGuard

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _component = logger.track_component("web_server");
    logger.info("Server started");
    
    // Component automatically completed when guard drops
}
```

### Python - Context Manager

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("web_server"):
    logger.info("Server started")
    # Component automatically completed when exiting context
```

## Nested Components

Track parent-child relationships between components:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let _pipeline = logger.track_component("data_pipeline");
    logger.info("Pipeline started");
    
    {
        let _extract = logger.track_component("extract");
        logger.info("Extracting data");
    }
    
    {
        let _transform = logger.track_component("transform");
        logger.info("Transforming data");
    }
    
    {
        let _load = logger.track_component("load");
        logger.info("Loading data");
    }
}
```

Hierarchy:
```
data_pipeline
├── extract
├── transform
└── load
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("data_pipeline"):
    logger.info("Pipeline started")
    
    with logger.track_component("extract"):
        logger.info("Extracting data")
    
    with logger.track_component("transform"):
        logger.info("Transforming data")
    
    with logger.track_component("load"):
        logger.info("Loading data")
```

## Component Metadata

Add custom metadata to components:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

{
    let component = logger.track_component("api_request");
    
    // Add metadata
    component.add_metadata("method", "GET").unwrap();
    component.add_metadata("endpoint", "/api/users").unwrap();
    component.add_metadata("status", "200").unwrap();
    
    process_request();
}
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("api_request") as component:
    component.add_metadata("method", "GET")
    component.add_metadata("endpoint", "/api/users")
    component.add_metadata("status", "200")
    
    process_request()
```

## Component Status

Components can complete with different statuses:

### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

// Success (default when guard drops)
{
    let component = logger.track_component("operation");
    // Work completes successfully
} // Automatically marked as Success

// Explicit success
{
    let component = logger.track_component("operation");
    // Work here
    component.complete_success();
}

// Failure
{
    let component = logger.track_component("operation");
    if let Err(e) = risky_operation() {
        component.complete_failure(&e.to_string());
        return;
    }
}

// Cancelled
{
    let component = logger.track_component("operation");
    if should_cancel() {
        component.complete_cancelled();
        return;
    }
}
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

# Success (default when exiting context)
with logger.track_component("operation"):
    # Work completes successfully
    pass

# Explicit failure
with logger.track_component("operation") as component:
    try:
        risky_operation()
    except Exception as e:
        component.complete_failure(str(e))
        raise

# Cancelled
with logger.track_component("operation") as component:
    if should_cancel():
        component.complete_cancelled()
        return
```

## System Monitoring Integration

When the `system-monitor` feature is enabled, components automatically track CPU and memory usage:

### Rust

```rust
use telelog::Logger;

// Requires system-monitor feature
let logger = Logger::new("my_app");

{
    let _component = logger.track_component("data_processing");
    
    // Memory usage is tracked automatically
    process_large_dataset();
    
} // Logs memory delta when component completes
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

with logger.track_component("data_processing"):
    # Memory usage is tracked automatically
    process_large_dataset()
# Logs memory delta when component completes
```

## Real-World Examples

### 1. Web Request Tracking

#### Rust (Axum)

```rust
use axum::{extract::State, Json};
use telelog::Logger;

async fn handle_request(State(logger): State<Logger>) -> Json<Response> {
    let _request = logger.track_component("http_request");
    
    {
        let _auth = logger.track_component("authentication");
        authenticate_user().await;
    }
    
    {
        let _business = logger.track_component("business_logic");
        process_business_logic().await;
    }
    
    {
        let _response = logger.track_component("build_response");
        Json(build_response())
    }
}
```

#### Python (FastAPI)

```python
from fastapi import FastAPI
import telelog as tl

app = FastAPI()
logger = tl.Logger("api")

@app.get("/users")
async def get_users():
    with logger.track_component("http_request"):
        with logger.track_component("authentication"):
            await authenticate_user()
        
        with logger.track_component("business_logic"):
            await process_business_logic()
        
        with logger.track_component("build_response"):
            return build_response()
```

### 2. Batch Processing

```rust
use telelog::Logger;

fn process_batch(logger: &Logger, items: Vec<Item>) {
    let _batch = logger.track_component("batch_job");
    
    for item in items {
        let _item = logger.track_component(&format!("item_{}", item.id));
        process_item(&item);
    }
}
```

### 3. Microservice Communication

```rust
use telelog::Logger;

async fn call_microservice(logger: &Logger, service_name: &str) {
    let _call = logger.track_component(&format!("call_{}", service_name));
    
    {
        let _prepare = logger.track_component("prepare_request");
        let request = build_request();
    }
    
    {
        let _send = logger.track_component("send_request");
        let response = send_request(request).await;
    }
    
    {
        let _process = logger.track_component("process_response");
        process_response(response);
    }
}
```

## Accessing Component Data

### Get Component Tracker

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

// Track components
{
    let _comp1 = logger.track_component("component1");
    let _comp2 = logger.track_component("component2");
}

// Access tracker
let tracker = logger.get_component_tracker();
let components = tracker.get_components();

for (id, component) in components {
    println!("Component: {}, Duration: {:?}", 
             component.name, component.duration());
}
```

### Root Components

```rust
let tracker = logger.get_component_tracker();
let roots = tracker.get_root_components();

for root in roots {
    println!("Root: {}", root.name);
}
```

### Child Components

```rust
let tracker = logger.get_component_tracker();
let children = tracker.get_children("comp_0");

for child in children {
    println!("Child: {}", child.name);
}
```

## Visualization Integration

Component tracking data can be used to generate visualizations:

```rust
use telelog::{Logger, MermaidGenerator, ChartConfig, ChartType};

let logger = Logger::new("my_app");

// Track components
{
    let _comp1 = logger.track_component("service_a");
    let _comp2 = logger.track_component("service_b");
}

// Generate flowchart
let tracker = logger.get_component_tracker();
let config = ChartConfig::new()
    .with_chart_type(ChartType::Flowchart)
    .with_timing(true);

let generator = MermaidGenerator::new(config);
let diagram = generator.generate_diagram(tracker).unwrap();
println!("{}", diagram);
```

See [Mermaid Visualization](Mermaid-Visualization) for more details.

## Performance Considerations

### Minimal Overhead

Component tracking is designed for minimal performance impact:

```rust
// Low overhead - only tracks start/end times
let _component = logger.track_component("operation");
```

### Conditional Tracking

Disable component tracking in production if not needed:

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_component_tracking(false);  // Disable tracking

let logger = Logger::with_config("my_app", config);

// track_component becomes a no-op
let _component = logger.track_component("operation");
```

## Best Practices

### 1. Use Meaningful Names

```rust
// Good
let _component = logger.track_component("user_authentication");
let _component = logger.track_component("database_query");

// Avoid
let _component = logger.track_component("comp1");
let _component = logger.track_component("x");
```

### 2. Track Logical Boundaries

```rust
// Good - track at service/module boundaries
let _service = logger.track_component("payment_service");
let _handler = logger.track_component("request_handler");

// Avoid - too granular
let _add = logger.track_component("add_numbers");  // Too small
```

### 3. Add Relevant Metadata

```rust
let component = logger.track_component("api_call");
component.add_metadata("endpoint", "/api/users").unwrap();
component.add_metadata("method", "GET").unwrap();
```

### 4. Handle Errors Properly

```rust
let component = logger.track_component("operation");

match risky_operation() {
    Ok(_) => component.complete_success(),
    Err(e) => component.complete_failure(&e.to_string()),
}
```

## Next Steps

- [Mermaid Visualization](Mermaid-Visualization) - Generate diagrams from components
- [System Monitoring](System-Monitoring) - Track resource usage
- [Performance Profiling](Performance-Profiling) - Add timing information
