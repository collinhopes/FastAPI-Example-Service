# FastAPI Example Service

A lightweight FastAPI web service designed for deployment on Render. This application provides simple REST endpoints with async support and automatic API documentation.

## Project Structure

```
.
├── main.py           # FastAPI application with routes
├── requirements.txt  # Python dependencies
├── render.yaml       # Render deployment configuration
└── README.md         # This file
```

## Features

- **Fast & Async**: Built with FastAPI and async functions for high concurrency
- **Auto Documentation**: OpenAPI/Swagger UI available at `/docs`
- **Type Safe**: Full type hints for all parameters and returns
- **Production Ready**: Configured for Render deployment

## Getting Started

### Prerequisites

- Python 3.7+
- pip

### Local Development

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the development server**:
   ```bash
   uvicorn main:app --reload
   ```

3. **Access the service**:
   - API: `http://localhost:8000`
   - Documentation: `http://localhost:8000/docs` (Swagger UI)
   - ReDoc: `http://localhost:8000/redoc`

## API Endpoints

### GET /
Health check endpoint.

**Response**:
```json
{
  "message": "Hello World"
}
```

### GET /items/{item_id}
Retrieve an item by ID with optional query parameter.

**Parameters**:
- `item_id` (path, required): Integer ID of the item
- `q` (query, optional): Search query string

**Response**:
```json
{
  "item_id": 1,
  "q": "search term"
}
```

**Example**:
```bash
curl "http://localhost:8000/items/42?q=example"
```

## Deployment

This project is configured for deployment on [Render](https://render.com).

### Deploy to Render

1. Push your code to a Git repository (GitHub, GitLab, or Bitbucket)
2. Connect your repository to Render
3. Render will automatically:
   - Install dependencies from `requirements.txt`
   - Start the server using the command in `render.yaml`

The application will be accessible at your Render service URL.

### Environment Variables

- `PORT`: Automatically provided by Render (default: 8000)

## Dependencies

- **fastapi[all]**: FastAPI framework with all optional dependencies (includes uvicorn, pydantic, etc.)

## Development Patterns

### Adding New Routes

```python
@app.get("/your-endpoint")
async def your_endpoint(param: str):
    return {"result": param}
```

### Query Parameters

```python
@app.get("/search")
async def search(q: str, limit: int = 10):
    return {"query": q, "limit": limit}
```

### Request Body (POST)

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float

@app.post("/items")
async def create_item(item: Item):
    return item
```

## Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Uvicorn Documentation](https://www.uvicorn.org/)
- [Render Documentation](https://render.com/docs)

## License

This project is open source and available under the MIT License.
