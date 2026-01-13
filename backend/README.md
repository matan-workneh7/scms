# Backend Documentation

## Overview

The backend is built with FastAPI following a clean MVC architecture pattern.

## Project Structure

```
backend/
├── app/
│   ├── models/          # SQLAlchemy database models
│   ├── controllers/     # Business logic layer
│   ├── views/          # API routes (FastAPI endpoints)
│   ├── schemas/        # Pydantic validation schemas
│   ├── utils/          # Utility functions
│   ├── config.py       # Application configuration
│   ├── database.py     # Database connection and session
│   └── main.py         # FastAPI application entry point
├── migrations/         # Alembic database migrations
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
├── alembic.ini         # Alembic configuration
└── requirements.txt    # Python dependencies
```

## Architecture Pattern

### MVC Flow

1. **Model** (`models/`): SQLAlchemy ORM models representing database tables
2. **Controller** (`controllers/`): Business logic and data manipulation
3. **View** (`views/`): FastAPI route handlers (API endpoints)
4. **Schema** (`schemas/`): Pydantic models for request/response validation

### Request Flow

```
Client Request
    ↓
View (FastAPI Route)
    ↓
Schema (Pydantic Validation)
    ↓
Controller (Business Logic)
    ↓
Model (Database Operations)
    ↓
Response
```

## Setup

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Environment

Create a `.env` file in the backend directory:

```env
DATABASE_URL=sqlite:///./app.db
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
CORS_ORIGINS_STR=http://localhost:5173,http://localhost:3000
ENVIRONMENT=development
```

### 3. Run Migrations

```bash
# Create initial migration
alembic revision --autogenerate -m "Initial migration"

# Apply migrations
alembic upgrade head
```

### 4. Run Server

```bash
uvicorn app.main:app --reload
```

The API will be available at:
- API: `http://localhost:8000`
- Docs: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Database Configuration

### SQLite (Default)

```env
DATABASE_URL=sqlite:///./app.db
```

### MySQL

```env
DATABASE_URL=mysql+mysqlconnector://user:password@localhost/dbname
```

### PostgreSQL

```env
DATABASE_URL=postgresql://user:password@localhost/dbname
```

## Development

### Creating Migrations

```bash
# Auto-generate migration from model changes
alembic revision --autogenerate -m "Description of changes"

# Create empty migration
alembic revision -m "Description of changes"
```

### Applying Migrations

```bash
# Apply all pending migrations
alembic upgrade head

# Apply specific migration
alembic upgrade <revision>

# Rollback one migration
alembic downgrade -1

# Rollback to specific revision
alembic downgrade <revision>
```

### Adding New Features

1. **Create Model** (`app/models/feature.py`)
   - Define SQLAlchemy model
   - Add relationships if needed

2. **Create Schema** (`app/schemas/feature.py`)
   - Define Pydantic schemas for request/response

3. **Create Controller** (`app/controllers/feature_controller.py`)
   - Implement business logic methods

4. **Create View** (`app/views/feature.py`)
   - Define FastAPI routes
   - Wire up controller methods

5. **Register Router** (`app/main.py`)
   - Import and include the router

6. **Create Migration**
   - Generate Alembic migration for model changes

## Security

- Passwords are hashed using bcrypt
- CORS is configured for frontend origins
- JWT support utilities available in `app/utils/security.py`
- Input validation via Pydantic schemas

## Error Handling

The API returns standard HTTP status codes:
- `200 OK`: Successful GET/PUT request
- `201 Created`: Successful POST request
- `204 No Content`: Successful DELETE request
- `400 Bad Request`: Validation error or business logic error
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server error

Error responses follow this format:
```json
{
  "detail": "Error message"
}
```
