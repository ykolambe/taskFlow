# TaskFlow

TaskFlow is a multi-tenant task-management SaaS. A platform owner provisions companies, and each company gets its own workspace for org hierarchy, tasks, approvals, chat, and optional AI. The app is a Next.js (App Router) server backed by Prisma and PostgreSQL, with Stripe for self-service billing, Gemini for server-side leadership briefs and Q&A, and a Progressive Web App plus a Capacitor shell for Android and iOS.

## Features

- **Platform console.** Create and enable companies, toggle modules, and issue or reset each tenant’s super-admin credentials.
- **Tenant workspaces.** Org chart from role levels and reporting lines, a team directory, and an approval queue for adding members.
- **Tasks.** Default flow is To Do → In Progress → Ready for Review → Completed. Statuses are configurable per company. Completed work can be archived. Priorities, comments, and attachments are supported.
- **Recurring tasks.** Daily, weekly (selected weekdays), or monthly. Chat and recurring access also require the matching billing add-on.
- **AI (Gemini).** An executive brief on the tenant dashboard, and LeaderGPT: natural-language Q&A grounded in tenant SQL, plus a confirm-before-create bulk task command. Keys stay on the server. If Gemini is unavailable, the brief falls back to a summary built from current metrics.
- **Billing.** Free workspaces are seat-capped. Pro signup goes through Stripe Checkout. Chat, recurring tasks, AI, and Content Studio are separate add-ons.
- **Mobile.** Installable PWA (including a per-workspace manifest) and Capacitor projects under `android/` and `ios/`. See [docs/MOBILE.md](docs/MOBILE.md).

## Architecture

```mermaid
flowchart TB
  subgraph clients [Clients]
    Web[Browser and PWA]
    Cap[Capacitor WebView]
  end

  subgraph app [Next.js App Router]
    MW["middleware.ts<br/>subdomain rewrite and session check"]
    UI["Pages: /platform and /t/slug"]
    API[Route handlers under /api]
  end

  Web --> MW
  Cap --> MW
  MW --> UI
  UI --> API
  API --> DB[(PostgreSQL via Prisma)]
  API --> Stripe[Stripe Checkout and webhooks]
  API --> Gemini[Gemini API]
  API --> Files[Uploads: local disk or S3]
  API --> Mail[Resend]
  API --> Push[Web Push]
```

Requests hit one Next.js app. `src/middleware.ts` rewrites `{slug}.ROOT_DOMAIN` onto `/t/{slug}` and checks httpOnly session cookies before protected platform and tenant routes. Tenant rows are scoped by `companyId`. Optional per-tenant runtime metadata (shared vs dedicated targets, secret refs, AI budget) lives in `TenantInfraConfig` and is applied by the provisioning job APIs, not by a second codebase.

## Tech stack

| Area | Choice |
| --- | --- |
| App | Next.js 16 (App Router), React 18, TypeScript |
| UI | Tailwind CSS |
| Data | PostgreSQL, Prisma 5 |
| Auth | bcrypt password hashes, HMAC JWTs via `jose`, httpOnly cookies |
| Billing | Stripe Checkout, signed webhooks, idempotent event records |
| AI | Gemini (`GEMINI_MODEL`, default `gemini-2.0-flash`), called only from server routes |
| Files | Local `public/` uploads or S3-compatible storage (`@aws-sdk/client-s3`) |
| Email | Resend (password reset and signup OTP) |
| Mobile | Web App Manifest, `public/sw.js`, Capacitor 8 |
| Push | `web-push` with VAPID keys |

Versions are the ones declared in `package.json` / `package-lock.json`.

## Engineering decisions

**Multi-tenancy.** One deployment serves every company. `Company.slug` is unique. Users are unique on `(email, companyId)` and `(username, companyId)`. Platform admins are a separate `platform_owners` table, not tenant users. In production, set `ROOT_DOMAIN` so `acme.yourdomain.com` rewrites to `/t/acme`. Locally, open `/t/{slug}` directly. A company can also store dedicated backend, frontend, and database targets; database passwords are secret refs, not plaintext columns.

**JWT secret enforcement.** `src/lib/jwtSecret.ts` is the only signing material for session JWTs and OTP hashing. In production it throws if `JWT_SECRET` is missing or shorter than 32 characters, so a deploy cannot silently sign sessions with the dev fallback. Outside production a missing secret uses a local fallback, and a short secret logs a warning.

