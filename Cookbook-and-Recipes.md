# Cookbook and Recipes

Common patterns and best practices for using Telelog in real-world applications.

## Web Applications

### Request Tracing

Track HTTP requests with unique IDs:

#### Rust (Axum)

```rust
use axum::{
    extract::Request,
    middleware::{self, Next},
    response::Response,
};
use telelog::Logger;
use uuid::Uuid;

async fn logging_middleware(
    request: Request,
    next: Next,
) -> Response {
    let logger = Logger::new("web");
    let request_id = Uuid::new_v4().to_string();
    
    logger.add_context("request_id", &request_id);
    logger.add_context("method", request.method().as_str());
    logger.add_context("path", request.uri().path());
    
    let _timer = logger.profile("http_request");
    logger.info("Request started");
    
    let response = next.run(request).await;
    
    logger.add_context("status", &response.status().as_u16().to_string());
    logger.info("Request completed");
    logger.clear_context();
    
    response
}
```

#### Python (FastAPI)

```python
from fastapi import FastAPI, Request
import telelog as tl
import uuid

app = FastAPI()
logger = tl.Logger("web")

@app.middleware("http")
async def logging_middleware(request: Request, call_next):
    request_id = str(uuid.uuid4())
    
    logger.add_context("request_id", request_id)
    logger.add_context("method", request.method)
    logger.add_context("path", request.url.path)
    
    logger.info("Request started")
    
    with logger.profile("http_request"):
        response = await call_next(request)
    
    logger.add_context("status", str(response.status_code))
    logger.info("Request completed")
    logger.clear_context()
    
    return response
```

## Database Operations

### Query Logging with Timing

```rust
use telelog::Logger;
use sqlx::{PgPool, Row};

async fn execute_query(logger: &Logger, pool: &PgPool, query: &str) -> Result<Vec<Row>, sqlx::Error> {
    let _timer = logger.profile("database_query");
    logger.add_context("query", query);
    
    let result = sqlx::query(query)
        .fetch_all(pool)
        .await?;
    
    logger.info_with("Query executed", &[
        ("rows_returned", &result.len().to_string()),
    ]);
    
    logger.remove_context("query");
    Ok(result)
}
```

### Connection Pool Monitoring

```rust
fn log_pool_stats(logger: &Logger, pool: &PgPool) {
    logger.info_with("Pool stats", &[
        ("active", &pool.size().to_string()),
        ("idle", &pool.num_idle().to_string()),
    ]);
}
```

## Microservices

### Service-to-Service Tracing

```rust
use telelog::Logger;
use reqwest::Client;

async fn call_service(logger: &Logger, client: &Client, url: &str) -> Result<String, reqwest::Error> {
    let _component = logger.track_component("external_service_call");
    
    logger.add_context("service_url", url);
    
    let _timer = logger.profile("http_request");
    let response = client.get(url).send().await?;
    
    logger.add_context("status", &response.status().as_u16().to_string());
    
    if !response.status().is_success() {
        logger.error_with("Service call failed", &[
            ("status", &response.status().to_string()),
        ]);
    } else {
        logger.info("Service call successful");
    }
    
    logger.remove_context("service_url");
    logger.remove_context("status");
    
    response.text().await
}
```

## Background Jobs

### Job Processing with Progress

```rust
use telelog::Logger;

async fn process_batch_job(logger: &Logger, items: Vec<Item>) {
    let _job = logger.track_component("batch_job");
    let total = items.len();
    
    logger.add_context("job_id", "batch_001");
    logger.add_context("total_items", &total.to_string());
    
    logger.info("Job started");
    
    for (index, item) in items.iter().enumerate() {
        let _item = logger.track_component(&format!("item_{}", index));
        
        match process_item(item).await {
            Ok(_) => {
                logger.info_with("Item processed", &[
                    ("item_id", &item.id),
                    ("progress", &format!("{}/{}", index + 1, total)),
                ]);
            }
            Err(e) => {
                logger.error_with("Item failed", &[
                    ("item_id", &item.id),
                    ("error", &e.to_string()),
                ]);
            }
        }
    }
    
    logger.info("Job completed");
    logger.clear_context();
}
```

## Error Handling

### Structured Error Logging

```rust
use telelog::Logger;

fn handle_error(logger: &Logger, error: &anyhow::Error) {
    logger.error_with("Operation failed", &[
        ("error", &error.to_string()),
        ("error_type", &format!("{:?}", error)),
        ("backtrace", &format!("{:?}", error.backtrace())),
    ]);
}

// Usage
match risky_operation() {
    Ok(result) => logger.info("Operation successful"),
    Err(e) => handle_error(&logger, &e),
}
```

### Retry Logic with Logging

```rust
use telelog::Logger;

async fn retry_with_backoff<F, T, E>(
    logger: &Logger,
    operation: &str,
    mut f: F,
    max_retries: u32,
) -> Result<T, E>
where
    F: FnMut() -> Result<T, E>,
    E: std::fmt::Display,
{
    let _component = logger.track_component(operation);
    
    for attempt in 0..max_retries {
        match f() {
            Ok(result) => {
                if attempt > 0 {
                    logger.info_with("Operation succeeded after retry", &[
                        ("attempts", &(attempt + 1).to_string()),
                    ]);
                }
                return Ok(result);
            }
            Err(e) => {
                logger.warning_with("Operation failed, retrying", &[
                    ("attempt", &(attempt + 1).to_string()),
                    ("max_retries", &max_retries.to_string()),
                    ("error", &e.to_string()),
                ]);
                
                if attempt == max_retries - 1 {
                    logger.error("Max retries exceeded");
                    return Err(e);
                }
                
                tokio::time::sleep(tokio::time::Duration::from_secs(2_u64.pow(attempt))).await;
            }
        }
    }
    
    unreachable!()
}
```

