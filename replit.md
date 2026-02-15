# The Plant Crew - Giveaway Platform

## Overview

The Plant Crew is a giveaway/competition platform where users can enter draws to win prizes (tiny houses, cash, plants, etc.). The platform features live draw countdowns, entry packages at various price points, a spin-the-wheel bonus game, membership tiers with perks, an activity feed showing community engagement, and winner announcements. Users authenticate via Replit Auth (OpenID Connect) and can browse giveaways on a public landing page or access a personalized dashboard when logged in.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript, bundled via Vite
- **Routing**: Wouter (lightweight client-side router)
- **State Management**: TanStack React Query for server state; React context for theme
- **UI Components**: shadcn/ui (new-york style) built on Radix UI primitives with Tailwind CSS
- **Animations**: Framer Motion for transitions, countdowns, and interactive elements
- **Theming**: Light/dark mode via CSS variables and a `ThemeProvider` context. Default theme is dark. CSS variables are defined in `client/src/index.css`
- **Path aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`
- **Key pages**: Landing page (unauthenticated) and Dashboard (authenticated), with conditional routing based on auth state in `App.tsx`

### Backend Architecture
- **Framework**: Express.js running on Node with TypeScript (tsx runtime)
- **HTTP Server**: Node's `createServer` wrapping Express, passed to both Vite dev middleware and route registration
- **API Pattern**: RESTful JSON API under `/api/` prefix. Routes defined in `server/routes.ts`
- **Build System**: Custom build script (`script/build.ts`) using Vite for client and esbuild for server. Server output is a single CJS bundle at `dist/index.cjs`. Client builds to `dist/public/`
- **Dev Mode**: Vite dev server runs as Express middleware with HMR via `server/vite.ts`
- **Production**: Static files served from `dist/public/` with SPA fallback via `server/static.ts`

### Data Storage
- **Database**: PostgreSQL (required, via `DATABASE_URL` environment variable)
- **ORM**: Drizzle ORM with `drizzle-orm/node-postgres` driver and `pg.Pool`
- **Schema**: Defined in `shared/schema.ts` with tables for giveaways, entries, membership_tiers, user_memberships, activity_feed, spin_results, and winners
- **Migrations**: Drizzle Kit with `drizzle-kit push` command (no migration files, direct schema push)
- **Seeding**: Automatic seeding on server start via `server/seed.ts` (only runs if giveaways table is empty)
- **Storage Layer**: `server/storage.ts` implements `IStorage` interface with `DatabaseStorage` class wrapping all Drizzle queries

### Authentication & Authorization
- **Auth Provider**: Replit Auth using OpenID Connect (OIDC)
- **Session Management**: `express-session` with `connect-pg-simple` storing sessions in PostgreSQL `sessions` table
- **Passport Integration**: `openid-client/passport` Strategy for OIDC flow
- **Auth Files**: Located in `server/replit_integrations/auth/` — contains auth setup, routes, and user storage
- **User Model**: Defined in `shared/models/auth.ts` with `users` and `sessions` tables (mandatory for Replit Auth)
- **Client-side**: `useAuth` hook queries `/api/auth/user`, login redirects to `/api/login`, logout to `/api/logout`
- **Required env vars**: `DATABASE_URL`, `SESSION_SECRET`, `REPL_ID`, `ISSUER_URL` (defaults to Replit OIDC)

### Key API Endpoints
- `GET /api/giveaways` — List all giveaways
- `GET /api/giveaways/featured` — Featured giveaways
- `GET /api/giveaways/live` — Currently live giveaways
- `GET /api/giveaways/:id` — Single giveaway details
- `GET /api/activity` — Activity feed
- `GET /api/membership/tiers` — Membership tier listing
- `GET /api/auth/user` — Current authenticated user (protected)
- `POST /api/entries` — Create entry (protected)
- `POST /api/spin` — Spin the wheel (protected)

## External Dependencies

### Database
- **PostgreSQL** — Primary data store, required via `DATABASE_URL` env var. Used for all application data and session storage.

### Authentication
- **Replit Auth (OIDC)** — OpenID Connect provider at `https://replit.com/oidc`. Handles user identity. Requires `REPL_ID` and `SESSION_SECRET` env vars.

### Key NPM Packages
- **drizzle-orm / drizzle-kit** — ORM and schema management for PostgreSQL
- **express / express-session** — HTTP server and session middleware
- **connect-pg-simple** — PostgreSQL session store
- **passport / openid-client** — Authentication middleware and OIDC client
- **@tanstack/react-query** — Server state management on the client
- **framer-motion** — Animation library
- **shadcn/ui ecosystem** — Radix UI primitives, Tailwind CSS, class-variance-authority, clsx, tailwind-merge
- **wouter** — Client-side routing
- **zod / drizzle-zod** — Schema validation
- **Replit Vite plugins** — `@replit/vite-plugin-runtime-error-modal`, `@replit/vite-plugin-cartographer`, `@replit/vite-plugin-dev-banner` (dev only)

### Fonts (External CDN)
- Google Fonts: Architects Daughter, DM Sans, Fira Code, Geist Mono, and others loaded via `<link>` tags in `client/index.html`