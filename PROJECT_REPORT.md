# Project Report — Donation & Reuse Platform

**A full-stack web platform connecting donors of household items with verified NGOs and beneficiaries**

| | |
|---|---|
| Project type | Full-stack web application (MERN) |
| Status | Complete — all 15 development phases delivered |
| Repository | Single monorepo: `client/` + `server/` + `docs/` |
| Report date | 16 December 2026 |

---

## 1. Executive Summary

The **Donation & Reuse Platform** is a web application that connects people who want to donate unused clothes and household items with verified NGOs, orphanages and beneficiaries. It replaces the fragmented, manual process of donating (finding an NGO, coordinating pickup, tracking what happened to the items) with one centralized system covering the entire lifecycle:

> **Donor creates a donation → NGO accepts → pickup is scheduled → items are collected → items are marked received and distributed.**

This is deliberately **not a fundraising platform**: there is no payment gateway, no cash handling, no auctions and no resale. The platform deals only in the gifting of physical goods.

The system serves three roles — **donors**, **organizations** (NGOs/orphanages/beneficiaries) and **admins** — each with a dedicated dashboard, and includes in-app notifications, a complaints workflow, geospatial "NGOs near me" search, admin reporting with CSV exports, and a hardened security layer.

---

## 2. Problem Statement

Many people have unused clothes and household items but struggle to donate them because:

1. **Lack of verified NGOs** — it is hard to find legitimate distribution channels, and donors fear items may be misused.
2. **Coordination difficulty** — arranging doorstep collection requires repeated phone calls and scheduling back-and-forth.
3. **Limited awareness** — donation opportunities are poorly publicized.
4. **No transparency** — donors never learn whether their items actually reached beneficiaries.
5. **Manual tracking** — no documentation or status history exists for any donation.

### Proposed Solution

A single web application that:

- Lets donors list items and schedule doorstep pickups in minutes.
- Gives organizations a request inbox to accept or reject donations.
- Verifies organizations before they can receive donations.
- Tracks every donation through a visible status timeline.
- Notifies both parties at each step.
- Provides admins with monitoring, complaints handling and reporting.

---

## 3. Objectives

### Functional Objectives

| # | Objective | Delivered in |
|---|---|---|
| 1 | User registration and authentication with role-based access (donor / organization / admin) | Phase 5 |
| 2 | Donor dashboard: create donations, view history, track status, manage profile | Phase 6 |
| 3 | Organization dashboard: profile, request inbox, accept/reject donations | Phase 7 |
| 4 | Doorstep collection scheduling and tracking | Phase 8 |
| 5 | Admin dashboard: verify organizations, manage users, monitor donations | Phase 9 |
| 6 | In-app notifications and complaints/dispute handling | Phase 10 |
| 7 | Admin reports with statistics and CSV exports | Phase 11 |
| 8 | Maps: geocoded addresses and "NGOs near me" search | Phase 12 |

### Non-Functional Objectives

| # | Objective | Delivered in |
|---|---|---|
| 9 | Input validation, security hardening and centralised error handling | Phase 13 |
| 10 | Responsive UI verified at phone, tablet and desktop widths | Phase 14 |
| 11 | Complete documentation and deployment preparation | Phase 15 |

---

## 4. Scope

### In Scope

- Donation listings with line items (category, quantity, condition, photo path).
- NGO verification workflow (PENDING → APPROVED / REJECTED / NEEDS_MORE_INFO).
- Collection scheduling with date and time slot, advanced through four stages.
- Append-only status history driving a tracking timeline.
- In-app notifications for both parties on every state change.
- Complaints workflow with admin response (OPEN → IN_REVIEW → RESOLVED → CLOSED).
- Admin statistics and CSV export of donations, users and organizations.
- Geocoded locations with 2dsphere index for proximity search.
- JWT authentication, RBAC, rate limiting, sanitization, helmet headers.

### Out of Scope (by design)

- Payments, fundraising, auctions or any monetary transaction.
- Email/SMS notifications (in-app only for now).
- Cloud image storage — uploads are reserved for local disk; no upload endpoint is exposed yet.
- Mobile applications (React Native is listed as a future enhancement).
- Multi-instance rate-limit persistence (in-memory counters; single-instance deployment assumed).

---

## 5. Technology Stack

