# Framework Integration

Integration guides for popular web frameworks in Rust and Python.

## Rust Frameworks

### Axum

#### Basic Setup

```rust
use axum::{
    Router,
    routing::get,
    extract::State,
    middleware,
};
use telelog::{Logger, Config};
use std::sync::Arc;

#[derive(Clone)]
struct AppState {
    logger: Arc<Logger>,
}

#[tokio::main]
async fn main() {
    let logger = Arc::new(Logger::new("axum_app"));
    let state = AppState { logger: logger.clone() };
    
    let app = Router::new()
        .route("/", get(root))
        .route("/users", get(get_users))
        .layer(middleware::from_fn_with_state(state.clone(), logging_middleware))
        .with_state(state);
    
    logger.info("Server starting on 0.0.0.0:3000");
    
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

async fn logging_middleware(
    State(state): State<AppState>,
    request: axum::extract::Request,
    next: axum::middleware::Next,
) -> axum::response::Response {
    let logger = &state.logger;
    let request_id = uuid::Uuid::new_v4().to_string();
    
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

async fn root(State(state): State<AppState>) -> &'static str {
    state.logger.info("Root endpoint called");
    "Hello, World!"
}

async fn get_users(State(state): State<AppState>) -> &'static str {
    let _component = state.logger.track_component("get_users");
    state.logger.info("Fetching users");
    "Users list"
}
```

### Actix Web

```rust
use actix_web::{web, App, HttpServer, HttpRequest, HttpResponse, middleware};
use telelog::{Logger, Config};
use std::sync::Arc;

struct AppState {
    logger: Arc<Logger>,
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    let logger = Arc::new(Logger::new("actix_app"));
    let logger_clone = logger.clone();
    
    logger.info("Server starting on 127.0.0.1:8080");
    
    HttpServer::new(move || {
        App::new()
            .app_data(web::Data::new(AppState {
                logger: logger_clone.clone(),
            }))
            .wrap(middleware::Logger::default())
            .route("/", web::get().to(index))
            .route("/users", web::get().to(get_users))
    })
    .bind(("127.0.0.1", 8080))?
    .run()
    .await
}

async fn index(data: web::Data<AppState>) -> HttpResponse {
    data.logger.info("Index endpoint called");
    HttpResponse::Ok().body("Hello, World!")
}

async fn get_users(data: web::Data<AppState>) -> HttpResponse {
    let _component = data.logger.track_component("get_users");
    let _timer = data.logger.profile("fetch_users");
    
    data.logger.info("Fetching users");
    
    HttpResponse::Ok().json(vec!["user1", "user2"])
}
```

### Rocket

```rust
use rocket::{State, routes, get};
use telelog::{Logger, Config};
use std::sync::Arc;

#[get("/")]
fn index(logger: &State<Arc<Logger>>) -> &'static str {
    logger.info("Index endpoint called");
    "Hello, World!"
}

#[get("/users")]
fn get_users(logger: &State<Arc<Logger>>) -> &'static str {
    let _component = logger.track_component("get_users");
    logger.info("Fetching users");
    "Users list"
}

#[rocket::main]
async fn main() {
    let logger = Arc::new(Logger::new("rocket_app"));
    
    logger.info("Server starting");
    
    rocket::build()
        .manage(logger)
        .mount("/", routes![index, get_users])
        .launch()
        .await
        .unwrap();
}
```

## Python Frameworks

### Flask

#### Basic Integration

```python
from flask import Flask, request, g
import telelog as tl
import uuid

app = Flask(__name__)
logger = tl.Logger("flask_app")

@app.before_request
def before_request():
    g.request_id = str(uuid.uuid4())
    g.logger = logger
    
    logger.add_context("request_id", g.request_id)
    logger.add_context("method", request.method)
    logger.add_context("path", request.path)
    logger.add_context("ip", request.remote_addr)
    
    logger.info("Request started")

@app.after_request
def after_request(response):
    logger.add_context("status", str(response.status_code))
    logger.info("Request completed")
    logger.clear_context()
    return response

@app.route('/')
def index():
    g.logger.info("Index endpoint called")
    return 'Hello, World!'

@app.route('/users')
def get_users():
    with g.logger.track_component("get_users"):
        with g.logger.profile("fetch_users"):
            g.logger.info("Fetching users")
            # Fetch users logic
            return {'users': ['user1', 'user2']}

if __name__ == '__main__':
    logger.info("Server starting on port 5000")
    app.run(debug=True)
```

### FastAPI

#### Basic Integration

```python
from fastapi import FastAPI, Request
import telelog as tl
import uuid
import time

app = FastAPI()
logger = tl.Logger("fastapi_app")

@app.middleware("http")
async def logging_middleware(request: Request, call_next):
    request_id = str(uuid.uuid4())
    
    logger.add_context("request_id", request_id)
    logger.add_context("method", request.method)
    logger.add_context("path", request.url.path)
    logger.add_context("client", request.client.host)
    
    logger.info("Request started")
    
    with logger.profile("http_request"):
        response = await call_next(request)
    
    logger.add_context("status", str(response.status_code))
    logger.info("Request completed")
    logger.clear_context()
    
    return response

@app.get("/")
async def root():
    logger.info("Root endpoint called")
    return {"message": "Hello World"}

@app.get("/users")
async def get_users():
    with logger.track_component("get_users"):
        with logger.profile("fetch_users"):
            logger.info("Fetching users")
            # Fetch users logic
            return {"users": ["user1", "user2"]}

@app.on_event("startup")
async def startup_event():
    logger.info("Application starting up")

@app.on_event("shutdown")
async def shutdown_event():
    logger.info("Application shutting down")

if __name__ == "__main__":
    import uvicorn
    logger.info("Server starting on port 8000")
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

#### Dependency Injection

```python
from fastapi import FastAPI, Depends
import telelog as tl

