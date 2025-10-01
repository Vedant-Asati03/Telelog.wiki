# Context Management

Context management allows you to add persistent key-value metadata that appears in all subsequent log messages. This is particularly useful for tracking requests, users, or sessions across multiple log statements.

## Basic Usage

### Adding Context

#### Rust

```rust
use telelog::Logger;

let logger = Logger::new("my_app");

logger.add_context("user_id", "12345");
logger.add_context("session_id", "abcdef");

logger.info("User logged in");      // Includes user_id and session_id
logger.info("Profile page viewed"); // Includes user_id and session_id
```

#### Python

```python
import telelog as tl

logger = tl.Logger("my_app")

logger.add_context("user_id", "12345")
logger.add_context("session_id", "abcdef")

logger.info("User logged in")      # Includes user_id and session_id
logger.info("Profile page viewed") # Includes user_id and session_id
```

### Removing Context

#### Rust

```rust
logger.remove_context("session_id");
logger.info("After logout");  // Only includes user_id
```

#### Python

```python
logger.remove_context("session_id")
logger.info("After logout")  # Only includes user_id
```

### Clearing All Context

#### Rust

```rust
logger.clear_context();
logger.info("Fresh start");  // No context
```

#### Python

```python
logger.clear_context()
logger.info("Fresh start")  # No context
```

## Use Cases

### 1. Request Tracking

#### Rust

```rust
fn handle_request(logger: &Logger, request_id: &str) {
    logger.add_context("request_id", request_id);
    logger.add_context("method", "GET");
    logger.add_context("path", "/api/users");
    
    logger.info("Processing request");
    process_business_logic(logger);
    logger.info("Request complete");
    
    logger.clear_context();
}

fn process_business_logic(logger: &Logger) {
    logger.info("Querying database");  // Includes request context
    logger.info("Sending response");    // Includes request context
}
```

#### Python

```python
def handle_request(logger, request_id):
    logger.add_context("request_id", request_id)
    logger.add_context("method", "GET")
    logger.add_context("path", "/api/users")
    
    logger.info("Processing request")
    process_business_logic(logger)
    logger.info("Request complete")
    
    logger.clear_context()

def process_business_logic(logger):
    logger.info("Querying database")  # Includes request context
    logger.info("Sending response")    # Includes request context
```

### 2. User Session Tracking

#### Rust

```rust
fn on_user_login(logger: &Logger, user_id: &str, session_id: &str) {
    logger.add_context("user_id", user_id);
    logger.add_context("session_id", session_id);
    logger.info("User session started");
}

fn on_user_logout(logger: &Logger) {
    logger.info("User session ended");
    logger.clear_context();
}
```

#### Python

```python
def on_user_login(logger, user_id, session_id):
    logger.add_context("user_id", user_id)
    logger.add_context("session_id", session_id)
    logger.info("User session started")

def on_user_logout(logger):
    logger.info("User session ended")
    logger.clear_context()
```

### 3. Multi-tenant Applications

#### Rust

```rust
fn process_tenant_request(logger: &Logger, tenant_id: &str) {
    logger.add_context("tenant_id", tenant_id);
    logger.add_context("environment", "production");
    
    logger.info("Processing tenant request");
    // All subsequent logs include tenant_id
    
    logger.clear_context();
}
```

#### Python

```python
def process_tenant_request(logger, tenant_id):
    logger.add_context("tenant_id", tenant_id)
    logger.add_context("environment", "production")
    
    logger.info("Processing tenant request")
    # All subsequent logs include tenant_id
    
    logger.clear_context()
```

## Advanced Patterns

### Context Scoping with RAII (Rust)

```rust
use telelog::Logger;

fn process_with_context(logger: &Logger) {
    logger.add_context("task_id", "task_123");
    
    // Process work...
    logger.info("Task started");
    
    // Context automatically available
    do_work(logger);
    
    logger.remove_context("task_id");
}

fn do_work(logger: &Logger) {
    // This log includes task_id from parent scope
    logger.info("Doing work");
}
```

### Context Managers (Python)

```python
from contextlib import contextmanager

@contextmanager
def request_context(logger, request_id):
    logger.add_context("request_id", request_id)
    try:
        yield
    finally:
        logger.remove_context("request_id")

# Usage
with request_context(logger, "req_12345"):
    logger.info("Inside context")  # Includes request_id
# Automatically cleaned up
```

### Nested Context

#### Rust

```rust
fn outer_function(logger: &Logger) {
    logger.add_context("operation", "batch_process");
    logger.info("Starting batch");
    
    for i in 0..5 {
        inner_function(logger, i);
    }
    
    logger.remove_context("operation");
}

fn inner_function(logger: &Logger, item: i32) {
    logger.add_context("item_id", &item.to_string());
    logger.info("Processing item");  // Includes both operation and item_id
    logger.remove_context("item_id");
}
```

#### Python

```python
def outer_function(logger):
    logger.add_context("operation", "batch_process")
    logger.info("Starting batch")
    
    for i in range(5):
        inner_function(logger, i)
    
    logger.remove_context("operation")

def inner_function(logger, item):
    logger.add_context("item_id", str(item))
    logger.info("Processing item")  # Includes both operation and item_id
    logger.remove_context("item_id")
```

## Best Practices

### 1. Clean Up Context

Always remove or clear context when it's no longer relevant:

```rust
// Good
logger.add_context("request_id", "123");
process_request();
logger.clear_context();

// Avoid - context leaks into unrelated logs
logger.add_context("request_id", "123");
process_request();
// Missing cleanup!
```

### 2. Use Descriptive Keys

```rust
// Good
logger.add_context("user_id", "12345");
logger.add_context("session_id", "abcdef");

// Avoid - vague keys
logger.add_context("id", "12345");
logger.add_context("token", "abcdef");
```

### 3. Consistent Naming

```rust
// Good - consistent snake_case
logger.add_context("user_id", "123");
logger.add_context("session_id", "abc");

// Avoid - mixed styles
logger.add_context("user_id", "123");
logger.add_context("sessionId", "abc");  // camelCase
```

### 4. Context vs. Structured Data

Use context for data that persists across multiple logs:

```rust
// Context - persists
logger.add_context("user_id", "12345");
logger.info("Action 1");
logger.info("Action 2");

// Structured data - one-time
logger.info_with("Specific event", &[("event_data", "value")]);
```

## Thread Safety

Context is thread-safe and can be used across multiple threads:

#### Rust

```rust
use std::thread;

let logger = Logger::new("my_app");
logger.add_context("app_version", "1.0.0");

let logger_clone = logger.clone();
thread::spawn(move || {
    logger_clone.info("From thread");  // Includes app_version
});
```

#### Python

```python
import threading

logger = tl.Logger("my_app")
logger.add_context("app_version", "1.0.0")

def worker():
    logger.info("From thread")  # Includes app_version

thread = threading.Thread(target=worker)
thread.start()
```

## Next Steps

- [Log Levels and Structured Logging](Log-Levels-and-Structured-Logging) - Basic logging
- [Output Destinations](Output-Destinations) - Configure log outputs
- [Performance Profiling](Performance-Profiling) - Add timing information