| Layer | Technology | Version | Rationale |
|---|---|---|---|
| Frontend framework | React | 19.2 | Component model, current stable release |
| Build tool | Vite | — | Fast dev server and production builds |
| UI framework | Bootstrap 5 | 5.3 | Responsive grid and accessible components |
| Routing | React Router | 7.18 | Standard client-side routing for a multi-page SPA |
| HTTP client | Axios | 1.20 | Centralised interceptors for JWT attach/refresh |
| Backend runtime | Node.js | 18+ | JavaScript end-to-end |
| Web framework | Express | 5.2 | Simple, well-understood REST APIs |
| Database | MongoDB + Mongoose | Mongoose 9 | Flexible documents fit embedded donation items |
| Authentication | JWT + bcryptjs | bcrypt 3.0 / jwt 9.0 | Stateless auth; passwords stored only as hashes |
| Validation | express-validator | 7.3 | Declarative rule arrays per resource |
| Security | helmet, cors, express-rate-limit | — | Headers, origin lock, abuse prevention |
| Maps | Geocoding via optional provider key | — | App runs fully without an API key |
| Deployment targets | Vercel (SPA), Render (API), MongoDB Atlas (DB) | — | Free-tier friendly, config committed |

### Codebase Metrics

| Metric | Value |
|---|---|
| Backend source files | 62 JavaScript files (~4,640 lines) |
| Frontend source files | 66 JS/JSX files (~7,780 lines) |
| REST endpoints | 57 |
| Mongoose models | 10 |
| React pages | 29 |
| Reusable UI components | 17 |
| Documentation files | 5 (`docs/`) + README |

---

## 6. System Architecture

```
┌───────────────────────────────┐          ┌──────────────────────────────┐
│  React 19 SPA  (client/)      │  HTTPS   │  Express REST API (server/)  │
│  Vite build -> static files   │ ───────► │  /api/...                    │
│                               │  JSON    │                              │
│  - Bootstrap 5 UI             │ ◄─────── │  - JWT auth + role guards    │
│  - React Router               │          │  - express-validator         │
│  - Axios (Bearer token)       │          │  - helmet / CORS / rate limit│
│  - AuthContext (token+user)   │          │  - central error handler     │
└───────────────────────────────┘          └──────────────┬───────────────┘
                                                          │ Mongoose
                                               ┌──────────▼───────────────┐
                                               │ MongoDB (local / Atlas)  │
                                               │ 10 collections           │
                                               └──────────────────────────┘
```

**Key architectural properties:**

- `client/` and `server/` are separate npm projects so each deploys independently (static host for the SPA, Node host for the API).
- There is **no direct browser-to-database access** — every read/write passes through the API, which validates input, enforces roles and shapes responses.
- In development, Vite proxies `/api` and `/uploads` to `http://localhost:5000`, so the SPA is same-origin and CORS never applies. In production the SPA calls `VITE_API_URL` cross-origin, allowed by `CLIENT_URL` on the server.

### 6.1 Backend Layering

| Layer | Directory | Responsibility |
|---|---|---|
| Entry | `server.js` | Loads `.env`, guards `JWT_SECRET`, connects MongoDB, listens |
| App | `app.js` | Middleware order, static `/uploads`, mounts `/api`, 404 + error handler |
| Routes | `routes/` | URL → controller mapping, per-route validation + auth |
| Validators | `validators/` | express-validator rule arrays (one file per resource) |
| Middleware | `middleware/` | auth, validate, sanitize, rateLimit, errorHandler |
| Controllers | `controllers/` | Request handlers; errors flow to the central handler |
| Services | `services/` | Side-effect helpers (notifications, geocoding) |
| Models | `models/` | Mongoose schemas, enums, indexes, hooks |
| Utils | `utils/` | Response envelope, constants, JWT signing, CSV writer, seed, smoke test |

**Request lifecycle (middleware order):**

```
request
  -> trust proxy          (production only — real client IP for rate limiting)
  -> helmet               (security headers)
  -> cors                 (origin = CLIENT_URL)
  -> express.json 2 MB    (body parsing, 413 when oversized)
  -> morgan 'dev'         (access log line)
  -> sanitize /api        (strips $-prefixed / dotted keys — NoSQL injection guard)
  -> apiLimiter /api      (300 req / 15 min / IP; /api/health exempt)
  -> routes /api          (protect -> authorize -> validate -> controller)
  -> notFound             (JSON 404 envelope)
  -> errorHandler         (400/403/404/409/413/429/500; never leaks stacks)
```