**Client-exposure audit.** Anything named `NEXT_PUBLIC_*` is inlined into the browser bundle. `npm run security:audit-client` lists those touchpoints and flags API routes that may return a raw `Error.message`. The review notes, including what the browser always receives and the security headers in `next.config.ts`, are in [docs/SECURITY_CLIENT_EXPOSURE.md](docs/SECURITY_CLIENT_EXPOSURE.md).

**Stripe billing.** Self-service signup is off until `PUBLIC_SIGNUP_ENABLED=true`. `POST /api/public/checkout` creates a Checkout Session and a `PendingTenantSignup` row. `POST /api/webhooks/stripe` verifies `Stripe-Signature`, ignores duplicate event ids, fulfills the pending tenant on `checkout.session.completed`, and syncs `subscriptionStatus` on subscription updates and deletes. Free plans use `FREE_PLAN_SEAT_LIMIT` (default 5). An active Pro subscription is unlimited seats and is billed per seat in Stripe. Add-on flags on `CompanyBilling` gate chat, recurring tasks, AI, and Content Studio APIs.

## Quick start

### Prerequisites

- Node.js 18+
- PostgreSQL 14+

### 1. Install dependencies

```bash
npm install
```

### 2. Environment

```bash
cp .env.example .env
```

Set `DATABASE_URL` to a `postgresql://` or `postgres://` URL. The rest of `.env.example` is optional until you turn on that integration (Stripe, Resend, S3, Gemini, web push, provisioning). Generate a production JWT with `openssl rand -base64 48` and put it in `JWT_SECRET` (at least 32 characters).

### 3. Database

```bash
npm run db:push
npm run db:seed
```

`db:push` applies `prisma/schema.prisma`. `db:seed` creates the platform owner and the Acme demo company. Override the platform owner with `PLATFORM_EMAIL`, `PLATFORM_PASSWORD`, and `PLATFORM_NAME` before seeding. To upsert only that owner later:

```bash
npm run db:platform-owner
```

### 4. Run

```bash
npm run dev
```

The dev server listens on port 3000.

### Seed logins

These accounts exist only after `npm run db:seed`. They are local demo passwords from `prisma/seed.ts`.

| Who | URL | Email | Password |
| --- | --- | --- | --- |
| Platform owner | http://localhost:3000/platform/login | `admin@platform.com` | `Platform@123` |
| Acme super admin | http://localhost:3000/t/acme/login | `admin@acme.com` | `Admin@123` |
| Manager | same | `manager@acme.com` | `Manager@123` |
| Supervisor | same | `alex@acme.com` | `Alex@123` |
| Supervisor | same | `maria@acme.com` | `Maria@123` |
| Team member | same | `tom@acme.com` | `Tom@123` |
| Team member | same | `lisa@acme.com` | `Lisa@123` |
| Team member | same | `mike@acme.com` | `Mike@123` |

If you set `PLATFORM_EMAIL` / `PLATFORM_PASSWORD` before seeding, the platform row uses those values instead of the defaults above.

### URLs

```
http://localhost:3000/platform/login       platform owner
http://localhost:3000/platform/dashboard
http://localhost:3000/t/[slug]/login       tenant
http://localhost:3000/t/[slug]/dashboard
```

With `ROOT_DOMAIN=yourdomain.com`, middleware rewrites `https://company1.yourdomain.com/dashboard` to the `/t/company1` routes. Point `*.yourdomain.com` at the app. There is no hosted demo URL in this repo.

### Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Next.js dev server |
| `npm run build` / `npm start` | Production build and server (`prebuild` runs `prisma generate`) |
| `npm run db:push` | Push the Prisma schema |
| `npm run db:seed` | Seed platform owner and Acme demo data |
| `npm run db:platform-owner` | Upsert the platform owner from `.env` |
| `npm run db:studio` | Prisma Studio |
| `npm run db:reset` | Force-reset the schema and re-seed |
| `npm run pwa:icons` | Regenerate PWA PNGs from `public/icon.svg` |
| `npm run security:audit-client` | List `NEXT_PUBLIC_*` usage and risky API error strings |
| `npm run cap:sync` | Copy Capacitor config into `android/` and `ios/` |
| `npm run cap:open:android` / `cap:open:ios` | Open Android Studio or Xcode |

### Production