app = FastAPI()
logger = tl.Logger("fastapi_app")

def get_logger() -> tl.Logger:
    return logger

@app.get("/users")
async def get_users(logger: tl.Logger = Depends(get_logger)):
    with logger.track_component("get_users"):
        logger.info("Fetching users from endpoint")
        return {"users": []}
```

### Django

#### Middleware

```python
# middleware.py
import telelog as tl
import uuid

logger = tl.Logger("django_app")

class TelelogMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        request_id = str(uuid.uuid4())
        request.telelog_id = request_id
        
        logger.add_context("request_id", request_id)
        logger.add_context("method", request.method)
        logger.add_context("path", request.path)
        logger.add_context("user", str(request.user))
        
        logger.info("Request started")
        
        with logger.profile("django_request"):
            response = self.get_response(request)
        
        logger.add_context("status", str(response.status_code))
        logger.info("Request completed")
        logger.clear_context()
        
        return response

# settings.py
MIDDLEWARE = [
    # ... other middleware
    'your_app.middleware.TelelogMiddleware',
]
```

#### Views

```python
# views.py
from django.http import JsonResponse
import telelog as tl

logger = tl.Logger("django_app")

def get_users(request):
    with logger.track_component("get_users_view"):
        logger.info("Fetching users")
        with logger.profile("database_query"):
            users = User.objects.all()
        
        return JsonResponse({
            'users': list(users.values())
        })
```

### Starlette

```python
from starlette.applications import Starlette
from starlette.routing import Route
from starlette.responses import JSONResponse
from starlette.middleware import Middleware
import telelog as tl
import uuid

logger = tl.Logger("starlette_app")

async def homepage(request):
    logger.info("Homepage accessed")
    return JSONResponse({'hello': 'world'})

async def users(request):
    with logger.track_component("get_users"):
        logger.info("Fetching users")
        return JSONResponse({'users': []})

async def logging_middleware(request, call_next):
    request_id = str(uuid.uuid4())
    logger.add_context("request_id", request_id)
    logger.info("Request started")
    
    response = await call_next(request)
    
    logger.info("Request completed")
    logger.clear_context()
    
    return response

routes = [
    Route('/', homepage),
    Route('/users', users),
]

middleware = [
    Middleware(logging_middleware)
]

app = Starlette(routes=routes, middleware=middleware)

if __name__ == "__main__":
    import uvicorn
    logger.info("Server starting")
    uvicorn.run(app, host='0.0.0.0', port=8000)
```

## Database ORMs

### SQLAlchemy (Python)

```python
from sqlalchemy import event, create_engine
from sqlalchemy.engine import Engine
import telelog as tl

logger = tl.Logger("sqlalchemy_app")

@event.listens_for(Engine, "before_cursor_execute")
def before_cursor_execute(conn, cursor, statement, parameters, context, executemany):
    conn.info.setdefault('query_start_time', []).append(time.time())
    logger.debug(f"Query started: {statement[:100]}")

@event.listens_for(Engine, "after_cursor_execute")
def after_cursor_execute(conn, cursor, statement, parameters, context, executemany):
    total = time.time() - conn.info['query_start_time'].pop()
    logger.info_with("Query executed", {
        "duration_ms": str(int(total * 1000)),
        "statement": statement[:100]
    })

engine = create_engine('postgresql://user:pass@localhost/db')
```

### SQLx (Rust)

```rust
use sqlx::{PgPool, Row};
use telelog::Logger;

async fn query_with_logging(logger: &Logger, pool: &PgPool, sql: &str) -> Result<Vec<Row>, sqlx::Error> {
    let _timer = logger.profile("database_query");
    logger.add_context("sql", sql);
    
    let result = sqlx::query(sql)
        .fetch_all(pool)
        .await?;
    
    logger.info_with("Query executed", &[
        ("rows", &result.len().to_string()),
    ]);
    
    logger.remove_context("sql");
    Ok(result)
}
```

## Message Queues

### Celery (Python)

```python
from celery import Celery
import telelog as tl

app = Celery('tasks', broker='redis://localhost:6379')
logger = tl.Logger("celery_app")

@app.task
def process_task(data):
    task_id = process_task.request.id
    
    logger.add_context("task_id", task_id)
    logger.add_context("task_name", "process_task")
    
    with logger.track_component("celery_task"):
        logger.info("Task started")
        with logger.profile("task_execution"):
            # Task logic
            result = perform_work(data)
        logger.info("Task completed")
    
    logger.clear_context()
    return result
```

## Testing Frameworks

### pytest (Python)

```python
import pytest
import telelog as tl

@pytest.fixture
def logger():
    return tl.Logger("test")

def test_example(logger):
    logger.info("Test started: test_example")
    
    with logger.profile("test_execution"):
        result = 2 + 2
        assert result == 4
    
    logger.info("Test passed")
```

### Rust Test Integration

```rust
#[cfg(test)]
mod tests {
    use telelog::{Logger, Config, LogLevel};
    
    fn test_logger() -> Logger {
        Config::new()
            .with_min_level(LogLevel::Debug)
            .with_console_output(true)
    }
    
    #[test]
    fn test_with_logging() {
        let logger = test_logger();
        logger.info("Test started");
        
        let _timer = logger.profile("test_execution");
        
        // Test code
        assert_eq!(2 + 2, 4);
        
        logger.info("Test passed");
    }
}
```

## Next Steps

- [Cookbook and Recipes](Cookbook-and-Recipes) - More usage patterns
- [Migration Guide](Migration-Guide) - Migrate from other logging libraries
- [Configuration Guide](Configuration-Guide) - Configure for your framework
