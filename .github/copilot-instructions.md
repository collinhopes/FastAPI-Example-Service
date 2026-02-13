# Copilot Instructions for FastAPI Project

## Project Overview
This is a lightweight FastAPI web service designed for deployment on Render. The application currently provides two simple REST endpoints and uses Python async patterns.

## Architecture & Key Components

### Entry Point
- **[main.py](../main.py)**: Single-file application containing all FastAPI routes
  - `root()`: GET `/` - Health check endpoint
  - `read_item()`: GET `/items/{item_id}` - Item lookup with optional query parameter

### Technology Stack
- **Framework**: FastAPI with async support
- **Server**: Uvicorn (specified in render.yaml start command)
- **Deployment**: Render platform (free tier)
- **Dependencies**: All included in `fastapi[all]` metapackage

## Development Workflows

### Running Locally
```bash
uvicorn main:app --reload
```
This uses the standard Uvicorn dev server with auto-reload. Server listens on `http://localhost:8000`.

### Deployment
Render configuration in [render.yaml](../render.yaml):
- **Build**: `pip install -r requirements.txt`
- **Start**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Requires `$PORT` environment variable (provided by Render)

## Code Patterns & Conventions

### Type Hints
- Use type annotations for parameters and returns (e.g., `item_id: int`, `Optional[str]`)
- Import from `typing` for complex types (Optional, List, Dict)

### Async Functions
- Use `async def` for route handlers to enable concurrent request handling
- `root()` is async; follow this pattern for new endpoints

### Route Definition
- Use FastAPI decorator syntax: `@app.get()`, `@app.post()`, etc.
- Path parameters in braces: `/items/{item_id}`
- Optional query params via function defaults: `q: Optional[str] = None`

### Return Values
- Routes automatically serialize Python dicts to JSON
- FastAPI handles HTTP response codes (200 default)

## Adding New Features

When extending this service:
1. **Add routes**: Use `@app.get()`, `@app.post()` decorators
2. **Use async**: Prefer `async def` for consistency with `root()`
3. **Type everything**: Include parameter and return type hints
4. **Simple structure**: Keep `main.py` as single entry point unless feature set grows significantly

## External Dependencies
- FastAPI handles dependency injection and OpenAPI schema generation automatically
- Auto-generated API docs available at `/docs` (Swagger UI)
