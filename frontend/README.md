# Frontend Documentation

## Overview

The frontend is built with React 18, TypeScript, and Vite, using shadcn/ui components with Tailwind CSS for styling. It follows a clean architecture with services, components, and pages.

## Project Structure

```
frontend/
├── src/
│   ├── components/        # React components
│   │   ├── ui/           # shadcn/ui components
│   │   └── layout/      # Layout components
│   ├── pages/           # Page components (routes)
│   ├── services/        # API service layer
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utilities
│   │   ├── api.ts      # Axios instance
│   │   └── utils.ts    # Helper functions
│   ├── App.tsx         # Main app component with routing
│   ├── main.tsx        # Application entry point
│   └── index.css       # Global styles
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── postcss.config.js
```

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Start Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### 3. Build for Production

```bash
npm run build
```

### 4. Preview Production Build

```bash
npm run preview
```

## Architecture

### Service Layer

Services (`src/services/`) handle all API communication:
- Type-safe interfaces for data models
- Axios-based HTTP requests
- Centralized error handling

### Component Structure

- **UI Components** (`components/ui/`): Reusable shadcn/ui components
- **Layout Components** (`components/layout/`): Layout and navigation
- **Pages** (`pages/`): Route-level components

### Routing

React Router is configured in `App.tsx`.

## Configuration

### TypeScript Path Aliases

The project uses `@/` as an alias for `src/`:

```typescript
import { Button } from '@/components/ui/button'
import api from '@/lib/api'
```

Configured in:
- `tsconfig.json` - TypeScript compiler
- `vite.config.ts` - Vite bundler

### API Configuration

The API base URL is configured in `src/lib/api.ts`:
- Development: Proxied through Vite to `http://localhost:8000`
- Production: Update baseURL in `api.ts`

### Tailwind CSS

Tailwind is configured with shadcn/ui theme:
- Custom color variables in `index.css`
- Dark mode support
- Custom animations and utilities

## Adding New Features

### 1. Create Service

Create a new service file in `src/services/`:

```typescript
// src/services/featureService.ts
import api from '@/lib/api'

export interface Feature {
  id: number
  name: string
}

export const featureService = {
  getAll: async (): Promise<Feature[]> => {
    const response = await api.get('/features')
    return response.data
  },
}
```

### 2. Create Page Component

Create a page component in `src/pages/`:

```typescript
// src/pages/FeaturesPage.tsx
import { useState, useEffect } from 'react'
import { featureService, Feature } from '@/services/featureService'

export default function FeaturesPage() {
  const [features, setFeatures] = useState<Feature[]>([])

  useEffect(() => {
    loadFeatures()
  }, [])

  const loadFeatures = async () => {
    const data = await featureService.getAll()
    setFeatures(data)
  }

  return (
    <div>
      {/* Your component JSX */}
    </div>
  )
}
```

### 3. Add Route

Update `src/App.tsx`:

```typescript
import FeaturesPage from './pages/FeaturesPage'

// In Routes:
<Route path="/features" element={<FeaturesPage />} />
```

### 4. Add Navigation Link

Update `src/components/layout/Layout.tsx`:

```typescript
<Button variant={isActive('/features') ? 'default' : 'ghost'} asChild>
  <Link to="/features">Features</Link>
</Button>
```

## UI Components

### Available shadcn/ui Components

- **Button**: Various variants (default, destructive, outline, ghost, etc.)
- **Input**: Text input fields
- **Card**: Container with header, content, footer
- **Label**: Form labels
- **Table**: Data tables with header, body, rows, cells

### Using Components

```typescript
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'

<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>
    <Button>Click me</Button>
  </CardContent>
</Card>
```

## Styling

### Tailwind CSS Classes

Use Tailwind utility classes for styling:

```typescript
<div className="flex items-center justify-between p-4 bg-background">
  <h1 className="text-2xl font-bold text-foreground">Title</h1>
</div>
```

### Custom Colors

Use theme colors defined in `index.css`:
- `bg-background`, `text-foreground`
- `bg-primary`, `text-primary-foreground`
- `bg-secondary`, `text-secondary-foreground`

## Development

### Hot Module Replacement

Vite provides instant HMR - changes are reflected immediately without page reload.

### TypeScript

- All components are typed
- Services use TypeScript interfaces
- Enable strict mode in `tsconfig.json`

### Linting

```bash
npm run lint
```

### Environment Variables

Create `.env` file for environment-specific variables:

```env
VITE_API_URL=http://localhost:8000
```

Access in code:
```typescript
const apiUrl = import.meta.env.VITE_API_URL
```

## Production Build

### Build

```bash
npm run build
```

Output will be in `dist/` directory.
