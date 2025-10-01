# Mermaid Visualization

Telelog can generate Mermaid diagrams from component tracking data, providing visual insights into your application's execution flow, timing, and architecture.

## Overview

Generate three types of diagrams:
- **Flowchart** - Component relationships and dependencies
- **Timeline** - Execution order and timing
- **Gantt Chart** - Component durations and overlaps

## Basic Usage

### Rust

```rust
use telelog::{Logger, MermaidGenerator, ChartConfig, ChartType};

let logger = Logger::new("my_app");

// Track components
{
    let _pipeline = logger.track_component("data_pipeline");
    {
        let _extract = logger.track_component("extract");
        // extraction logic
    }
    {
        let _transform = logger.track_component("transform");
        // transformation logic
    }
}

// Generate flowchart
let tracker = logger.get_component_tracker();
let config = ChartConfig::new()
    .with_chart_type(ChartType::Flowchart);

let generator = MermaidGenerator::new(config);
let diagram = generator.generate_diagram(tracker).unwrap();
println!("{}", diagram);
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

# Track components
with logger.track_component("data_pipeline"):
    with logger.track_component("extract"):
        # extraction logic
        pass
    with logger.track_component("transform"):
        # transformation logic
        pass

# Generate flowchart
diagram = logger.generate_visualization("flowchart")
print(diagram)
```

## Chart Types

### Flowchart

Shows component relationships and dependencies:

```rust
use telelog::{ChartConfig, ChartType, MermaidGenerator};

let config = ChartConfig::new()
    .with_chart_type(ChartType::Flowchart)
    .with_timing(true);

let generator = MermaidGenerator::new(config);
let diagram = generator.generate_diagram(tracker).unwrap();
```

Output:
```mermaid
flowchart TB
    comp_0["data_pipeline<br/>150ms"]
    comp_1["extract<br/>50ms"]
    comp_2["transform<br/>100ms"]
    comp_0 --> comp_1
    comp_0 --> comp_2
    class comp_0 success
    class comp_1 success
    class comp_2 success
```

### Timeline

Shows execution order:

```rust
let config = ChartConfig::new()
    .with_chart_type(ChartType::Timeline);

let generator = MermaidGenerator::new(config);
let diagram = generator.generate_diagram(tracker).unwrap();
```

Output:
```mermaid
timeline
    title Component Execution Timeline
    transform : 100ms
    extract : 50ms
    data_pipeline : 150ms
```

### Gantt Chart

Shows component durations and overlaps:

```rust
let config = ChartConfig::new()
    .with_chart_type(ChartType::Gantt);

let generator = MermaidGenerator::new(config);
let diagram = generator.generate_diagram(tracker).unwrap();
```

Output:
```mermaid
gantt
    title Component Execution Gantt Chart
    dateFormat x
    axisFormat %L
    data_pipeline  : 0, 150
    extract extract : 0, 50
    transform transform : 50, 150
```

## Chart Configuration

### Direction (Flowcharts)

```rust
use telelog::{ChartConfig, Direction};

let config = ChartConfig::new()
    .with_direction(Direction::TopDown)     // TB (default)
    .with_direction(Direction::BottomUp)    // BT
    .with_direction(Direction::LeftRight)   // LR
    .with_direction(Direction::RightLeft);  // RL
```

### Show Timing

```rust
let config = ChartConfig::new()
    .with_timing(true);  // Include duration in nodes
```

### Show Memory

```rust
let config = ChartConfig::new()
    .with_memory(true);  // Include memory usage (requires system-monitor)
```

### Show Metadata

```rust
let config = ChartConfig::new()
    .with_metadata(true);  // Include custom metadata in nodes
```

## Complete Example

### Rust

```rust
use telelog::{Logger, MermaidGenerator, ChartConfig, ChartType, Direction};

let logger = Logger::new("my_app");

// Track nested components
{
    let _app = logger.track_component("application");
    
    {
        let _auth = logger.track_component("authentication");
        authenticate_user();
    }
    
    {
        let _api = logger.track_component("api_call");
        call_external_api();
    }
    
    {
        let _db = logger.track_component("database");
        query_database();
    }
}

// Generate flowchart with timing
let tracker = logger.get_component_tracker();
let config = ChartConfig::new()
    .with_chart_type(ChartType::Flowchart)
    .with_direction(Direction::TopDown)
    .with_timing(true)
    .with_memory(false);

let generator = MermaidGenerator::new(config);
let diagram = generator.generate_diagram(tracker).unwrap();

// Save to file
std::fs::write("flowchart.mmd", diagram).unwrap();

// Or save using generator
generator.save_mmd(tracker, Path::new("flowchart")).unwrap();
```

### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

# Track nested components
with logger.track_component("application"):
    with logger.track_component("authentication"):
        authenticate_user()
    
    with logger.track_component("api_call"):
        call_external_api()
    
    with logger.track_component("database"):
        query_database()

# Generate all chart types
flowchart = logger.generate_visualization("flowchart")
timeline = logger.generate_visualization("timeline")
gantt = logger.generate_visualization("gantt")

