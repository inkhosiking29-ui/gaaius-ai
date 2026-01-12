# GAAIUS AI - Product Requirements Document

## Original Problem Statement
Build an enhanced "GAAIUS AI" application - a unified AI assistant platform with:
- AI Chat powered by Groq
- AI Builder (Replit-like IDE for generating web apps from natural language)
- AI Document Studio (professional invoice, quote, receipt, spreadsheet generation)
- Multi-platform support (Web, Desktop EXE, Android APK, iOS)
- Monetization via PayPal subscriptions and ad system for free users

## User Personas
1. **Developers/Creators** - Use AI Builder to generate web applications
2. **Business Users** - Use Document Studio for professional invoices/receipts
3. **General Users** - Use AI Chat for general assistance

## Core Features

### Implemented ✅
1. **AI Chat** - General purpose chatbot powered by Groq (Llama 3.3 70B)
2. **GAAIUS PROJECT RUNTIME v1.0** ✅ (Jan 2025) - **MAJOR UPDATE**
   - **Full-Stack Enterprise Scaffold Generator**
   - Generates 50+ TypeScript files per project
   - React + Vite + TypeScript frontend
   - Express + TypeScript backend
   - MongoDB integration
   - Full component library (Layout, Sidebar, Header, Card, Button, Modal, Table)
   - Auth system with JWT
   - API services with Axios
   - State management with Zustand
   - Enterprise folder structure:
     - frontend/ (src/pages, src/components, src/services, src/hooks, src/store)
     - backend/ (src/routes, src/controllers, src/models, src/middleware)
     - shared/ (types, schemas, utils)
     - config/ (app.json, build.json, deploy.json)
   - Iterative building (modify existing projects)
   - Quality gates and blueprint-first architecture
3. **AI Builder v2.0 - Blueprint-First Platform Assembler** ✅
   - Monaco code editor with enterprise file tree
   - Multi-file project support (HTML, CSS, JS, TSX, TS)
   - **5 App Templates** - SaaS Dashboard, E-commerce, AI Chat, Crypto/Finance, Admin Panel
   - **Quality Gate v2** - Enhanced validation with detailed checks
   - **Full-screen preview mode**
   - Image generation via Pollinations AI
   - Terminal output with quality checks display
   - Export buttons (Web, EXE, APK, iOS)
4. **AI Document Studio**
   - Professional PDF generation (invoices, quotes, receipts)
   - XLSX spreadsheet generation
   - Editable preview
   - Auto-naming from conversation context
5. **Authentication**
   - JWT-based auth
   - Gmail-only email validation
6. **Monetization**
   - PayPal Pro subscriptions
   - Ad system (after 10 generations or 30 minutes for free users)
7. **PWA Support** ✅
   - manifest.json configured
   - Service worker for offline support
   - App icons (192px, 512px)
   - Mobile Install Banner
8. **Chat UI Improvements** ✅ (Jan 2025)
   - Wider line spacing in chat messages (lineHeight: 1.8)
   - More padding between messages (space-y-5, p-4)
   - Better readability with leading-relaxed class

## Tech Stack
- **Frontend:** React 19, Tailwind CSS, shadcn/ui, Monaco Editor, Zustand
- **Backend:** FastAPI, Python
- **Database:** MongoDB
- **AI Services:** Groq (LLM), Pollinations AI (images)
- **Payments:** PayPal
- **PDF/Docs:** ReportLab, OpenPyXL

## Architecture
```
/app
├── backend/
│   ├── server.py           # FastAPI backend with all API endpoints
│   ├── gaaius_builder.py   # Blueprint-First builder with templates
│   ├── gaaius_runtime.py   # NEW: PROJECT RUNTIME v1.0 scaffold generator
│   ├── .env                # API keys (GROQ, etc.)
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── App.js                        # Main React app
    │   └── components/
    │       ├── gaaius-ui/index.jsx       # GAAIUS UI Component Library
    │       └── PWAInstallBanner.jsx      # Mobile install banner
    ├── public/
    │   ├── manifest.json                 # PWA manifest
    │   ├── sw.js                         # Service worker
    │   ├── icon-192.png                  # App icon
    │   └── icon-512.png                  # App icon
    └── package.json
```

