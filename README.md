# SCMS - Full-Stack Application with MVC Architecture

A modern full-stack application built with FastAPI (Python) backend and React + TypeScript frontend, following a structured MVC architecture pattern.

## 🏗️ Architecture Overview

This project follows a clean MVC (Model-View-Controller) architecture:

- **Backend**: FastAPI with SQLAlchemy ORM
  - **Models**: Database models (SQLAlchemy)
  - **Controllers**: Business logic layer
  - **Views**: API routes (FastAPI endpoints)
  - **Schemas**: Pydantic validation schemas

- **Frontend**: React 18 + TypeScript + Vite
  - **Services**: API communication layer
  - **Components**: Reusable UI components
  - **Pages**: Route-level components

## 🚀 Tech Stack

### Backend
- **Framework**: FastAPI 0.104.1
- **ORM**: SQLAlchemy 2.0.23
- **Migrations**: Alembic 1.12.1
- **Validation**: Pydantic 2.5.0
- **Database**: SQLite (default), MySQL, PostgreSQL supported
- **Security**: Passlib (bcrypt), python-jose (JWT)

### Frontend
- **Framework**: React 18.2.0
- **Language**: TypeScript 5.2.2
- **Build Tool**: Vite 5.0.8
- **Routing**: React Router 6.20.0
- **HTTP Client**: Axios 1.6.2
- **UI**: shadcn/ui components with Tailwind CSS 3.3.6

## 📁 Project Structure

```
scms/
├── backend/
│   ├── app/
│   │   ├── models/          # SQLAlchemy models
│   │   ├── controllers/     # Business logic
│   │   ├── views/          # API routes
│   │   ├── schemas/        # Pydantic schemas
│   │   └── utils/          # Utilities
│   ├── migrations/         # Alembic migrations
│   ├── requirements.txt
│   └── alembic.ini
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   │   ├── ui/        # shadcn/ui components
│   │   │   └── layout/   # Layout components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API services
│   │   ├── hooks/         # Custom hooks
│   │   └── lib/           # Utilities
│   ├── package.json
│   └── vite.config.ts
└── docs/                  # Documentation
```

## 🛠️ Setup Instructions

### Prerequisites

- Python 3.9+
- Node.js 18+
- npm or yarn

### Backend Setup

1. **Navigate to backend directory**:
   ```bash
   cd backend
   ```

2. **Create virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   ```bash
   cp env.example .env
   # Edit .env with your database URL and settings
   ```

5. **Run database migrations**:
   ```bash
   alembic upgrade head
   ```

6. **Start the server**:
   ```bash
   uvicorn app.main:app --reload
   ```

   The API will be available at `http://localhost:8000`
   API documentation: `http://localhost:8000/docs`

### Frontend Setup

1. **Navigate to frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start development server**:
   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:5173`

## 🔧 Configuration

### Database Configuration

The application supports multiple databases:

- **SQLite** (default): `sqlite:///./app.db`
- **MySQL**: `mysql+mysqlconnector://user:password@localhost/dbname`
- **PostgreSQL**: `postgresql://user:password@localhost/dbname`

Update the `DATABASE_URL` in `.env` file.

### CORS Configuration

CORS is configured to allow requests from:
- `http://localhost:5173` (Vite dev server)
- `http://localhost:3000` (Alternative dev server)

Update `CORS_ORIGINS_STR` in `.env` for production.

## 📖 Development

### Running Migrations

```bash
# Create a new migration
alembic revision --autogenerate -m "Description"

# Apply migrations
alembic upgrade head

# Rollback migration
alembic downgrade -1
```

### TypeScript Path Aliases

The frontend uses `@/` as an alias for `src/`:

```typescript
import { Button } from '@/components/ui/button'
import api from '@/lib/api'
```
