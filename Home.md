<img width="500" height="500" alt="mascot" src="https://github.com/user-attachments/assets/82fae3d2-9129-4a73-b196-baf43e77fff8" />

**High-performance structured logging library with component tracking and visualization**

Telelog is a Rust-first logging library that combines structured logging, performance profiling, and architectural visualization. Built in Rust with Python bindings.

## Documentation

### Getting Started
- [Getting Started - Rust](Getting-Started-Rust)
- [Getting Started - Python](Getting-Started-Python)

### Core Features
- [Log Levels and Structured Logging](Log-Levels-and-Structured-Logging)
- [Context Management](Context-Management)
- [Output Destinations](Output-Destinations)

### Advanced Features
- [Performance Profiling](Performance-Profiling)
- [Component Tracking](Component-Tracking)
- [System Monitoring](System-Monitoring)
- [Mermaid Visualization](Mermaid-Visualization)

### Configuration & Customization
- [Configuration Guide](Configuration-Guide)
- [Custom Output Destinations](Custom-Output-Destinations)

### Practical Guides
- [Cookbook and Recipes](Cookbook-and-Recipes)
- [Framework Integration](Framework-Integration)
- [Migration Guide](Migration-Guide)

### Reference
- [Rust API Reference](Rust-API-Reference)
- [Python API Reference](Python-API-Reference)
- [Feature Matrix](Feature-Matrix)

### Support
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

## Quick Start

### Rust
```rust
use telelog::Logger;

let logger = Logger::new("my_app");
logger.info("Hello, Telelog!");
```

### Python
```python
import telelog as tl

logger = tl.Logger("my_app")
logger.info("Hello, Telelog!")
```

## Key Features

* Structured Logging - JSON-first with rich metadata
* Performance Profiling - Automatic operation timing
* Component Tracking - Track architectural components
* Visualization - Generate Mermaid diagrams (flowcharts, timelines, Gantt)
* Cross-Language - Native Rust with Python bindings

## Links

* [GitHub Repository](https://github.com/vedant-asati03/telelog)

* [Issue Tracker](https://github.com/Vedant-Asati03/Telelog/issues)

* [Examples](https://github.com/Vedant-Asati03/Telelog/tree/main/examples)