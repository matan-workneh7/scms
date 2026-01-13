# Quick Setup Guide

## Prerequisites

- Python 3.9+
- Node.js 18+
- npm or yarn

## Backend Setup (5 minutes)

```bash
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment file
cp env.example .env
# Edit .env if needed (default SQLite is fine for development)

# Run migrations (optional - tables are auto-created)
# alembic upgrade head

# Start server
uvicorn app.main:app --reload
# Or use: ./run.sh
```

Backend will run at: `http://localhost:8000`
API Docs: `http://localhost:8000/docs`

## Frontend Setup (3 minutes)

```bash
# Navigate to frontend (in a new terminal)
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend will run at: `http://localhost:5173`

## Verify Installation

1. Open `http://localhost:5173` in your browser
2. You should see the home page
3. Check `http://localhost:8000/docs` for API documentation

## Next Steps

- Read the main [README.md](README.md) for detailed documentation
- See [backend/README.md](backend/README.md) for backend details
- See [frontend/README.md](frontend/README.md) for frontend details

## Troubleshooting

### Backend Issues

- **Port 8000 already in use**: Change port in `uvicorn` command: `--port 8001`
- **Module not found**: Ensure virtual environment is activated
- **Database errors**: Check `.env` file and database URL

### Frontend Issues

- **Port 5173 already in use**: Vite will automatically use next available port
- **API connection errors**: Ensure backend is running on port 8000
- **TypeScript errors**: Run `npm run build` to see all errors

## Development Workflow

1. Start backend: `cd backend && uvicorn app.main:app --reload`
2. Start frontend: `cd frontend && npm run dev`
3. Make changes - both servers support hot reload
4. Test in browser at `http://localhost:5173`
