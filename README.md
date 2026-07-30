# PR Per Hour

**Strategic communication & public relations consultancy platform**

PR Per Hour is a bilingual (English / Arabic) web platform for a strategic communication and public relations consultancy. It presents the firm’s services, converts visitors into consultation requests, and provides authenticated client booking plus an admin operations console — built as a production-ready, feature-modular product.

---

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/PHP-8.3+-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/i18n-EN%20%2F%20AR-0A7B83?style=flat-square" alt="Localization" />
  <img src="https://img.shields.io/badge/Theme-Light%20%2F%20Dark-111827?style=flat-square" alt="Themes" />
</p>

---

## Overview

| | |
| --- | --- |
| **Business** | Strategic communication, PR campaigns, training & capacity building, consulting |
| **Primary CTA** | Request a consultation |
| **Users** | Guests · Clients · Admins |
| **Locales** | English (LTR) · Arabic (RTL) |
| **Appearance** | Light · Dark · System |

The platform is designed as a **company business system**, not a marketing-only brochure site: public presentation, contact intake, registration, service discovery, consultation booking, and admin management in one product.

---

## Features

### Public website
- Premium homepage with cinematic scroll experience (CSS 3D + GSAP; no WebGL)
- Services listing and detail pages
- Contact / inquiry form
- Full bilingual UI with persistent language preference
- Light / dark / system themes with no flash on load

### Clients
- Register & login (Laravel Sanctum API tokens)
- Profile management (name / phone)
- Create, list, view, and cancel bookings
- Client dashboard overview

### Administration
- Dashboard overview
- Service categories & services CRUD (activate / deactivate, soft-delete)
- Booking management (status, meeting link, internal notes)
- Contact message inbox (status workflow, soft-delete)

### Platform foundations
- Versioned REST API (`/api/v1`) with standardized envelopes
- Feature-based modular architecture (backend + frontend)
- Rate limiting, CORS, locale headers, request correlation IDs
- Cloudflare Turnstile support for auth / contact flows
- Feature flags for deferred modules (bookings, chatbot, payments, invoices)

---

## Tech stack

| Layer | Stack |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, React Router, TanStack Query, i18next, GSAP |
| **Backend** | Laravel 13, PHP 8.3+, Sanctum, Eloquent |
| **API** | JSON REST under `/api/v1` |
| **Database** | SQLite (local default) · MySQL ready |
| **Auth** | Bearer tokens (Sanctum personal access tokens) |

Architecture rule: **the React app talks only to the Laravel API** — never to the database directly.

```
┌─────────────────┐         REST /api/v1         ┌─────────────────┐
│  React + Vite   │ ───────────────────────────► │  Laravel API    │
│  (frontend/)    │ ◄─────────────────────────── │  (backend/)     │
└─────────────────┘                              └────────┬────────┘
                                                          │
                                                     Database
```

---

## Repository structure

```text
pr-per-hour/
├── backend/          # Laravel API application
├── frontend/         # React + Vite + TypeScript SPA
├── docs/             # Architecture, APIs, UI specs, decisions
└── README.md
```

| Path | Purpose |
| --- | --- |
| `backend/app/Features/` | Domain modules (Auth, Services, Bookings, …) |
| `frontend/src/features/` | UI feature modules |
| `frontend/src/shared/` | Cross-cutting UI, API client, i18n, theme |
| `docs/` | Product & engineering documentation |

---

## Prerequisites

- **PHP** 8.3+
- **Composer** 2.x
- **Node.js** 20+ and **npm**
- **MySQL** (optional; SQLite works out of the box for local development)

---

## Quick start

### 1. Backend

```bash
cd backend
composer install
cp .env.example .env          # Windows: copy .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed           # categories; admin only if PR_ADMIN_PASSWORD is set
php artisan serve             # http://127.0.0.1:8000
```

Health check: `GET http://127.0.0.1:8000/api/v1/health`

**Admin seeder** — set in `backend/.env` before seeding:

```env
PR_ADMIN_NAME="PR Per Hour Admin"
PR_ADMIN_EMAIL=admin@example.com
PR_ADMIN_PASSWORD=your-secure-password
```

Do not commit real credentials. See [docs/DATABASE_SEEDING.md](docs/DATABASE_SEEDING.md).

**Useful local flags** (align backend + frontend):

```env
FEATURE_BOOKINGS_ENABLED=true
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

### 2. Frontend

```bash
cd frontend
cp .env.example .env          # Windows: copy .env.example .env
npm install
npm run dev                   # http://127.0.0.1:5173
```

Default API base URL:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1
VITE_FEATURE_BOOKINGS_ENABLED=true
```

| Script | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Typecheck + production build |
| `npm run typecheck` | TypeScript check |
| `npm run lint` | Oxlint |
| `npm run preview` | Preview production build |

---

## Version 1 scope

### Included
Public site · Authentication · Services & categories · Bookings · Contact messages · Client dashboard · Admin console · EN/AR localization · Theme system

### Explicitly excluded (V1)
- Online payments / gateways / checkout / webhooks
- Invoice generation & PDF billing
- Taxes, discounts, refunds, accounting
- Production AI chatbot provider
- Advanced CRM, complex calendar sync, advanced analytics
- Filament admin panel (custom admin UI is used instead)

Schema scaffolds for `payments` and `invoices` exist for future work; business features remain disabled via feature flags.

Roadmap handoffs: [Future chatbot](docs/FUTURE_CHATBOT_HANDOFF.md) · [Future payments](docs/FUTURE_PAYMENT_HANDOFF.md)

---

## Documentation

| Topic | Document |
| --- | --- |
| Architecture | [ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Project scope | [PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md) |
| Feature matrix | [FEATURE_MATRIX.md](docs/FEATURE_MATRIX.md) |
| Feature status | [FEATURE_STATUS.md](docs/FEATURE_STATUS.md) |
| API standards | [API_STANDARDS.md](docs/API_STANDARDS.md) |
| Auth API | [AUTHENTICATION_API.md](docs/AUTHENTICATION_API.md) |
| Bookings API | [BOOKINGS_API.md](docs/BOOKINGS_API.md) |
| Database schema | [DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md) |
| Local backend setup | [LOCAL_BACKEND_SETUP.md](docs/LOCAL_BACKEND_SETUP.md) |
| Frontend architecture | [FRONTEND_ARCHITECTURE.md](docs/FRONTEND_ARCHITECTURE.md) |
| Localization | [LOCALIZATION_STRATEGY.md](docs/LOCALIZATION_STRATEGY.md) |
| Contributing | [CONTRIBUTING.md](docs/CONTRIBUTING.md) |
| Decisions (ADRs) | [DECISIONS.md](docs/DECISIONS.md) |

Full index lives under [`docs/`](docs/).

---

## Security notes

- Never commit `.env` files or API secrets
- Turnstile **secret** keys stay server-side only; frontend uses the public site key
- Sanctum tokens are Bearer-based; treat them like session credentials
- Rate limiters are configured for `api`, `auth`, `contact`, and related auth flows

---

## Contributing

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) for feature folder conventions, review expectations, and documentation requirements.

Keep changes scoped. Prefer feature modules over dumping logic into `shared/`. Controllers stay thin; validation in Form Requests; business logic in Actions/Services.

---

## License

Proprietary — all rights reserved.  
Unauthorized copying, distribution, or use of this software is prohibited unless expressly permitted by the copyright holder.

---

<p align="center">
  <strong>PR Per Hour</strong><br />
  <em>Strategic communication · Public relations · Consulting</em>
</p>
