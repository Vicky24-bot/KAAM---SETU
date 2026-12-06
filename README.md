# KAAM-SETU

**Tagline:** *"Har Hunar Ki Pehchaan. Har Worker Ko Kaam."*  
**Mission:** Making Every Skill Visible. Connecting Every Worker to Opportunity.

KAAM-SETU is a full-stack digital professional identity and opportunity ecosystem built for India's skilled and semi-skilled workforce (electricians, plumbers, carpenters, painters, masons, welders, HVAC technicians, and contractors).

---

## Core Capabilities

- **Digital Worker Identity & QR ID Cards:** Every worker receives a permanent `KS-XXXXXXXX` Worker ID, a public profile route (`/worker/:workerCode`), and a downloadable/printable QR Digital ID Card.
- **Portfolio & Evidence Showcase:** Workers upload photos, videos, and before-and-after project shots stored in access-controlled Supabase Storage buckets, clearly separating self-uploaded evidence from platform-confirmed jobs.
- **Intelligent Discovery & Map View:** Real PostgreSQL-backed search, multi-filter discovery (trade, skill, city, experience, availability, verified-only), sorting, optional geolocation distance calculation, and interactive OpenStreetMap views via Leaflet.
- **Complete Job Marketplace:** Customers post jobs, review applicants, run transparent weighted AI Job-to-Worker matching, shortlist/accept workers, confirm job completion, and leave verified reviews.
- **Trust & Admin Verification Console:** Strict differentiation between `Unverified`, `Verification Pending`, `Verified`, and `Verification Rejected`, backed by private document storage and signed admin URLs.
- **AI Engine + Multilingual Voice Onboarding (EN / HI / MR):**
  - Full interface translation dictionary in English, हिन्दी (Hindi), and मराठी (Marathi).
  - Browser speech recognition (`en-IN`, `hi-IN`, `mr-IN`) with editable transcript and manual fallback.
  - Server-side Supabase Edge Function (`kaamsetu-ai`) supporting Google Gemini 2.5 Flash plus a documented deterministic fallback when `GEMINI_API_KEY` is not yet configured.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS v4, Framer Motion, Lucide React, `qrcode.react`, `react-leaflet` + OpenStreetMap
- **Backend:** Supabase (PostgreSQL, Auth, Storage, Edge Functions, Row Level Security)
- **AI:** Google Gemini API (via server-side Supabase Edge Function `kaamsetu-ai`) with deterministic fallback

---

## Environment Setup

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Fill in your Supabase project values (safe browser-side keys only):
   ```env
   VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
   ```
   > **Security Note:** Never place `SUPABASE_SERVICE_ROLE_KEY`, `sb_secret_*`, or `GEMINI_API_KEY` in `.env` or any `VITE_*` variable.

---

## Database Migrations & Supabase Setup

All SQL migrations live in `supabase/migrations/`:

1. `0001_extensions_and_core_schema.sql` — Extensions (`pg_trgm`, `unaccent`), `private` schema, and all 14 normalized tables with UUID PKs, foreign keys, check constraints, FTS `tsvector` columns, and indexes.
2. `0002_rls_policies_and_triggers.sql` — RLS enabled on all 14 tables, `private.is_admin()` & `private.current_worker_id()`, auth signup bootstrap trigger (`handle_new_user`), privilege-escalation guards, workflow triggers, notification triggers, and safe RPCs.
3. `0003_storage_and_seed_skills.sql` — Storage buckets (`avatars`, `portfolio-media`, `verification-docs`), folder-scoped Storage RLS policies, and 45 seeded multilingual Indian trade skills.
4. `0004_move_triggers_to_private_schema.sql` — Moves internal trigger functions into `private` schema to prevent direct Data API RPC exposure.
5. `0005_tighten_table_grants.sql` — Explicit least-privilege `GRANT` statements for `anon` and `authenticated`.
6. `0006_fix_jobs_rls_recursion.sql` — Breaks mutual RLS cycle between `jobs` and `job_applications` via `private.is_job_owner()`.
7. `0007_fix_internal_work_history_guard.sql` — Permits trusted internal application-completion trigger to insert verified `work_history` entries.

If setting up a fresh Supabase project via CLI:
```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

---

## Google Gemini AI Integration (Server-Side)

The Edge Function `supabase/functions/kaamsetu-ai/index.ts` handles all 5 AI features:
1. `profile_generator` — Extracts structured worker profile fields from English, Hindi, or Marathi text/voice input.
2. `job_matching` — Computes transparent weighted match percentages (0–100%) and explains matches/gaps.
3. `job_recommendations` — Ranks open jobs for a worker's profile.
4. `portfolio_assistant` — Polishes project titles, descriptions, and summaries.
5. `worker_assistant` — Multilingual onboarding and usage guide.

### Configuring `GEMINI_API_KEY`
Set the key as a **server-side Edge Function secret** (never in frontend `.env`):
- Via Supabase Dashboard: **Edge Functions -> Secrets -> Add `GEMINI_API_KEY`**
- Or via Supabase CLI:
  ```bash
  supabase secrets set GEMINI_API_KEY="your_gemini_api_key"
  supabase functions deploy kaamsetu-ai --no-verify-jwt
  ```
Until `GEMINI_API_KEY` is configured, the Edge Function automatically uses the documented deterministic fallback so all workflows remain functional without fabricating credentials.

---

## Local Development & Verification

```bash
# Install dependencies
npm install

# Run TypeScript check
npm run typecheck

# Start Vite dev server
npm run dev

# Build production bundle
npm run build

# Run live Supabase & Edge Function API verification
node scripts/test_live_endpoints.mjs
```

---

## Creating an Admin Account

For security, public registration only permits `worker` and `customer` roles (any tampered signup metadata attempting `role: "admin"` is automatically coerced to `customer` in PostgreSQL).

To designate an administrator:
1. Register a standard user via `/register/customer` (or create a user in Supabase Auth).
2. Run this SQL in Supabase SQL Editor:
   ```sql
   update public.profiles
   set role = 'admin'
   where email = 'your-admin-email@example.com';
   ```
3. Sign in at `/login` — you will be redirected automatically to `/admin/dashboard`.

---

## Testing Checklist (End-to-End Workflows)

- **Workflow A (Worker):** Register -> Verify Email / Login -> Edit Profile (or Voice Onboarding) -> Add Skills -> Upload Portfolio Project -> Generate/Download QR Card -> Browse Jobs -> Apply -> Track Application.
- **Workflow B (Customer):** Register -> Login -> Search Workers -> View Public Profile -> Post Job -> View Applicants & AI Match Scores -> Shortlist -> Accept -> Confirm Work Completed -> Submit Verified Review.
- **Workflow C (AI & Voice):** Speak/enter statement in Marathi/Hindi/English -> Generate Draft -> Edit & Approve -> Save to Profile.
- **Workflow D (Admin):** Login -> Open Verification Queue -> Inspect Private Signed Document -> Approve or Reject -> Verify worker badge & notification update.

---

## Deployment

- **Frontend:** Deploy `dist/` to Vercel, Netlify, or Cloudflare Pages (`npm run build` -> output `dist`). Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in hosting environment settings.
- **Auth Redirects:** Add your deployed domain URLs (e.g., `https://your-domain.vercel.app/**`) to Supabase Dashboard -> **Authentication -> URL Configuration -> Redirect URLs**.