1. Set `ROOT_DOMAIN`, `JWT_SECRET` (32+ characters), and `NODE_ENV=production`.
2. Set `NEXT_PUBLIC_APP_URL` to the public origin. Behind a reverse proxy, send `X-Forwarded-Proto: https` so session cookies are marked `Secure`. `COOKIE_SECURE=true|false` overrides that. `SESSION_MAX_AGE_DAYS` defaults to 7 (maximum 365).
3. `npm run build && npm start`.
4. Apply the schema (`npm run db:push` or `prisma migrate deploy`) and seed or create the platform owner.

Platform login (`/platform/login`) is not tenant login. Platform admins live in `platform_owners`.

| Symptom | What to do |
| --- | --- |
| “Invalid credentials” on a fresh database | `npm run db:seed`, or `npm run db:platform-owner` to upsert only the platform admin |
| Password does not match `.env` | Run `npm run db:platform-owner` so the hash matches `PLATFORM_EMAIL` / `PLATFORM_PASSWORD` |
| Empty or wrong database | Confirm the server `DATABASE_URL` is the database you migrated |
| Tenant user cannot open the platform | Platform staff use `/platform/login`. Everyone else uses `/t/{slug}/login` |

### PWA and Capacitor

- Root manifest for platform pages; `GET /t/{slug}/manifest` sets `start_url` and `scope` for one workspace. Install prompts need a secure origin.
- `public/sw.js` does not cache `/t/*`, `/platform/*`, or `/api/*`, so a reopened PWA does not replay a pre-login page.
- After editing `public/icon.svg`, run `npm run pwa:icons`.
- Capacitor loads `CAPACITOR_SERVER_URL` (else `NEXT_PUBLIC_APP_URL`) in a WebView. iOS Release builds need HTTPS. Details and auth checks: [docs/MOBILE.md](docs/MOBILE.md).
- Web push setup: [docs/WEB_PUSH_DEPLOYMENT.md](docs/WEB_PUSH_DEPLOYMENT.md).

### AI and add-ons

Set `GEMINI_API_KEY` and, if you want a non-default model, `GEMINI_MODEL`.

- Executive brief: `POST /api/t/[slug]/ai/executive-brief`. Shown to super admins and level 1–2 users when the company AI add-on is on. Gemini failures return the deterministic metrics brief.
- LeaderGPT: `POST /api/t/[slug]/ai/leader-qa`. Requires the AI add-on and `aiLeaderQaEnabled` on that user (set from the team page). Answers are SQL-grounded. Bulk create is preview (`bulk_create_preview`) then explicit confirm (`confirm_bulk_create`). Hard cap 50 tasks; above 20 requires a second confirmation. Created tasks are tagged `created_via_ai_bulk`.
- Chat and recurring routes return 403 unless the module is enabled and `chatAddonEnabled` / `recurringAddonEnabled` is on.

Platform company settings can store deployment mode (`SHARED` or `DEDICATED`), runtime targets, secret refs, and a per-tenant AI budget. Related routes: `PATCH /api/platform/companies/[id]/infra`, `GET|POST /api/platform/companies/[id]/provisioning`, `POST /api/platform/provisioning/run` (platform session or `PROVISIONING_RUN_TOKEN`). `POST /api/platform/migrations/tenant-infra` backfills default infra and add-on rows for existing companies.

## Project structure

```
src/
├── middleware.ts                 # subdomain rewrite + session gate
├── app/
│   ├── platform/                 # platform owner UI
│   ├── t/[slug]/                 # tenant UI (tasks, org, team, chat, billing, …)
│   ├── signup/                   # public Free / Stripe signup
│   └── api/
│       ├── platform/             # companies, billing, provisioning
│       ├── t/[slug]/             # tenant APIs, including ai/
│       ├── public/               # checkout and signup
│       └── webhooks/stripe/      # signature-checked Stripe events
├── components/
│   ├── ui/  layout/  platform/  tenant/
├── lib/
│   ├── jwtSecret.ts              # production JWT_SECRET enforcement
│   ├── auth.ts  authCookies.ts
│   ├── stripeServer.ts  stripeCheckoutFulfillment.ts
│   ├── planEntitlements.ts
│   └── ai/                       # Gemini client, prompts, entitlements
└── types/
prisma/
├── schema.prisma
└── seed.ts
docs/                             # mobile, web push, client-exposure notes
android/  ios/                    # Capacitor native projects
public/                           # PWA assets and sw.js. avatars/, attachments/, and chat-media/ hold runtime uploads (gitignored; .gitkeep only)
scripts/                          # seed helpers, PWA icons, client audit
```
