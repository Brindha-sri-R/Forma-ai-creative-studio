# Forma — AI Creative Studio

> **Transform text prompts and reference media into high-resolution stills, kinetic motion studies, and organized brand collections in a unified full-stack creative suite.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel&logoColor=white)](https://forma-ai-creative-studio.vercel.app)

**Live Demo:** [forma-ai-creative-studio.vercel.app](https://forma-ai-creative-studio.vercel.app)

---

## Table of Contents
1. [Why I Built Forma](#1-why-i-built-forma)
2. [What Forma Does](#2-what-forma-does)
3. [Technologies Used](#3-technologies-used)
4. [Architecture Overview](#4-architecture-overview)
5. [Technical Decisions & Problem-Solving Process](#5-technical-decisions--problem-solving-process)
6. [Getting Started](#6-getting-started)
7. [Environment Variables](#7-environment-variables)
8. [REST API Reference](#8-rest-api-reference)
9. [Project Structure](#9-project-structure)
10. [Verification & Build](#10-verification--build)

---

## 1. Why I Built Forma

Most AI generation demos are single-page prompt boxes with no persistence, no asset organization, and no realistic account or credit lifecycle. I built **Forma** to bridge the gap between raw generative AI APIs and a production-ready creative workspace—where creators can iterate on visual direction, organize outputs into project collections, track credit usage, and authenticate securely across local development and serverless production.

---

## 2. What Forma Does

- **Text-to-Image Studio**: Generate still compositions with style presets (`Editorial`, `Minimal`, `Architectural`, `Monochrome`), aspect ratios (`1:1`, `4:5`, `16:9`, `9:16`), resolutions (`1K`, `2K`, `4K`), negative prompts, and seed control.
- **Kinetic Video Studio**: Supports both **Text-to-Video** and **Image-to-Video** motion studies with camera controls (`Orbit`, `Slow Dolly`, `Lateral Pan`, `Static`), durations (`4s`, `8s`, `12s`), and frame rates (`24 fps`, `30 fps`).
- **Collections & Gallery Management**: Search by prompt or title, filter by media type, bookmark favorites, rename, duplicate, and organize assets into custom folders (`Brand Kit`, `Campaigns`, `Motion Studies`).
- **Authentication & Session Security**: Email/password sign-up and sign-in with client/server validation, password reset flow, and **Google OAuth 2.0** via Google Identity Services (`POST /api/auth/google`).
- **Transactional Credit & Plan Accounting**: Tracks every generation deduction (1 credit per image variation, 4 credits per video sequence) and plan allocation (`Free`, `Pro`, `Studio`).
- **Provider-Independent AI & Demo Synthesis**: Connects to external AI providers (`GEMINI_API_KEY`, `FAL_KEY`, `OPENAI_API_KEY`, `STABILITY_API_KEY`) when configured, and falls back to a clearly labeled procedural synthesis engine when running without paid keys.

---

## 3. Technologies Used

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite 6, Lucide React, CSS Custom Properties (`tokens.css`) |
| **Authentication** | Google Identity Services (GIS OAuth 2.0), JWT (`jsonwebtoken`), `bcryptjs` |
| **Backend** | Node.js (>= 22), Express.js, TypeScript (`tsx`), Multer |
| **Database & Storage** | MongoDB + Mongoose ODM, GridFS / Local / Cloud storage abstraction, Zero-config fallback |
| **Build & Deployment** | `esbuild` serverless bundling (`api/index.js`), Vercel rewrites, `concurrently` |

---

## 4. Architecture Overview

```
┌────────────────────────────────────────────────────────┐
│               React + TypeScript Client                │
│         Vite Dev (:5173) / Vercel Static (dist/)       │
└───────────────────────────┬────────────────────────────┘
                            │  /api/* & /uploads/*
┌───────────────────────────▼────────────────────────────┐
│                 Express.js REST API                    │
│     Local (tsx server.ts) / Vercel (api/index.js)      │
├───────────────────────────┬────────────────────────────┤
│  • Auth & Google OAuth    │  • Generation & Uploads    │
│  • Gallery & Collections  │  • Credits & Dashboard     │
└─────────────┬───────────────────────────┬──────────────┘
              │                           │
┌─────────────▼──────────────┐ ┌──────────▼──────────────┐
│     AI Service Adapters    │ │    Storage Adapters     │
│  • Gemini / Fal / OpenAI   │ │  • GridFS / Cloud       │
│  • Procedural Demo Engine  │ │  • Local / Memory Safe  │
└─────────────┬──────────────┘ └─────────────────────────┘
              │
┌─────────────▼──────────────────────────────────────────┐
│                 Dual-Engine Persistence                │
│  • MongoDB via Mongoose (when MONGODB_URI is set)      │
│  • Embedded Local / In-Memory Fallback (Zero-Config)   │
└────────────────────────────────────────────────────────┘
```

---

## 5. Technical Decisions & Problem-Solving Process

Building and deploying Forma surfaced several real-world full-stack and serverless challenges:

1. **Vercel Serverless ESM Resolution & Read-Only Filesystem (`FUNCTION_INVOCATION_FAILED`)**
   - **Challenge**: Deploying raw TypeScript with extensionless imports to Vercel Node ESM caused `ERR_MODULE_NOT_FOUND` crashes, and local disk directory creation failed on Vercel's read-only filesystem (`EROFS`).
   - **Decision**: Added a dedicated `build:server` step using `esbuild` (`server/src/vercel.ts` → `api/index.js`), hooked database initialization lazily into Express middleware, and guarded `LocalStorageService` directory creation with a safe fallback for read-only environments.

2. **Zero-Config Onboarding vs. Production Persistence**
   - **Challenge**: Requiring every developer or reviewer to configure a live MongoDB cluster before launching the app slows down local testing.
   - **Decision**: Implemented a dual-engine `dbRepository` that connects to MongoDB via Mongoose when `MONGODB_URI` is reachable, and automatically falls back to a local persistent store (`data/studio.db`) when offline.

3. **Google OAuth 2.0 Without Heavy Client/Server SDKs**
   - **Challenge**: Adding Google sign-in without inflating bundle size or introducing fragile third-party OAuth dependencies.
   - **Decision**: Loaded Google Identity Services (`accounts.google.com/gsi/client`) in `index.html`, triggered `oauth2.initTokenClient` from `AuthModal.tsx`, and verified access/ID tokens server-side in `authController.googleAuth` against Google's official `userinfo` and `tokeninfo` endpoints—auto-provisioning starter collections and credits for new users.

4. **UX Polish: Perceived Performance & Auth Hardening**
   - **Challenge**: Prevent empty-state flashes during async gallery fetches and eliminate user-enumeration leaks in login error responses.
   - **Decision**: Built layout-matched skeleton loaders (`WorkspaceGridSkeleton`, `GalleryGridSkeleton`), standardized generic `401` login failure messages, added client/server field validation, and added independent password visibility toggles.

---

## 6. Getting Started

### Prerequisites
- **Node.js** `>= 22.0.0`
- **npm** `>= 9.0.0`

### Installation & Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Brindha-sri-R/Forma-ai-creative-studio.git
   cd Forma-ai-creative-studio
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```

4. **Start the full-stack development server:**
   ```bash
   npm run dev
   ```
   - **Frontend UI:** `http://localhost:5173`
   - **Backend API:** `http://localhost:5000` (or the `PORT` defined in `.env`)

---

## 7. Environment Variables

See `.env.example` for the full template:

```env
# Server
PORT=5000
NODE_ENV=development

# Database (optional locally; falls back to embedded storage if omitted)
MONGODB_URI=mongodb://localhost:27017/forma

# Authentication
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d

# Google OAuth 2.0 (add http://localhost:5173 & production URL to Authorized JS Origins)
GOOGLE_CLIENT_ID=
VITE_GOOGLE_CLIENT_ID=

# Storage ('gridfs' | 'local' | 'cloudinary' | 's3')
STORAGE_PROVIDER=gridfs

# Optional AI Providers (runs in Demo Synthesis mode when unset)
GEMINI_API_KEY=
FAL_KEY=
OPENAI_API_KEY=
STABILITY_API_KEY=
```

---

## 8. REST API Reference

| Group | Method & Endpoint | Description | Auth |
|---|---|---|---|
| **Auth** | `POST /api/auth/register` · `/signup` | Register a new account | No |
| | `POST /api/auth/login` · `/signin` | Sign in with email & password | No |
| | `POST /api/auth/google` | Authenticate via Google OAuth token | No |
| | `GET /api/auth/me` | Fetch current user profile & credits | Yes |
| | `PATCH /api/auth/profile` | Update display name or email | Yes |
| | `POST /api/auth/forgot-password` · `/reset-password` | Password recovery flow | No |
| **Generation** | `POST /api/generate` | Generate image or video asset | Yes |
| | `GET /api/generate/:id` | Fetch generation metadata & status | Yes |
| **Gallery** | `GET /api/creations` | List creations (`filter`, `collection`, `search`) | Yes |
| | `PATCH /api/creations/:id` | Rename, favorite, or assign collection | Yes |
| | `POST /api/creations/:id/duplicate` | Clone an existing creation | Yes |
| | `DELETE /api/creations/:id` | Delete a creation | Yes |
| **Collections** | `GET /api/collections` · `POST` · `DELETE /:name` | Manage custom folders | Yes |
| **Credits** | `GET /api/credits/history` | View transactional credit ledger | Yes |
| | `POST /api/credits/plan` · `/topup` | Upgrade plan or adjust balance | Yes |
| **Dashboard** | `GET /api/dashboard/stats` | Aggregated studio usage analytics | Yes |
| **Uploads** | `POST /api/upload` | Multipart reference media upload (max 50MB) | Yes |

---

## 9. Project Structure

```
Forma/
├── api/index.js                # esbuild-bundled Vercel serverless entry
├── public/                     # Static showcase assets
├── scripts/                    # Verification scripts (verify-fullstack.ts)
├── server/src/
│   ├── app.ts                  # Express app & middleware pipeline
│   ├── vercel.ts               # Serverless adapter
│   ├── config/                 # env.ts & db.ts
│   ├── controllers/            # Auth, Generation, Gallery, Collections, Credits, Upload
│   ├── middleware/             # JWT auth guard, Multer upload, error handler
│   ├── models/                 # Mongoose schemas (User, Generation, Collection, etc.)
│   ├── routes/                 # Express routers
│   ├── services/               # AI adapters, Storage adapters, dual-engine dbRepository
│   └── validators/             # Request payload validation
├── src/
│   ├── components/             # AuthModal, Studio views, Skeleton loaders, Modals
│   ├── services/               # Typed API client (apiClient.ts) & generation adapter
│   ├── styles/                 # Design tokens & global stylesheet
│   └── App.tsx                 # Root application state
├── index.html                  # App shell + Google Identity Services script
├── package.json
└── vercel.json                 # Vercel build & API/SPA rewrites
```

---

## 10. Verification & Build

Run the full production build (TypeScript check + Vite frontend bundle + `esbuild` serverless bundle):

```bash
npm run build
```

Run the automated full-stack verification suite (with the server running):

```bash
npx tsx scripts/verify-fullstack.ts
```

---

## Contributing & Workflow

Contributions, issues, and feature requests are welcome. Follow standard Git branch workflow:
1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Commit changes with clear conventional messages (`feat:`, `fix:`, `docs:`).
3. Verify `npm run build` passes with zero errors before opening a Pull Request.
