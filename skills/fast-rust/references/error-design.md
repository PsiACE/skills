---
urls:
  - https://fast.github.io/blog/stop-forwarding-errors-start-designing-them/
---

# Error Design

## Guidance

- Define error semantics, visibility, and layers before choosing where to use `?`; map errors at module boundaries instead of forwarding internal dependency errors upward.
- Design for two audiences: flat, actionable kinds based on caller action (retry, not found, invalid input) for machines, and low-friction, consistent diagnostic context for humans.
- Treat public error enums as compatibility contracts; avoid frequent breaking changes and test critical failure paths.

## Anti-Pattern

Origin-based enums that mirror dependencies and forward without context:

```rust
#[derive(Debug, thiserror::Error)]
pub enum ServiceError {
    #[error("db error: {0}")]
    Db(#[from] sqlx::Error),
    #[error("http error: {0}")]
    Http(#[from] reqwest::Error),
}

pub fn handle(req: Request) -> Result<Response, ServiceError> {
    let user = db_get(req.user_id)?;
    let data = fetch_api(user.api_key)?;
    Ok(render(data)?)
}
```

## Positive Pattern

Actionable error kinds with boundary context:

```rust
#[derive(Debug, Clone, Copy)]
pub enum ErrorKind {
    NotFound,
    RateLimited,
    InvalidInput,
    Temporary,
}

#[derive(Debug)]
pub struct AppError {
    kind: ErrorKind,
    message: String,
}

impl AppError {
    pub fn new(kind: ErrorKind, message: impl Into<String>) -> Self {
        Self { kind, message: message.into() }
    }
}

pub fn fetch_user(id: &str) -> Result<User, AppError> {
    let raw = call_upstream(id)
        .map_err(|_| AppError::new(ErrorKind::Temporary, format!("fetch_user {id}")))?;
    parse_user(&raw)
        .map_err(|_| AppError::new(ErrorKind::NotFound, format!("user {id}")))
}
```
