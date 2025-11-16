# ExecutiveAI Pro - Replit Configuration

## Project Overview
**ExecutiveAI Pro** is a full-stack Business Management SaaS Platform featuring:
- Executive Dashboard with real-time metrics
- WhatsApp Business integration via Evolution API
- Workspace (Notion-style) with rich editor, databases, and kanban
- Biometric authentication (fingerprint/face login)
- Google Calendar synchronization
- Pluggy Banking integration (200+ Brazilian banks)
- Multi-tenant architecture
- PWA support with push notifications

## Tech Stack
**Frontend:**
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack)
- Wouter (routing)

**Backend:**
- Express.js + TypeScript
- PostgreSQL + Drizzle ORM
- JWT + Session authentication
- Multi-tenant support

## Environment Setup (Completed)

### Replit Configuration
- **Environment**: Node.js 20
- **Database**: PostgreSQL (Replit built-in)
- **Port**: 5000 (frontend and backend integrated)
- **Host**: 0.0.0.0 (frontend), localhost (backend APIs)

### Required Secrets
✅ **JWT_SECRET** - Configured (required for authentication)
✅ **SESSION_SECRET** - Auto-configured by Replit
✅ **DATABASE_URL** - Auto-configured by Replit

### Optional Secrets (Configure via UI at `/configuracoes`)
- **REACT_APP_SUPABASE_URL** - Supabase project URL (for forms sync)
- **REACT_APP_SUPABASE_ANON_KEY** - Supabase public key
- **REDIS_URL** - Redis cache URL (Upstash recommended)
- **REDIS_TOKEN** - Redis authentication token
- Evolution API credentials (for WhatsApp)
- Google Calendar credentials
- Pluggy credentials
- Sentry DSN (monitoring)
- Resend API key (emails)

## Workflow Configuration
**dev-server** (RUNNING)
- Command: `npm run dev`
- Port: 5000
- Output: webview
- Status: ✅ Running successfully

## Deployment Configuration
**Type**: VM (always running, stateful server)
- **Build**: `npm run build`
- **Run**: `npm start`
- **Port**: 5000

## Default Login Credentials
- **Email**: daviemericko@gmail.com
- **Password**: 123456

⚠️ **Important**: Change these credentials before deploying to production!

## Database Setup
- ✅ Schema synchronized via Drizzle ORM
- ✅ Database seeded with default labels
- ✅ Multi-tenant tables created

## Project Structure
```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # UI components
│   └── hooks/              # React Query hooks
├── server/                 # Backend Express API
│   ├── routes/             # API endpoints
│   ├── lib/                # Server utilities
│   ├── formularios/        # Forms platform
│   └── index.ts            # Server entry point
├── shared/                 # Shared types and schemas
│   └── db-schema.ts        # Drizzle ORM schema
└── public/                 # Static assets
```

## Current Status (Updated: November 15, 2025)
✅ **Project successfully imported from GitHub and configured for Replit**
✅ Dependencies installed (npm install --legacy-peer-deps)
✅ Database schema synchronized (Drizzle ORM)
✅ Development server running on port 5000
✅ Frontend displaying correctly (login page "NEXUS Intelligence" with biometric support)
✅ Backend API responding (health check: OK)
✅ Deployment configuration set (VM deployment with build + npm start)
✅ All background services initialized (queues, automation, monitoring)
✅ 7 default WhatsApp labels seeded in database
✅ Vite development server configured with allowedHosts: all
✅ HMR (Hot Module Replacement) configured for Replit proxy
✅ **Import completed successfully - ready for development and deployment**

## Import Setup Completed (2025-11-15)
✅ JWT_SECRET configured via Replit Secrets
✅ All npm dependencies installed successfully
✅ Database schema pushed and synchronized
✅ Default database labels seeded (7 WhatsApp labels)
✅ Development workflow configured and running on port 5000
✅ Deployment configuration set for VM deployment
✅ Frontend verified working (login page displays correctly)
✅ Backend verified working (Express + Vite integrated server)
✅ All background services started (job queues, automation, monitoring)