## API Endpoints

### GAAIUS PROJECT RUNTIME (NEW)
- `GET /api/build/runtime-status` - Get runtime capabilities and version
- `POST /api/build/generate-runtime` - Generate full enterprise project scaffold
- `POST /api/build/runtime-modify` - Modify existing project iteratively

### Legacy Builder
- `POST /api/build/generate` - Generate single HTML file (legacy)
- `GET /api/build/templates` - Get available app templates
- `POST /api/build/blueprint` - Generate structured blueprint from prompt

### Other
- `/api/document/generate_professional` - Generate documents
- `/api/chat` - Chat endpoint
- `/api/auth/signup` - Registration (Gmail only)
- `/api/auth/login` - Login
- `/api/payment/paypal/create` - PayPal payment

---

## Changelog

### January 2025 (Latest)
- ✅ **GAAIUS PROJECT RUNTIME v1.0** - Complete architectural overhaul
  - Moved from static HTML generation to full-stack project scaffolding
  - Generates 50+ TypeScript files per project
  - React + Vite + TypeScript frontend with components, hooks, services
  - Express + TypeScript backend with routes, controllers, models
  - MongoDB integration with Mongoose
  - Full enterprise folder structure
  - Iterative building support
- ✅ **Chat UI Improvements** - Wider line spacing (lineHeight: 1.8) and better padding
- ✅ Enhanced AI Builder to v2.0 with Blueprint-First architecture
- ✅ Added 5 app templates (SaaS Dashboard, E-commerce, Admin Panel, AI Tool, Crypto/Finance)
- ✅ Implemented Quality Gate v2 with detailed checks
- ✅ Created GAAIUS UI Component Library with design tokens
- ✅ Added PWA Mobile Install Banner
- ✅ Added Quick Templates section to AI Builder UI

### December 2025
- ✅ Added full-screen preview option to AI Builder
- ✅ Set up PWA (manifest.json, service worker, app icons)
- ✅ Created multi-platform packaging guide (PACKAGING_GUIDE.md)

### Previous Session
- ✅ Created AI Builder with Monaco Editor and file tree
- ✅ Implemented initial quality scoring
- ✅ Created AI Document Studio with professional PDF generation
- ✅ Implemented Gmail-only auth validation
- ✅ Added PayPal-only monetization (removed PayFast)
- ✅ Implemented ad system for free users
- ✅ UI fixes (logo removal, border line removal)

---

## Roadmap

### P1 - High Priority
- [ ] Implement packaging and export system for Mobile (Capacitor/Expo)
- [ ] Implement packaging and export system for Desktop (Tauri/Electron)
- [ ] Refactor App.js into separate components

### P2 - Medium Priority
- [ ] AI-driven error self-fixing in Builder
- [ ] Multi-file diffing in Builder
- [ ] LSP integration for autocomplete/go-to-definition

### P3 - Future/Vision (GAAIUS BUILD BRAIN Roadmap)
- [ ] Phase 2 – Emergent-level: AI error self-fixing, multi-file diffing
- [ ] Phase 3 – Replit-level: LSP integration, collaboration/multiplayer
- [ ] Phase 4 – GAAIUS-native: Ecosystem integration (Wallet, Cloud, App Store, DAO)
- [ ] Ultimate Goal: Independent runtime using Docker/Firecracker

---

## Refactoring Needed
1. **frontend/src/App.js (2,700+ lines)** - Split into:
   - `components/Builder.jsx`
   - `components/DocumentStudio.jsx`
   - `components/Chat.jsx`
   - `components/Auth.jsx`

2. **backend/server.py (2,900+ lines)** - Split into:
   - `routers/builder.py`
   - `routers/documents.py`
   - `routers/auth.py`
   - `routers/chat.py`