## Authentication & Authorization

### Login Tracking

```rust
use telelog::Logger;

fn log_login_attempt(logger: &Logger, username: &str, success: bool, ip: &str) {
    let level = if success { "info" } else { "warning" };
    let message = if success { "Login successful" } else { "Login failed" };
    
    if success {
        logger.info_with(message, &[
            ("username", username),
            ("ip_address", ip),
            ("event", "login_success"),
        ]);
    } else {
        logger.warning_with(message, &[
            ("username", username),
            ("ip_address", ip),
            ("event", "login_failure"),
        ]);
    }
}
```

### Permission Checks

```rust
fn log_permission_check(logger: &Logger, user: &str, resource: &str, action: &str, granted: bool) {
    logger.info_with("Permission check", &[
        ("user", user),
        ("resource", resource),
        ("action", action),
        ("granted", &granted.to_string()),
    ]);
}
```

## Caching

### Cache Hit/Miss Tracking

```rust
use telelog::Logger;

async fn get_from_cache_or_db<T>(
    logger: &Logger,
    cache: &Cache,
    key: &str,
    db_fetch: impl FnOnce() -> T,
) -> T {
    match cache.get(key) {
        Some(value) => {
            logger.debug_with("Cache hit", &[
                ("key", key),
                ("cache_strategy", "read_through"),
            ]);
            value
        }
        None => {
            logger.debug_with("Cache miss", &[
                ("key", key),
            ]);
            
            let _timer = logger.profile("db_fetch");
            let value = db_fetch();
            
            cache.set(key, value.clone());
            logger.debug_with("Cache updated", &[("key", key)]);
            
            value
        }
    }
}
```

## Performance Monitoring

### Slow Query Detection

```rust
use telelog::Logger;
use std::time::{Duration, Instant};

async fn execute_with_threshold(
    logger: &Logger,
    query: &str,
    threshold: Duration,
) -> Result<Vec<Row>, sqlx::Error> {
    let start = Instant::now();
    let result = execute_query(query).await?;
    let elapsed = start.elapsed();
    
    if elapsed > threshold {
        logger.warning_with("Slow query detected", &[
            ("query", query),
            ("duration_ms", &elapsed.as_millis().to_string()),
            ("threshold_ms", &threshold.as_millis().to_string()),
        ]);
    }
    
    Ok(result)
}
```

### Resource Usage Alerts

```rust
fn check_memory_threshold(logger: &Logger) {
    let monitor = logger.system_monitor();
    let mut m = monitor.write();
    m.refresh();
    
    let memory_usage = m.memory_usage();
    
    if memory_usage > 90.0 {
        logger.critical_with("High memory usage", &[
            ("memory_percent", &memory_usage.to_string()),
        ]);
    } else if memory_usage > 75.0 {
        logger.warning_with("Elevated memory usage", &[
            ("memory_percent", &memory_usage.to_string()),
        ]);
    }
}
```

## Testing

### Test Execution Logging

```rust
#[cfg(test)]
mod tests {
    use telelog::Logger;
    
    #[test]
    fn test_with_logging() {
        let logger = Logger::new("test");
        
        logger.info("Test started: test_with_logging");
        
        let _timer = logger.profile("test_execution");
        
        // Your test code
        assert_eq!(2 + 2, 4);
        
        logger.info("Test passed");
    }
}
```

## Data Processing Pipelines

### ETL Pipeline Tracking

```rust
use telelog::Logger;

async fn etl_pipeline(logger: &Logger) {
    let _pipeline = logger.track_component("etl_pipeline");
    
    // Extract
    {
        let _extract = logger.track_component("extract");
        logger.info("Extracting data from source");
        let data = extract_data().await;
        logger.info_with("Extraction complete", &[
            ("records", &data.len().to_string()),
        ]);
    }
    
    // Transform
    {
        let _transform = logger.track_component("transform");
        logger.info("Transforming data");
        let transformed = transform_data(data);
        logger.info_with("Transformation complete", &[
            ("records", &transformed.len().to_string()),
        ]);
    }
    
    // Load
    {
        let _load = logger.track_component("load");
        logger.info("Loading data to destination");
        load_data(transformed).await;
        logger.info("Load complete");
    }
    
    // Generate visualization
    let tracker = logger.get_component_tracker();
    let config = ChartConfig::new()
        .with_chart_type(ChartType::Gantt)
        .with_timing(true);
    let generator = MermaidGenerator::new(config);
    if let Ok(diagram) = generator.generate_diagram(tracker) {
        std::fs::write("pipeline.mmd", diagram).unwrap();
    }
}
```

## Configuration Management

### Environment-Based Logging

```rust
use telelog::{Logger, Config, LogLevel};

fn create_logger() -> Logger {
    let env = std::env::var("ENVIRONMENT").unwrap_or_else(|_| "development".to_string());
    
    let config = match env.as_str() {
        "production" => Config::production("/var/log/app/app.log"),
        "staging" => Config::new()
            .with_min_level(LogLevel::Info)
            .with_file_output("staging.log")
            .with_console_output(true),
        _ => Config::development(),
    };
    
    Logger::with_config("my_app", config)
}
```

## Next Steps

- [Framework Integration](Framework-Integration) - Framework-specific examples
- [Migration Guide](Migration-Guide) - Migrate from other logging libraries
- [Troubleshooting](Troubleshooting) - Common issues and solutions
