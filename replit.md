# CineMatch - Personalized AI Movie Recommendation Web App

## Overview

CineMatch is a full-stack web application that provides personalized movie recommendations based on user viewing history and preferences. The app uses a local AI recommendation engine to analyze user taste and suggest movies from a curated database of top films. Built as an MVP prototype, it runs entirely on Replit without requiring external APIs or complex setup.

**Core Purpose**: Help users discover movies that match their unique taste through AI-powered recommendations, similar movie searches, and targeted filtering.

**Key Features**:
- User profile creation with personalized preferences
- Watch history tracking
- AI-based general recommendations
- "Movies similar to" functionality
- Targeted search by actor, genre, or director
- Taste profile management via "About Me" section

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript using functional components and hooks

**Routing**: Wouter for lightweight client-side routing with four main routes:
- Landing page (`/`) - Hero section with profile creation/login
- Profile creation (`/create-profile`) - User onboarding form
- Movie entry (`/movie-entry`) - Watch history input interface
- Dashboard (`/dashboard`) - Main app interface with all recommendation features

**State Management**: React hooks (useState, useEffect) with TanStack Query for server state management

**UI Components**: Radix UI primitives with custom shadcn/ui components
- Design system: "new-york" style with neutral color scheme
- Dark mode by default with cinematic theming
- CSS Variables for theming with HSL color format
- Tailwind CSS for utility-first styling

**Styling System**:
- Typography: Inter (UI/body) and Poppins (display/headings) from Google Fonts
- Spacing: Tailwind units (2, 4, 6, 8, 12, 16, 24)
- Responsive grid layouts with breakpoints (md, lg)
- Custom design tokens for elevated states and borders

**Client-Side Data Flow**:
- localStorage for persisting current username between sessions
- API client in `lib/api.ts` for all backend communication
- Query client configured with infinite stale time (static data assumption)

### Backend Architecture

**Framework**: Express.js with TypeScript on Node.js

**API Structure**: RESTful endpoints with the following routes:
- `POST /api/profile` - Create new user profile
- `GET /api/profile/:username` - Retrieve user profile
- `GET /api/movies/search?title=` - Search for movie by title
- `POST /api/movies/add` - Add movie to user's watch history
- `POST /api/movies/remove` - Remove movie from watch history
- `GET /api/movies/watched/:username` - Get user's watched movies
- `POST /api/recommendations/general` - Get AI-powered general recommendations
- `POST /api/recommendations/similar` - Get movies similar to a specific film
- `POST /api/recommendations/search` - Search with criteria (actor/genre/director)
- `PUT /api/profile/about` - Update user's taste profile

**AI Recommendation Engine** (`server/ai-engine.ts`):
- Custom logic-based recommendation system (no heavy ML libraries)
- Analyzes user preferences by tracking genre, director, and actor frequencies
- Calculates preference weights from watched movies
- Scores movies based on alignment with user taste
- Genre keyword matching for natural language preference detection
- Three recommendation modes: general (taste-based), similar (movie-based), and targeted (criteria-based)

**Data Storage**: In-memory storage using Map structures
- `MemStorage` class implementing `IStorage` interface
- User data: profiles, watch history, preferences, about-me text
- Movie database: Static JSON file with ~1000 top movies
- Persistence model designed for easy migration to PostgreSQL via Drizzle ORM

### Data Storage Solutions

**Current Implementation**: In-memory storage with JSON movie database
- User Map: Stores user profiles keyed by UUID
- Movies array: Loaded from `server/movies-database.json` on startup
- Session state: Username in localStorage (client-side)

**Database Schema** (Drizzle ORM ready):
```typescript
users table:
- id (varchar, UUID primary key)
- username (text, unique)
- email (text, optional)
- quote (text, optional)
- watchedMovieIds (text[], array of movie IDs)
- preferences (jsonb, stores genre/actor/director weights)
- aboutMe (text, user's taste description)
```

**Migration Path**: Configured for PostgreSQL via Neon Database
- Drizzle Kit configuration in `drizzle.config.ts`
- Schema defined in `shared/schema.ts` with Zod validation
- Connection string via `DATABASE_URL` environment variable

### External Dependencies

**Third-Party UI Libraries**:
- Radix UI: Accessible component primitives (accordions, dialogs, dropdowns, etc.)
- shadcn/ui: Pre-built component library built on Radix
- Lucide React: Icon library
- class-variance-authority: Component variant management
- Tailwind CSS: Utility-first styling framework

**Development Tools**:
- Vite: Build tool and dev server with HMR
- TypeScript: Type safety across full stack
- tsx: TypeScript execution for Node.js
- esbuild: Production bundling for server code

**Data & Validation**:
- Zod: Runtime schema validation
- drizzle-zod: Schema-to-Zod converter
- Drizzle ORM: Type-safe database toolkit

**State Management**:
- TanStack Query (React Query): Server state management and caching
- Wouter: Lightweight routing library

**Database**:
- @neondatabase/serverless: PostgreSQL driver for Neon (configured but optional)
- connect-pg-simple: PostgreSQL session store (if sessions needed)

**Fonts**: Google Fonts (Inter, Poppins) loaded via CDN

**Hosting Platform**: Replit
- Vite plugins for Replit integration (@replit/vite-plugin-runtime-error-modal, cartographer, dev-banner)
- Configured for zero-setup deployment

**Notable Absence**: No external movie APIs (IMDb, TMDB)
- Uses curated local JSON database instead
- Designed for MVP functionality without API dependencies or rate limits