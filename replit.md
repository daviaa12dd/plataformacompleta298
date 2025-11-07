# ExecutiveAI Pro - Replit Configuration

## Project Overview
ExecutiveAI Pro is a comprehensive Business Management SaaS platform built with React, TypeScript, and Express. It features an executive dashboard, WhatsApp Business integration, Notion-style workspace, and extensive business management tools.

## Current Status
✅ **Fully Operational** - Ready for development and production deployment
- All dependencies installed (883 packages)
- Database schema synchronized with PostgreSQL
- All 12 Supabase tables connected and verified
- Development server running on port 5000
- PWA features active (Service Worker, biometric auth)
- Background job queues initialized

## Tech Stack
- **Frontend**: React 18 + TypeScript + Vite
- **Backend**: Express.js + TypeScript
- **Database**: PostgreSQL (Replit managed) + Drizzle ORM
- **Styling**: Tailwind CSS + Radix UI + Shadcn/ui
- **External Services**: Supabase for extended features

## Environment Setup

### Required Secrets (✅ Configured)
- `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- `SESSION_SECRET` - Session encryption key (auto-configured by Replit)
- `JWT_SECRET` - JWT token signing key ✅
- `REACT_APP_SUPABASE_URL` - Supabase project URL ✅
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key ✅

### Optional Secrets
Configure these through the UI at `/configuracoes`:
- Google Calendar API credentials
- WhatsApp Evolution API credentials
- Pluggy Banking API credentials
- Sentry monitoring credentials
- Resend email API credentials
- Redis connection credentials

## Project Structure
```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # Reusable UI components
│   └── hooks/              # React Query hooks
├── server/                 # Backend Express API
│   ├── routes/             # API endpoint handlers
│   ├── lib/                # Server utilities
│   ├── middleware/         # Auth and rate limiting
│   └── index.ts            # Server entry point
├── shared/                 # Shared TypeScript types
│   └── db-schema.ts        # Drizzle database schema
└── public/                 # Static assets
```

## Development Workflow

### Running Locally
The `Dev Server` workflow is configured and running on port 5000 with Vite HMR enabled.

```bash
npm run dev              # Start development server (already running)
```

### Database Management
```bash
npm run db:push          # Sync schema to database
npm run db:push --force  # Force reset (use with caution)
```

### Building for Production
```bash
npm run build            # Build frontend
npm start                # Start production server
```

## Port Configuration
- **Frontend/Backend**: Port 5000 (unified server with Vite middleware)
- The Express server serves both the API and the Vite dev server in development
- In production, Express serves the built static files
- ✅ Vite configured with `host: 0.0.0.0`, `allowedHosts: ['all']` for Replit compatibility

## Key Features
1. **Multi-tenant Authentication** - Biometric login support (WebAuthn)
2. **Executive Dashboard** - Real-time metrics and analytics
3. **Workspace Platform** - Notion-style pages, databases, and kanban boards (12 Supabase tables)
4. **WhatsApp Business** - Integration with Evolution API
5. **Banking Integration** - Pluggy.ai support for 200+ Brazilian banks
6. **File Management** - Upload with OCR automation via N8N
7. **Google Calendar** - Automatic synchronization
8. **PWA Support** - Installable with push notifications

## Supabase Integration Status
✅ **All 12 Tables Connected**

**WORKSPACE (3/3):**
- ✅ workspace_pages - Notion-style pages
- ✅ workspace_databases - Database views
- ✅ workspace_boards - Kanban boards

**FORMS (2/2):**
- ✅ forms - Form templates
- ✅ form_submissions - Form responses

**PRODUTO (5/5):**
- ✅ products - Product catalog
- ✅ suppliers - Supplier management
- ✅ resellers - Reseller network
- ✅ categories - Product categories
- ✅ print_queue - Print job queue

**BILLING (1/1):**
- ✅ files - File attachments

**DASHBOARD (1/1):**
- ✅ dashboard_completo_v5_base - Analytics data

## Deployment Configuration
- **Type**: VM (persistent server)
- **Build Command**: `npm run build`
- **Run Command**: `npm start`
- **Port**: 5000
- **Status**: ✅ Configured and ready

## Default Login Credentials
- **Email**: admin@example.com
- **Password**: Auto-generated on first startup (check server logs)

⚠️ **Important**: Change these credentials in production via Replit Secrets:
- `CLIENT_LOGIN_EMAIL`
- `CLIENT_LOGIN_PASSWORD_HASH`
- `CLIENT_USER_NAME`
- `CLIENT_COMPANY_NAME`

## Recent Changes

### 2025-11-07: GitHub Import Setup Completed ✅
**Import Process:**
- ✅ Imported optimized project from GitHub (40MB vs 842MB - 95% savings)
- ✅ Installed dependencies: 883 packages in ~1 minute
- ✅ Configured required secrets (JWT_SECRET, Supabase credentials)
- ✅ Database schema synchronized with Drizzle ORM
- ✅ Workflow configured: "Dev Server" on port 5000 with webview
- ✅ Deployment configured: VM with build and run commands

**Verification Results:**
- ✅ Server started successfully on port 5000
- ✅ All 12 Supabase tables auto-connected and verified
- ✅ Frontend loading with NEXUS Intelligence branding
- ✅ PWA Service Worker registered successfully
- ✅ Biometric authentication support verified
- ✅ Background job queues initialized (emails, analytics, notifications, data-processing)
- ✅ 7 default labels created in database
- ✅ Limit monitoring active (Redis, Supabase bandwidth)
- ✅ No LSP errors - TypeScript compilation clean

**System Status:**
- Express server: ✅ Running
- Vite HMR: ✅ Active
- Database: ✅ Connected (PostgreSQL + Drizzle ORM)
- Supabase: ✅ All 12 tables accessible
- Authentication: ⚠️ Multi-tenant disabled (Supabase Owner not configured - expected)

### 2025-11-07: Workspace Theme/Category System - FULLY IMPLEMENTED ✅
**Backend Infrastructure:**
- ✅ Database schema includes workspace_themes table
- ✅ API routes at /api/workspace/themes (GET, POST, DELETE)
- ✅ Theme persistence to PostgreSQL

**Frontend Components:**
- ✅ ThemeSelector with inline creation
- ✅ CreatePageDialog, CreateDatabaseDialog, CreateBoardDialog updated
- ✅ Sidebar integrated with all dialogs

**State Management:**
- ✅ notionStore.ts updated with themeId parameters
- ✅ Proper theme assignment to workspace items

## Notes
- The application uses Vite's HMR configured for Replit's proxy environment (REPLIT_DEV_DOMAIN)
- All 12 Supabase tables are auto-connected on startup with verification
- Background job queues are initialized automatically
- Rate limiting enabled: 5 requests per 15 minutes for auth endpoints
- Free tier monitoring active for Redis and Supabase bandwidth
- Server logs available in workflow panel
- Browser console shows PWA and authentication status

## Troubleshooting
- **App doesn't load**: Check "Dev Server" workflow logs
- **Database connection issues**: Verify DATABASE_URL is set (should be auto-configured)
- **Supabase errors**: 
  - Verify REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY in Secrets
  - Check that all 12 tables exist in Supabase (see supabase-complete-schema.sql)
- **Port conflicts**: App must run on port 5000 for Replit webview
- **HMR not working**: Ensure REPLIT_DEV_DOMAIN is set (auto-configured)
- **Build failures**: Run `npm install` to restore dependencies

## Import/Export Optimization
This project uses an optimized export/import workflow:
- **Before Export**: Run `bash limpar-antes-exportar.sh` (removes node_modules, cache - saves 95% space)
- **After Import**: Run `bash restaurar-apos-importar.sh` (restores dependencies, syncs database)
- **Credit Savings**: ~475 credits per import cycle

See [GUIA_EXPORT_OTIMIZADO.md](GUIA_EXPORT_OTIMIZADO.md) for details.