# Save to files
with open("flowchart.mmd", "w") as f:
    f.write(flowchart)

with open("timeline.mmd", "w") as f:
    f.write(timeline)

with open("gantt.mmd", "w") as f:
    f.write(gantt)
```

## Viewing Diagrams

### Option 1: Mermaid Live Editor

1. Copy the generated diagram
2. Go to [mermaid.live](https://mermaid.live/)
3. Paste and view

### Option 2: VS Code Extension

1. Install "Mermaid Preview" extension
2. Open `.mmd` file
3. Use preview command

### Option 3: GitHub/GitLab

Embed in markdown:

````markdown
```mermaid
flowchart TB
    comp_0["application"]
    comp_1["authentication"]
    comp_2["api_call"]
    comp_0 --> comp_1
    comp_0 --> comp_2
```
````

## Auto-Generate Visualization

Use performance analysis config for automatic visualization:

```rust
use telelog::{Logger, Config};

let config = Config::performance_analysis("./charts");
let logger = Logger::with_config("my_app", config);

// Components are automatically tracked and visualized
{
    let _comp = logger.track_component("operation");
    do_work();
}

// Charts are auto-generated to ./charts/ directory
```

## Component Status Colors

Flowcharts use colors to indicate component status:

- **Green** - Success
- **Red** - Failed
- **Yellow** - Running
- **Gray** - Cancelled

```rust
let component = logger.track_component("operation");

if let Err(e) = risky_operation() {
    component.complete_failure(&e.to_string());  // Node will be red
    return;
}
// Node will be green on success
```

## Advanced Patterns

### Conditional Visualization

```rust
use telelog::{Logger, Config};

let config = Config::new()
    .with_component_tracking(true);

let logger = Logger::with_config("my_app", config);

// Track components
track_operations(&logger);

// Generate visualization only if needed
if std::env::var("GENERATE_VIZ").is_ok() {
    let tracker = logger.get_component_tracker();
    let config = ChartConfig::new().with_chart_type(ChartType::Flowchart);
    let generator = MermaidGenerator::new(config);
    let diagram = generator.generate_diagram(tracker).unwrap();
    std::fs::write("diagram.mmd", diagram).unwrap();
}
```

### Multiple Visualizations

```rust
let tracker = logger.get_component_tracker();

// Generate flowchart
let flowchart_config = ChartConfig::new()
    .with_chart_type(ChartType::Flowchart)
    .with_timing(true);
let flowchart = MermaidGenerator::new(flowchart_config)
    .generate_diagram(tracker).unwrap();

// Generate timeline
let timeline_config = ChartConfig::new()
    .with_chart_type(ChartType::Timeline);
let timeline = MermaidGenerator::new(timeline_config)
    .generate_diagram(tracker).unwrap();

// Generate gantt
let gantt_config = ChartConfig::new()
    .with_chart_type(ChartType::Gantt);
let gantt = MermaidGenerator::new(gantt_config)
    .generate_diagram(tracker).unwrap();
```

## Use Cases

### 1. Architecture Documentation

Generate flowcharts to document your application architecture:

```rust
// Track your application's components
{
    let _app = logger.track_component("MyApplication");
    {
        let _web = logger.track_component("WebServer");
        let _api = logger.track_component("APILayer");
        let _db = logger.track_component("Database");
    }
}

// Generate architecture diagram
let diagram = generate_flowchart(logger.get_component_tracker());
// Include in your documentation
```

### 2. Performance Analysis

Use Gantt charts to identify bottlenecks:

```rust
// Track operations with timing
{
    let _req = logger.track_component("request");
    {
        let _db = logger.track_component("db_query");
        slow_query();  // 500ms
    }
    {
        let _cache = logger.track_component("cache_update");
        quick_cache();  // 10ms
    }
}

// Gantt chart shows db_query is the bottleneck
```

### 3. Debugging Complex Flows

Use timelines to understand execution order:

```rust
// Track async operations
{
    let _batch = logger.track_component("batch_process");
    for i in 0..10 {
        let _item = logger.track_component(&format!("item_{}", i));
        process_item(i).await;
    }
}

// Timeline shows the order of execution
```

## Best Practices

### 1. Meaningful Component Names

```rust
// Good
logger.track_component("user_authentication");
logger.track_component("payment_processing");

// Avoid
logger.track_component("comp1");
logger.track_component("process");
```

### 2. Logical Grouping

```rust
{
    let _service = logger.track_component("payment_service");
    {
        let _validate = logger.track_component("validate_payment");
        let _process = logger.track_component("process_payment");
        let _notify = logger.track_component("send_notification");
    }
}
```

### 3. Include Timing for Performance

```rust
let config = ChartConfig::new()
    .with_timing(true)  // Always helpful for analysis
    .with_memory(true);  // If tracking memory
```

## Next Steps

- [Component Tracking](Component-Tracking) - Learn more about tracking
- [System Monitoring](System-Monitoring) - Add resource metrics
- [Configuration Guide](Configuration-Guide) - Auto-visualization setup