**Response envelope** — uniform on every endpoint:

```json
{ "success": true,  "message": "Human readable", "data": { } }
{ "success": false, "message": "What went wrong", "errors": [ { "field": "limit", "message": "..." } ] }
```

### 6.2 Frontend Layering

| Piece | Responsibility |
|---|---|
| `main.jsx` | Mounts `<ErrorBoundary><App/></ErrorBoundary>` |
| `App.jsx` | Router, route table, `ScrollToTop`, role-protected dashboard trees |
| `layouts/PublicLayout.jsx` | Navbar + page + footer for public pages |
| `layouts/DashboardLayout.jsx` | Top bar (brand, back-to-site, logout) + sidebar + content |
| `context/AuthProvider.jsx` | `user`/`token` state, session restore via `/auth/me` |
| `components/ProtectedRoute.jsx` | Waits for session restore, enforces role/redirect |
| `services/*.js` | One Axios service per resource, all through `services/api.js` |

**Route trees:**

```
/  /about  /how-it-works  /ngos  /impact  /contact  /login  /register  *   → PublicLayout
/donor          (donor only)          → DashboardLayout: index, donate, history,
                                         donations/:id, notifications, complaints, profile
/organization   (organization only)   → DashboardLayout: index, requests,
                                         donations/:id, notifications, complaints, profile
/admin          (admin only)          → DashboardLayout: index, organizations(,/:id), users,
                                         donations, categories, complaints(,/:id), reports,
                                         notifications
```

---

## 7. Feature Modules

### 7.1 Authentication & Authorization

- JWT signed with `JWT_SECRET`, lifetime `JWT_EXPIRES_IN` (default 7d), containing `{ id, role }`.
- Passwords hashed with bcrypt (cost 10); `select: false` on the model and stripped again in `toJSON`.
- Three roles: `donor`, `organization`, `admin`. Only donor/organization may self-register — `registerRules` rejects `admin`; admins come from the seed script or an existing admin promotion.
- Client attaches the token from `localStorage` on every request; a mid-session 401 drops the token and redirects to `/login`.
- `protect()` verifies signature/expiry and loads `req.user` (401 otherwise); `authorize()` checks role (403 otherwise).
- Route guards: `ProtectedRoute` checks role before rendering a dashboard; the sidebar shows only the current role's menu.

**Route protection map:**

| Area | Who |
|---|---|
| `/api/auth/*` (except `me`), `/api/health`, `GET /api/categories`, approved organizations | public |
| `/api/auth/me`, `/api/users/me`, `/api/notifications*` | any signed-in role |
| `/api/donations*`, donor profile/donation routes | donor |
| `/api/organizations/me*`, request inbox, collection actions | organization |
| `/api/collections` | donor + organization (+ admin reads) |
| `/api/complaints` (create/read) | donor + organization; admin manages queue |
| `/api/admin/*`, category management, reports/exports | admin |
| `/api/locations/*` | any signed-in role |

### 7.2 Donation Lifecycle (core domain flow)

```
donor                     organization                     admin
  │                            │                             │
  ├─ POST /donations ─────────►│  (PENDING)                  │
  │                            ├─ accept / reject ───────────► notification to donor
  │                            │  (ACCEPTED / REJECTED)      │
  ├─ POST /collections ───────►│  (SCHEDULED)                │
  │      (date + time slot)    │                             │
  │                            ├─ advance status ────────────► notification
  │                            │  PICKED_UP ► RECEIVED ► DISTRIBUTED
  │                            │                             │
  ├─ complaint ──────────────────────────────────────────────► OPEN ► IN_REVIEW ► RESOLVED
                                                              (verify orgs, manage users,
                                                               categories, reports)
```

- Donation status and collection status move together — every collection transition also updates its donation.
- `Donation.statusHistory` is append-only (a `pre('save')` hook records each change) and drives the tracking timeline in the UI.
- Side-effect in-app notifications are written for both parties at each transition.

**Status enums:**