## System Features Working
- ✅ Authentication system (JWT + Sessions)
- ✅ Database connection (PostgreSQL)
- ✅ Background job queues
- ✅ Multi-tenant architecture
- ✅ Rate limiting
- ✅ File uploads support
- ✅ Biometric authentication ready
- ✅ PWA installation ready
- ✅ **Form Selection System** - NEW!

## Form Selection System - ✅ INTEGRATED IN FORMULÁRIOS PAGE! 🎯

Sistema completo para selecionar qual formulário **EXISTENTE** está ativo para ser compartilhado.

**Funcionalidades:**
- ✅ **Lista formulários existentes** da tabela `forms` do Supabase
- ✅ **Seleciona qual formulário está ativo** (apenas 1 por vez)
- ✅ **API REST completa** para consultar o formulário ativo
- ✅ **Interface integrada** na página principal de Formulários
- ✅ **Badge "★ Ativo"** mostra qual formulário está ativo
- ✅ **Botão "Marcar como Ativo"** em cada formulário

**⚠️ IMPORTANTE:** Este sistema **NÃO CRIA novos formulários**. Ele permite SELECIONAR um dos formulários que já existem na página "Formulários" (criados via Formulário Premium).

**Como usar:**
1. **Faça login** com `daviemericko@gmail.com` / `123456`
2. Clique em **"Formulário"** no menu superior
3. Clique em **"Ver formulários"** no submenu
4. Veja todos os formulários existentes do Supabase
5. **Clique em "Marcar como Ativo"** no formulário desejado
6. O formulário ativo aparecerá com badge "★ Ativo" e botão desabilitado
7. Sistemas externos podem buscar automaticamente a URL do formulário ativo

**API Endpoints:**
- `GET /api/forms` - Lista todos os formulários existentes (Supabase)
  - Retorna: `{success: true, forms: [...], total: 7}`
- `GET /api/formularios/ativo` - Busca formulário ativo
  - Retorna objeto completo com URL montada
- `PUT /api/formularios/config/ativo` - Define qual formulário está ativo
  - Body: `{formId: "uuid-do-formulario"}`
- `GET /api/formularios/config/ativo` - Retorna formulário ativo com URL

**Integração Externa:**
Sistemas externos podem buscar o formulário ativo através do endpoint:
```bash
GET /api/formularios/ativo
```

Retorna:
```json
{
  "id": "1733aea9-0887-49fe-8d33-f9d82ed71493",
  "title": "Formulário de Qualificação",
  "description": "Responda as perguntas...",
  "url": "https://seu-dominio.com/formulario/publico/1733aea9-0887-49fe-8d33-f9d82ed71493",
  "questions": [...],
  "designConfig": {...}
}
```

**Armazenamento:**
- Quando um formulário é ativado, o `app_settings.activeFormId` é atualizado no PostgreSQL local
- ⚠️ **Nota Importante**: A coluna `active_form_id` NÃO tem foreign key constraint porque os formulários são armazenados no Supabase, não no banco local

**Estrutura do Banco:**
```sql
-- Tabela app_settings (já existe no PostgreSQL local)
-- active_form_id armazena o UUID do formulário do Supabase (sem FK constraint)
SELECT active_form_id FROM app_settings;
```

## Optional Integrations (Configure Later)
The following integrations are optional and can be configured via the UI at `/configuracoes`:
- Supabase (for forms synchronization)
- WhatsApp Business (Evolution API)
- Google Calendar
- Pluggy Banking
- Redis (caching)
- Sentry (error monitoring)
- Resend (email delivery)

## Development Commands
```bash
npm run dev              # Start development server
npm run build            # Build for production
npm start                # Start production server
npm run db:push          # Sync database schema
npm run db:push --force  # Force reset database
```

## Notes
- The application runs in "local mode" when optional integrations are not configured
- All core features work without external integrations
- Supabase is only needed for external form submission synchronization
- Redis improves performance but falls back to in-memory cache
- Multi-tenant authentication is disabled by default (can be enabled via Supabase Owner config)

## Recent Changes