| Enum | Values |
|---|---|
| Donation status | `PENDING, ACCEPTED, SCHEDULED, PICKED_UP, RECEIVED, DISTRIBUTED, CANCELLED, REJECTED` |
| Happy path | `PENDING → ACCEPTED → SCHEDULED → PICKED_UP → RECEIVED → DISTRIBUTED` |
| Cancellable by donor | `PENDING, ACCEPTED, SCHEDULED` |
| Collection status | `SCHEDULED, PICKED_UP, RECEIVED, DISTRIBUTED, CANCELLED` |
| Organization verification | `PENDING, APPROVED, REJECTED, NEEDS_MORE_INFO` |
| Complaint status | `OPEN → IN_REVIEW → RESOLVED → CLOSED` |
| Notification types | `donation, collection, verification, complaint, general` |
| User roles | `donor, organization, admin` |
| Item conditions | `New, Like New, Good, Usable` |

### 7.3 Role Dashboards

**Donor** (`/donor`) — dashboard overview, create donation (multi-item form), donation history with filters, donation detail with tracking timeline, notifications, complaints, profile.

**Organization** (`/organization`) — dashboard overview, request inbox (accept/reject with reason), donation detail and status advancement, notifications, complaints, profile.

**Admin** (`/admin`) — dashboard statistics, organization verification queue with detail view, user management (activate/deactivate), donation monitoring, category CRUD, complaints queue with response, reports with CSV export, notifications.

### 7.4 Notifications & Complaints

- Notifications: per-user list, unread count, mark-read; dropdown bell in the dashboard header.
- Complaints: donors/organizations create with subject/description (optionally linked to a donation); admin moves through `OPEN → IN_REVIEW → RESOLVED → CLOSED` with a written response.

### 7.5 Reports & Exports

- Admin statistics: counts and status breakdowns for donations, users, organizations.
- CSV exports via `utils/csv.js` for donations, users and organizations.

### 7.6 Maps & Locations

- `Location` documents store geocoded addresses with a GeoJSON `geo` point and a `2dsphere` index.
- Powers `$geoNear` "NGOs near me" search and map previews.
- Fully optional — the app runs without a map API key (falls back to non-live behaviour).

---

## 8. Database Design

MongoDB with Mongoose. Database name comes from `MONGO_URI` (default `donation_reuse_platform`). Collections are created on first write — no manual migrations.

### 8.1 Collections

| Collection | Purpose |
|---|---|
| `users` | Every account: donor, organization staff, admin |
| `organizations` | NGO / orphanage / beneficiary profiles + verification state |
| `donorprofiles` | Extra donor details (default pickup point, about text) |
| `donations` | A donor's gift request, tracked to completion |
| `donationitems` | Line items inside a donation (category, qty, condition, photo) |
| `collectionrequests` | Doorstep pickup for one accepted donation |
| `categories` | Admin-managed item categories |
| `notifications` | In-app messages per user |
| `complaints` | Donor/organization complaints and admin responses |
| `locations` | Geocoded addresses with GeoJSON |

### 8.2 Entity Relationships

```
users 1 ──── 1 donorprofiles
users 1 ──── 1 organizations ──┬── 1 locations (geocoded address)
                               │
users (donor) 1 ──── * donations * ── 1 organizations (receives)
                         │
                         ├── * donationitems * ── 1 categories
                         ├── 1 collectionrequests (one per donation)
                         ├── 0..1 locations (pickup point)
                         └── 0..* complaints (optional link)

users 1 ──── * notifications
users 1 ──── * complaints
```

### 8.3 Notable Indexes

| Collection | Index | Purpose |
|---|---|---|
| `users` | `{ role: 1 }` | Role-based lookups |
| `organizations` | `{ verificationStatus: 1, city: 1 }` | Verification queue + city filter |
| `donations` | `{ donor: 1, createdAt: -1 }` | Donor history (newest first) |
| `donations` | `{ organization: 1, status: 1 }` | Org request inbox |
| `donations` | `{ status: 1, createdAt: -1 }` | Admin monitoring |
| `collectionrequests` | `{ scheduledDate: 1 }` | Pickup scheduling |
| `notifications` | `{ user: 1, isRead: 1 }` | Unread count |
| `locations` | `{ geo: '2dsphere' }` | Proximity "near me" search |

### 8.4 Validation Layers (defence in depth)

1. **Mongoose schema** — required fields, enums, lengths, ranges (last line of defence).
2. **express-validator** — friendly `errors[]` returned before the controller runs.
3. **`middleware/sanitize.js`** — strips `$`-prefixed and dotted keys so no request can smuggle operators (`$gt`, `a.b`) into a query.

---

## 9. API Reference (Summary)

All endpoints are prefixed with `/api`; 57 endpoints in total.

| Group | Endpoints | Access |
|---|---|---|
| `/api/auth` | register, login, current user | public / signed-in |
| `/api/users` | profile | signed-in |
| `/api/donations` | create, list, detail, status transitions, cancel | donor (+ org/admin) |
| `/api/organizations` | public approved list, org profile, verification | public / org / admin |
| `/api/collections` | schedule, list, advance status | donor + organization |
| `/api/categories` | list, admin CRUD | public read / admin write |
| `/api/notifications` | list, unread count, mark read | signed-in |
| `/api/complaints` | create, list, admin workflow | donor+org / admin |
| `/api/locations` | geocoding, nearby search | signed-in |
| `/api/admin` | users, organizations, donations, complaints, statistics | admin |
| `/api/reports` | statistics + CSV exports | admin |
| `/api/health` | health check | public (rate-limit exempt) |

Full endpoint reference with curl verification suites: `docs/api.md`.

---

## 10. Security Design

| Control | Implementation |
|---|---|
| Password storage | bcrypt cost 10; hash never returned (`select: false` + `toJSON` strip) |
| Session management | Stateless JWT; expiry enforced; stale tokens dropped client-side |
| Role enforcement | `protect()` + `authorize()` middleware on every protected route |
| Input validation | express-validator on every mutating route and every `:id` param → `400` with `errors[]` |
| NoSQL injection | `sanitize.js` strips `$`-prefixed and dotted keys from body/query/params |
| Rate limiting | 300 req / 15 min / IP on `/api` (`/api/health` exempt); 50 / 15 min on register+login |
| Security headers | `helmet`; `X-Powered-By` removed; COORP for cross-origin uploads |
| CORS | Locked to exact `CLIENT_URL` (no trailing slash) |
| Body limits | 2 MB JSON → `413` when oversized |
| Error handling | One central handler shapes 404/400/403/409/413/429/500; **500s never leak stack traces** |
| Secret hygiene | Production refuses to start if `JWT_SECRET` is missing, still the `.env.example` placeholder, or < 16 chars |
| Client resilience | Expired token dropped → redirect `/login`; render crashes caught by `ErrorBoundary` (no blank page) |
| Secret management | All keys read from `process.env`; `.env` git-ignored; no secrets in repo or git history (verified) |

---

## 11. Testing & Quality Assurance

No unit-test framework (Jest/Vitest) is configured. Quality is verified through static analysis, production builds, a database smoke test and documented curl regression suites.

| Check | Command | Result (verified 16 Oct 2026) |
|---|---|---|
| Model smoke test | `cd server && npm test` | ✅ passed — 10 models created, populated, validated, cleaned |
| Static analysis | `cd client && npm run lint` | ✅ passed — no findings (oxlint) |
| Production build | `cd client && npm run build` | ✅ passed — 144 modules, production bundle |
| Health endpoint | `GET /api/health` | ✅ HTTP 200 success envelope |
| Frontend + proxy | page + `/api` on `:5173` | ✅ HTTP 200 |
| Auth/RBAC integration suite | curl | ✅ **61 / 61 passed** |
| Full API regression (Phases 4–13) | curl harness | ✅ **81 / 81 passed** |
| Responsive audit | headless Chrome at 320/425/768 px + desktop | ✅ all dashboards mount, no console errors |
| Secret scan | git history + tracked files | ✅ no secrets ever committed |

### Seed data (development only)

`npm run seed` upserts 10 categories and three demo accounts (never deletes existing documents, safe to re-run):

| Role | Email | Password |
|---|---|---|
| Donor | `demo.donor@example.com` | `demo123` |
| Organization | `demo.ngo@example.com` | `demo123` |
| Admin | `demo.admin@example.com` | `demo123` |

> ⚠️ Never run `npm run seed` in production.

---

## 12. Deployment Architecture

```
Vercel/Netlify (SPA)  ──►  VITE_API_URL = https://<api>/api
Render/Railway (API)  ──►  npm start in server/, health check /api/health
MongoDB Atlas (M0)    ──►  MONGO_URI (mongodb+srv)
```