### Form Selection UI Integration - COMPLETED (2025-11-16)
- ✅ **Integrated form selection into main Formulários page**
  - Removed redundant "Seleção Forms" menu item
  - Removed `/formularios-selecao` route from both Desktop and Mobile apps
  - Form selection is now directly available in `/formulario/admin/formularios`
  - Each form card has "Marcar como Ativo" button
  - Active form shows "★ Ativo" badge
  - Cleaner UI with single unified interface
- ✅ **Codebase cleanup**
  - Removed FormulariosSelecaoPage component (backed up)
  - Removed ListCheck icon import from HeaderNavigation
  - Updated both DesktopApp and MobileApp route configurations
- ✅ **Tested and verified working**
  - Form activation works correctly
  - Badge "★ Ativo" displays on active form
  - Button changes to "Formulário Ativo" (disabled) when active
  - API endpoints continue working perfectly

### Form Selection & URL Storage Fix - CRITICAL IMPROVEMENTS (2025-11-15)
- ✅ **CRITICAL FIX**: Fixed form selection to save URL to **local PostgreSQL** `app_settings` table
  - **Problem 1**: Forms list page and responses page showing "Nenhum formulário criado" even though forms exist in Supabase
  - **Problem 2**: Activating a form was saving to **Supabase's** `app_settings` instead of **local PostgreSQL**
  - **Problem 3**: URL was NOT being saved when activating a form
- ✅ **Solutions Implemented**:
  - Added `activeFormUrl` text field to local PostgreSQL `app_settings` table
  - Completely rewrote `server/routes/formularios.ts` to save to **local PostgreSQL** instead of Supabase
  - When activating a form, both `active_form_id` AND `active_form_url` are now saved to local database
  - Database schema synchronized via `npm run db:push`
- ✅ **Verified Working** (Tested Exhaustively):
  - ✅ Forms list page at `/formulario/admin/formularios` - Shows all forms from Supabase correctly
  - ✅ Responses page at `/formulario/admin/dashboard` - Shows "7 formulários • 4 respostas totais" 
  - ✅ Form selection page at `/formularios-selecao` - Shows all 7 forms with "Ativar Formulário" buttons
  - ✅ Activating form via API: `PUT /api/formularios/config/ativo` saves both ID and URL to local PostgreSQL
  - ✅ Database verified: `active_form_url` column populated correctly with full public URL
  - ✅ Active form badge displays correctly in UI (shows "Ativo" star badge)
  - ✅ GET `/api/formularios/config/ativo` returns complete form data with URL from local database
- ✅ **Database Changes**:
  - `app_settings.active_form_url` (text) - Stores full public URL of active form
  - Example: `https://workspace.tm8vsuc.repl.co/formulario/publico/1733aea9-0887-49fe-8d33-f9d82ed71493`
- ✅ **API Endpoints Verified**:
  - `GET /api/forms` - Lists all forms from Supabase (working)
  - `PUT /api/formularios/config/ativo` - Activates form and saves to local PostgreSQL (working)
  - `GET /api/formularios/config/ativo` - Returns active form with URL from local database (working)

### Form Selection Fix - Dynamic Supabase Client (2025-11-15)
- ✅ **CRITICAL FIX**: Fixed form selection error "Supabase não configurado" after UI configuration
  - **Problem**: Routes were using stale `globalSupabaseClient` from server startup instead of database credentials
  - **Solution**: Created `getSupabaseClientForFormularios()` helper that dynamically fetches credentials from database
  - **Impact**: Form selection now works correctly even when Supabase is configured via UI after server startup
- ✅ **Modified routes** in `server/routes/formularios.ts`:
  - GET `/api/formularios/ativo` - Now uses dynamic client
  - PUT `/api/formularios/config/ativo` - Now uses dynamic client
  - GET `/api/formularios/config/ativo` - Now uses dynamic client
- ✅ **Verified working**:
  - Page loads correctly at `/formulario/admin/formularios`
  - Shows 7 forms from Supabase
  - Ready to activate forms via "Marcar como Ativo" button