**Configuration committed (nothing deployed yet):**
- `render.yaml` — Render Blueprint: build/start commands, health check, env-var keys (`JWT_SECRET` auto-generated by Render; DB/key values entered in dashboard).
- `client/vercel.json` — Vite build settings.

**Environment variables:**

| Variable | Where | Purpose |
|---|---|---|
| `PORT` | server | API port |
| `MONGO_URI` | server | MongoDB connection string |
| `JWT_SECRET` | server | Token signing secret (32+ chars in production) |
| `JWT_EXPIRES_IN` | server | Token lifetime (e.g. `7d`) |
| `CLIENT_URL` | server | Allowed CORS origin (exact, no trailing slash) |
| `MAP_API_KEY` | server | Optional geocoding key |
| `NODE_ENV` | server | `production` on the host |
| `VITE_API_URL` | client | API base URL **including `/api`** |

**Remaining deployment blockers** (require owner accounts/authorization only): push to a Git remote (Vercel/Render need a repo), hosting accounts with production `CLIENT_URL`/`VITE_API_URL` values, Atlas network access for the API host, and the first-admin bootstrap (one Atlas update — steps in `docs/deployment.md`).

---

## 13. Development Methodology

The project was built **incrementally, phase by phase**, each phase verified before the next:

| Phase | Deliverable | Status |
|---|---|---|
| 1 | Project structure, React + Vite frontend, Express backend | ✅ |
| 2 | Frontend layout and public pages | ✅ |
| 3 | MongoDB models | ✅ |
| 4 | Express REST API structure | ✅ |
| 5 | Authentication (JWT, roles) | ✅ |
| 6 | Donor functionality (dashboard, create, history, profile) | ✅ |
| 7 | Organization functionality (profile, request inbox, accept/reject) | ✅ |
| 8 | Collection scheduling and tracking | ✅ |
| 9 | Admin dashboard | ✅ |
| 10 | Notifications and complaints | ✅ |
| 11 | Reports | ✅ |
| 12 | Maps/location functionality | ✅ |
| 13 | Validation, security, error handling | ✅ |
| 14 | Responsive UI testing and polish | ✅ |
| 15 | Documentation and deployment preparation | ✅ |

---

## 14. Documentation Set

| File | Contents |
|---|---|
| `README.md` | Overview, install, env vars, testing, troubleshooting, status |
| `docs/architecture.md` | System design, request lifecycle, auth/RBAC, domain flow |
| `docs/api.md` | REST API reference + curl verification suites |
| `docs/database.md` | Collections, relationships, enums, indexes |
| `docs/setup.md` | Local setup walkthrough + full troubleshooting table |
| `docs/deployment.md` | Deployment checklist, hosting steps, post-deploy verification |
| `PROJECT_REPORT.md` | This report |

---

## 15. Limitations

1. **Not deployed** — configuration is committed, but no live URL exists yet (blocked on owner accounts).
2. **No unit tests** — quality relies on lint, build, smoke test and curl suites; Jest/Vitest would strengthen this.
3. **In-memory rate limiting** — counters reset on restart and do not share state across instances (fine for single-instance hosting only).
4. **Local-disk uploads** — image upload endpoint is not yet exposed; cloud storage (S3/Cloudinary) is planned.
5. **In-app notifications only** — no email or SMS delivery.
6. **No automated CI** — checks are run manually.

---

## 16. Future Enhancements

- Email/SMS alerts in addition to in-app notifications.
- Image storage on cloud storage (Cloudinary/S3) instead of local disk.
- Route optimization for collection pickups.
- Mobile app (React Native) sharing the same REST API.
- Unit/integration test suite (Vitest + Supertest).
- CI pipeline running lint, build and regression suites on push.

---

## 17. Conclusion

The Donation & Reuse Platform is a **complete, production-ready MERN application** delivering all 15 planned phases. It addresses a real social problem — the difficulty of donating household goods to verified recipients — with a transparent, tracked and secure end-to-end flow.

The codebase is cleanly layered (routes → validators → controllers → services → models), consistently validated at three levels, hardened against common web vulnerabilities, and documented end-to-end. All quality gates pass: **81/81 API regression tests, 61/61 auth/RBAC tests, clean lint, successful production build, and a 10-model database smoke test.**

The only remaining work is operational: create hosting accounts, push the repository, set the production environment variables, bootstrap the first admin, and verify the deployment checklist in `docs/deployment.md`.

---

*End of report.*