### Form Selection System - Final Fixes (2025-11-15)
- ✅ **FIXED**: Removed Supabase sync for `app_settings` table
  - **Problem**: System was trying to sync `app_settings` to Supabase but table doesn't exist there
  - **Solution**: Removed `syncAppSettingsToSupabase()` call from PUT `/api/formularios/config/ativo`
  - **Impact**: No more sync errors, `app_settings` remains PostgreSQL-only (correct behavior)
- ✅ **TESTED**: Complete form selection workflow
  - ✅ List 7 forms from Supabase via `GET /api/forms`
  - ✅ Activate form via `PUT /api/formularios/config/ativo` (saves to PostgreSQL `app_settings.active_form_id`)
  - ✅ Get active form via `GET /api/formularios/config/ativo` (fetches details from Supabase)
  - ✅ Change active form (tested switching between forms)
  - ✅ Database verified: `active_form_id` updates correctly
- ✅ **CLEANED**: Removed debug logs, kept only production-level logging

### Form Selection System - Critical Bug Fix (2025-11-15)
- ✅ **CRITICAL BUG FIX**: Removed invalid foreign key constraint from `app_settings.active_form_id`
  - **Problem**: Column had FK constraint to `forms.id`, but forms are stored in Supabase (not local DB)
  - **Solution**: Removed FK constraint in `shared/db-schema.ts` (line 564)
  - **Impact**: Form activation now works correctly with Supabase-hosted forms
- ✅ Removed all references to external integration from UI
  - Updated `FormulariosSelecaoPage.tsx` - cleaned up UI text
  - Updated `useFormularios.ts` - simplified toast messages
- ✅ Verified system working:
  - 7 forms loading successfully from Supabase
  - Form activation saves correctly to local PostgreSQL
  - API endpoints responding correctly
- ✅ Frontend page (`/formularios-selecao`)
  - Card-based UI with visual indicators for active form
  - Shows all 7 forms from Supabase
  - React Query hooks for API integration

### CPF Field Implementation (2025-11-15)
- ✅ Added mandatory CPF field to form submissions
- ✅ Database schema updated (PostgreSQL + Supabase SQL)
  - Added `contact_cpf` varchar(14) field with index
- ✅ Frontend form updated with CPF input
  - Brazilian formatting (000.000.000-00)
  - Required field validation
- ✅ Backend routes updated to process and store CPF
- ✅ Dashboard updated to display CPF
  - Shows CPF with blue card icon
  - Search filter includes CPF
- ✅ Schema synchronized with `npm run db:push`

### Import Setup (2025-11-15)
- ✅ JWT_SECRET configured via Replit Secrets
- ✅ Installed npm dependencies  
- ✅ Fixed date-fns@3.6.0 ESM compatibility issue with tsx
  - Added postinstall script to patch date-fns package.json
  - Changed moduleResolution to "bundler" in tsconfig.server.json
- ✅ Synchronized database schema with Drizzle (7 default labels created)
- ✅ Configured development workflow (npm run dev on port 5000)
- ✅ Configured deployment for VM (build + npm start)
- ✅ Verified frontend and backend are working

## 📋 Preservação Completa para Exportação

**⚠️ IMPORTANTE:** Antes de exportar para GitHub, consulte o guia completo:

👉 **[PRESERVACAO_COMPLETA_ESTADO.md](PRESERVACAO_COMPLETA_ESTADO.md)** - Guia definitivo (800+ linhas)

**O que está documentado:**
- Todos os secrets necessários e como obtê-los
- Estado completo do banco (45 tabelas)
- Checklist passo-a-passo de exportação/importação
- Como economizar 95% dos créditos (~475 créditos/ciclo)
- Troubleshooting completo
- **GARANTIA: Zero perda de informações!**

## Next Steps for User
1. Test the login with default credentials (daviemericko@gmail.com / 123456)
2. Configure optional integrations via `/configuracoes` if needed
3. **ANTES DE EXPORTAR:** Ler [PRESERVACAO_COMPLETA_ESTADO.md](PRESERVACAO_COMPLETA_ESTADO.md)
4. Change default login credentials before production use
5. Deploy when ready using the "Deploy" button

---
**Last Updated**: 2025-11-15
**Status**: ✅ Ready for development
**Platform**: Replit (Optimized)
