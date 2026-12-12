# AGENTS.md: how to build RateMe

Instructions for coding agents (and humans) working in this repository.

1. Read [PROJECT.md](PROJECT.md) first. It defines what RateMe is. This file defines how to build it.
2. If the two disagree, PROJECT.md wins on product behaviour; this file wins on technical choices. Flag the conflict
   in your PR description.
3. Build in the milestone order in section 8. Do not start a milestone until the previous one meets its "done when".

---

## 1. Stack (decided)

| Layer | Choice | Notes |
| --- | --- | --- |
| Frontend | **Vite + React + TypeScript**, installable **PWA** | Already scaffolded at the repo root (moves to `web/` in M0). |
| Backend | **FastAPI** (Python 3.12+) | All business logic and all writes go through the API. |
| Database | **Supabase Postgres** with PostGIS | Schema managed with Supabase CLI SQL migrations. |
| Auth | **Supabase Auth, email only** (magic link and 6-digit email code) | Phone OTP comes later. Do not build it, but do not block it. |
| File storage | **Supabase Storage** | Private buckets plus one public bucket for processed public photos. |

Out of scope for code: ODPC registration and other legal filings (the owner handles them). Payments, audio, video,
native apps and phone sign-in are out of scope for the MVP.

### Supporting libraries (defaults; change only with a reason in the PR)

- **Frontend:** `@supabase/supabase-js` (auth session only), React Router, TanStack Query, `vite-plugin-pwa`
  (Workbox), Leaflet + `react-leaflet` with OpenStreetMap tiles, `i18next` + `react-i18next` (English first, Swahili
  strings ready), `browser-image-compression` for photos, `openapi-typescript` for API types. Vitest + Testing
  Library for tests; Playwright for end-to-end tests.
- **Backend:** FastAPI, Pydantic v2, `pydantic-settings`, SQLAlchemy 2 (async) with `asyncpg`, PyJWT (with JWKS) for
  token checks, `supabase` Python client for Storage, Pillow + OpenCV (face detection) for photo processing,
  `slowapi` or equivalent for rate limits. `uv` for dependency management, `ruff` for lint/format, `mypy` for types,
  `pytest` + `httpx` for tests.
- **Package manager (web):** `bun` (the scaffold has `bun.lock`). Do not add a second lockfile.

---

## 2. Architecture rules

```
Browser (PWA) ──supabase-js──▶ Supabase Auth   (sign in, get access token)
      │
      └──HTTPS + Bearer token──▶ FastAPI /v1/* ──SQL──▶ Supabase Postgres (+PostGIS)
                                       │
                                       └──service key──▶ Supabase Storage (signed upload/download URLs)
                                       └──jobs table──▶ worker (photo processing, retention, stats)
```

- The frontend uses Supabase **only for authentication**. It never reads or writes tables or buckets directly,
  except uploading a file to a **signed upload URL** the API issued.
- FastAPI verifies the Supabase access token on every authenticated request (JWKS from
  `${SUPABASE_URL}/auth/v1/.well-known/jwks.json`, check `aud`, `exp`, `iss`). The token's `sub` is the user id.
- FastAPI connects to Postgres with `DATABASE_URL`. Enable **Row Level Security on every table** with no policies
  for `anon`/`authenticated`, so the public Supabase key cannot reach data even if someone tries. RLS is a safety net;
  authorisation logic lives in the API and is tested there.
- The Supabase **service role / secret key** and `DATABASE_URL` exist only on the backend. Never in `web/`, never in
  a `VITE_` variable, never committed.
- A `profiles` row is created for each new auth user by a Postgres trigger on `auth.users`.
- Background work (photo processing, held-note expiry, stats refresh) uses a `jobs` table and a worker process
  (`python -m app.worker`) that polls it with `SELECT … FOR UPDATE SKIP LOCKED`. No extra queue service in the MVP.

---

## 3. Repository layout (target)

The repo currently holds a plain Vite + React + TS scaffold at the root. **Milestone M0 moves it into `web/`.**

```
rateme/
├── PROJECT.md            product plan (what and why)
├── AGENTS.md             this file (how)
├── README.md             short human intro + quick start
├── web/                  Vite + React + TS PWA
│   ├── src/
│   │   ├── app/          router, providers, layout
│   │   ├── features/     one folder per feature: auth, businesses, rating, reviews, votes, claims, owner, moderation, account
│   │   ├── components/   shared UI (EmojiPicker, MoodMix, HandleLink, PhotoPicker…)
│   │   ├── lib/          api client (generated types), supabase client, i18n, utils
│   │   └── locales/      en.json, sw.json
│   ├── public/           icons, manifest assets
│   └── tests/e2e/        Playwright
├── api/                  FastAPI service
│   ├── app/
│   │   ├── main.py       app factory, routers, CORS
│   │   ├── config.py     Settings (pydantic-settings)
│   │   ├── auth.py       JWT verification, current_user, role checks
│   │   ├── db.py         async engine/session
│   │   ├── routers/      businesses.py, ratings.py, private_notes.py, media.py, votes.py, claims.py, owner.py, moderation.py, account.py
│   │   ├── services/     handles.py, scoring.py, people_check.py, text_filter.py, duplicates.py, media_pipeline.py, rate_limits.py
│   │   ├── schemas/      Pydantic request/response models (public vs owner vs moderator models are separate classes)
│   │   └── worker.py     jobs runner
│   ├── tests/
│   └── pyproject.toml
├── supabase/
│   ├── config.toml
│   ├── migrations/       timestamped SQL migrations
│   └── seed.sql          emoji scale, categories, touchpoints, reserved handles, demo Nairobi businesses
└── .github/workflows/    CI (lint, typecheck, tests for web and api)
```

---

## 4. Local setup

Prerequisites: Bun, Python 3.12+, `uv`, Docker (for local Supabase), Supabase CLI.

```bash
# database + auth + storage (local)
supabase start                 # prints local URL, anon/publishable key, service key, DB URL
supabase db reset              # applies migrations + seed.sql

# backend
cd api
cp .env.example .env           # fill from `supabase status`
uv sync
uv run uvicorn app.main:app --reload --port 8000
uv run python -m app.worker    # in another terminal

# frontend
cd web
cp .env.example .env.local
bun install
bun run dev                    # http://localhost:5173
```

Local email sign-in: Supabase's local stack captures emails in its mail inbox UI (Inbucket/Mailpit, URL shown by
`supabase status`). Use it to read magic links and codes.

### Environment variables

`web/.env.local` (all public, safe in the browser):

| Var | Example | Purpose |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | `http://127.0.0.1:54321` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | `eyJ…` / `sb_publishable_…` | Public (anon/publishable) key, auth only |
| `VITE_API_URL` | `http://localhost:8000` | FastAPI base URL |
| `VITE_MAP_TILE_URL` | `https://tile.openstreetmap.org/{z}/{x}/{y}.png` | Map tiles |

`api/.env` (secret, never committed):

| Var | Purpose |
| --- | --- |
| `DATABASE_URL` | `postgresql+asyncpg://…` connection string |
| `SUPABASE_URL` | Project URL (JWKS, Storage) |
| `SUPABASE_SERVICE_ROLE_KEY` | Service/secret key for Storage signed URLs. Backend only. |
| `SUPABASE_JWT_AUDIENCE` | Usually `authenticated` |
| `CORS_ORIGINS` | Comma-separated, e.g. `http://localhost:5173` |
| `RATING_COOLDOWN_DAYS` | Default `30` (A10) |
| `HELD_NOTE_RETENTION_DAYS` | Default `365` (A9) |
| `MAX_PHOTOS_PER_RATING` | Default `4` |
| `PUBLIC_TEXT_MAX_CHARS` | Default `500` |
| `ENV` | `local` / `staging` / `production` |

Keep `.env.example` files in sync whenever you add a variable. Add `.env`, `.env.local` and `supabase/.temp` to
`.gitignore`.

---

## 5. Conventions

### General
- Small PRs, one milestone step at a time. Each PR says which milestone and which PROJECT.md sections it implements.
- No product decisions in code that PROJECT.md lists as open questions or assumptions without making them
  configurable (env var or seed data) and calling them out in the PR.
- All user-facing strings go through i18n keys (`en.json`; add the same key to `sw.json`, English text as a
  placeholder is fine).

### Database
- Every schema change is a new SQL file in `supabase/migrations/` (`supabase migration new <name>`). Never edit an
  applied migration.
- `snake_case`, plural table names, `uuid` primary keys (`gen_random_uuid()`), `created_at timestamptz default now()`.
- Enable RLS on every new table in the same migration.
- Use PostGIS `geography(Point, 4326)` for locations with a GiST index. Use `pg_trgm` for name similarity.
- Handles: store lowercase in a `citext` or lowercase-checked `text` column with a unique index; validate with
  `^[a-z0-9](?:[a-z0-9]|-(?=[a-z0-9])){2,29}$`.
- Faces, mood groups, scores, categories and touchpoints are **seed data**, never enums hard-coded in app logic.

### API
- All routes under `/v1`. JSON only. Errors as `{"error": {"code": "snake_case", "message": "…"}}`.
- Separate Pydantic response models for public, owner and moderator views. A public model must not contain
  `user_id`, private notes, touchpoint data or original media paths. Do not return ORM rows directly.
- Business lookup by handle: `GET /v1/b/{handle}`. If the handle is in `handle_redirects`, respond with the
  canonical handle so the client can redirect.
- Pagination: cursor-based (`?cursor=&limit=`), default 20, max 50.
- Generate the OpenAPI schema and frontend types (`bun run gen:api`) whenever routes change; commit the result.

### Frontend
- Mobile-first, works on a low-end Android over 3G: keep the initial JS bundle small (target under 200 KB gzipped),
  lazy-load map and owner/moderator areas, no autoplay, thumbnails first, "data saver" setting.
- Routes: `/` (search + near me), `/:handle` (business page, e.g. `/nairobinationalpark`), `/:handle/rate`,
  `/add`, `/me`, `/owner/:handle`, `/mod`. Reserve app route names (`add`, `me`, `owner`, `mod`, `login`, `about`,
  `terms`, `privacy`, `api`, …) in `reserved_handles` so no business can take them.
- The emoji picker shows the face **and** its label, large tap targets (≥ 48 px), and posting needs one tap after the
  face is picked.
- Accessibility: every face has an accessible label; colour is never the only signal in the mood mix.

### Code style
- Web: TypeScript strict, Oxlint (`bun run lint`), Prettier-compatible formatting.
- API: `ruff check`, `ruff format`, `mypy app` clean. Type hints everywhere.

---

## 6. Testing

Run before every push:

```bash
cd web && bun run lint && bun run typecheck && bun run test
cd api && uv run ruff check && uv run mypy app && uv run pytest
```

- API tests run against the local Supabase database (`supabase start`), in transactions rolled back per test, or a
  fresh schema from migrations in CI.
- **Required privacy tests** (must exist and pass from M4 on):
  - No public endpoint ever returns a private note, a touchpoint rating, a reviewer `user_id`/email, or a private
    or unprocessed media URL. Write a test that crawls every public route's response for these fields.
  - Owner endpoints return private notes only to verified members of that business, and never include the author.
  - A user cannot read another user's account export.
- Required behaviour tests: handle validation and redirects, duplicate detection, 30-day rating cooldown, one vote
  per user per review, downvotes never hide a review, votes never change the mood mix, reports with high-risk reasons
  hide immediately, every moderator action writes a log row.
- Frontend: unit tests for EmojiPicker, MoodMix, people-mention warning; one Playwright happy path per milestone
  (e.g. sign in → add business → rate → see mood mix).
- CI (M0) runs lint, typecheck and tests for both apps on every PR.

---

## 7. Guardrails (do not break these)

1. **Staff feedback is private.** Touchpoint ratings and private notes are visible only to verified members of that
   business, and to moderators handling a report. Never in public pages, search, share cards, sitemaps, public
   counts by touchpoint, logs, analytics or error messages. The only public trace is the total held count.
2. **No people by name.** There is no entity for a staff member. Never add a "rate a person" feature, name fields
   for staff, or staff photos. Run the people-mention check on all public text.
3. **Reviewers are anonymous.** Businesses never see who wrote a rating or note unless the reviewer opted in for that
   note. Public pages never show emails. Reviewer display names are off by default.
4. **Votes rank, never remove.** "Not my experience" only lowers order. Only moderation hides or deletes content.
   Votes never affect the mood mix or rank score.
5. **Money never touches ratings.** No paid feature may change, hide or reorder public ratings.
6. **Handles belong to pages.** Creating a page gives a user no rights over it. Old handles redirect forever.
   Reserved handles are moderator-assigned only.
7. **Media is safe before it is public.** Photos are `processing` until EXIF is stripped, faces are blurred and
   content checks pass. Originals stay in a private bucket. A face that cannot be blurred moves the photo to private.
8. **Secrets stay server-side.** Service key, DB URL and any third-party keys only in `api/` environment. Nothing
   secret in `VITE_*`, the repo, logs or client bundles.
9. **Collect the minimum.** Email (and later phone) plus what users post. No national ID, no contact list access,
   no precise location stored for users (only the business pin; "Near me" uses the location in the request only).
10. **Everything moderated is logged.** Every hide, restore, merge, claim decision, vote reset and data request
    writes an append-only `moderation_actions` row.
11. **Users can leave.** Delete-my-account removes the profile, anonymises or deletes their ratings per the privacy
    policy, deletes their media and private notes, and is tested.
12. **Stay in scope.** No phone OTP, audio, video, payments, social features or native apps until the owner says so.
    Leave clean extension points (e.g. `media.kind`, auth method on profiles) instead.

---

## 8. Build order (MVP milestones)

Each milestone is one or a few PRs. "Done when" items must be true and tested.

### M0. Repo and tooling
- Move the Vite scaffold into `web/` (keep `bun.lock`), clean template content, add `README.md` quick start.
- Create `api/` (FastAPI app with `/v1/health`), `supabase/` (`supabase init`), `.env.example` files, `.gitignore`.
- Add `vite-plugin-pwa` with a manifest (name "RateMe", theme colour, icons) and a service worker.
- GitHub Actions CI: lint + typecheck + tests for web and api.
- **Done when:** `bun run dev`, `uvicorn`, `supabase start` all work from a clean clone; CI green; app installs as a PWA.

### M1. Schema base, auth, seed data
- Migrations: extensions (`postgis`, `pg_trgm`, `citext`), `profiles` (+ trigger), `categories`, `touchpoints`,
  `emoji_scale`, `reserved_handles`, `jobs`. RLS on all.
- Seed: emoji scale (PROJECT.md 4.1), categories, touchpoints, reserved handles (app routes + starter brands/places).
- Email sign-in in the web app (magic link + code), session handling, sign-out, consent checkbox (terms/privacy) at
  first sign-in stored on the profile.
- API: JWT verification dependency, `GET /v1/me`, `GET /v1/emoji-scale`, `GET /v1/categories`.
- **Done when:** a user can sign in by email locally and the API recognises them; seed data served from the API.

### M2. Businesses and handles
- Tables: `businesses`, `handle_redirects`, `offerings`, `merge_suggestions`.
- Services: handle suggestion and validation, near-duplicate handle check, duplicate business check (trigram name
  similarity within ~200 m, assumption), reserved-handle check.
- API: create business, get by handle (with redirect), search by name/handle, near me (lat/lng + radius), add
  offering, suggest merge, branches (parent/child).
- Web: search, Near me list + map, business page shell, Add-a-business flow with "Is it one of these?".
- **Done when:** a user can add a business, gets a valid unique handle, duplicates are caught, `/:handle` loads.

### M3. Ratings and mood mix
- Tables: `ratings`, `business_stats`.
- API: post a rating (face required, optional offering and public text), 30-day cooldown, text filter (phone
  numbers, emails, abuse list), rating list for a business (public model), stats with mood mix and rank score
  (PROJECT.md 4.2).
- Web: Rate flow (face → post in one tap, then optional extras), mood mix component, review list.
- **Done when:** signed-in user rates in under 10 seconds; mood mix updates; cooldown enforced.

### M4. Private staff feedback
- Tables: `private_notes`.
- Rate flow gets the second question ("Anything about the staff? Only the business sees this") with the fixed
  touchpoint list and the contact opt-in.
- People-mention check (`services/people_check.py`): English + Swahili word list, job titles, pronouns, capitalised
  name heuristics, phone numbers. The web app shows "Move this to the private part?" before posting.
- Held queue, public held count, reviewer status ("Waiting for the business" / "Delivered" / "Read").
- Retention job deletes held notes after `HELD_NOTE_RETENTION_DAYS`.
- **Done when:** the privacy tests in section 6 exist and pass.

### M5. Photos
- Tables: `media`. Buckets: `media-incoming` (private), `media-public` (public, processed only), `media-private`.
- Flow: client compresses (max ~1600 px, JPEG/WebP) → API issues signed upload URL → client uploads → API
  finalises → worker strips EXIF, detects and blurs faces, runs content checks, writes processed image and thumbnail,
  marks `ready` / `rejected` / `moved_private`. Max 4 per rating.
- **Done when:** photos never appear publicly before processing; EXIF gone; unblurrable faces go private.

### M6. Votes and sorting
- Tables: `votes`. API: set/change/remove vote; "Most relevant" (weighted net votes + recency) and "Newest" sorts.
- Anti-brigading: account required, new-account weight, rate limits, burst alert job, owner votes ignored,
  moderator vote reset.
- **Done when:** behaviour tests in section 6 for votes pass.

### M7. Claims and owner view
- Tables: `claims`, `business_members`, `replies`.
- Claim by business-domain email code or document upload (to a private bucket) reviewed by a moderator; disputed
  claims to manual review.
- Owner area: held and new private notes (no author), mark read, reply to public reviews (one editable reply per
  review), edit page details, one handle change request (creates redirect).
- **Done when:** only verified members see private notes; reviewer status updates to Delivered/Read.

### M8. Reports and moderation
- Tables: `reports`, `moderation_actions`; moderator role on `profiles`.
- Report button with reasons; high-risk reasons hide immediately.
- Moderator area: queue (reports, flagged media, claims, merge suggestions), hide/restore, move to private, merge
  businesses, assign reserved handles, reset votes; outcome notices to both sides (email).
- **Done when:** every action is logged; 48-hour SLA visible in the queue.

### M9. Launch polish
- Offline viewing of recently opened pages (Workbox runtime caching), data saver, install prompt.
- Swahili translations, terms and privacy pages (text supplied by the owner), download-my-data, delete-my-account.
- Share cards for WhatsApp (Open Graph image per business, no private data).
- Seed demo/real Nairobi businesses for the chosen launch areas.
- **Done when:** Lighthouse PWA checks pass on mobile; account export/delete tested end to end.

### After the MVP (do not build yet)
Phone OTP sign-in (Supabase phone auth with an SMS provider that covers Kenya), audio reviews with transcripts,
"verified visit", Pro dashboard and M-Pesa billing, video reviews.

---

## 9. When you are unsure

- Product question → check PROJECT.md (sections 2 and 16). If it is still open, choose the most private, most
  reversible option, make it configurable, and list it under "Open questions" in your PR.
- Never weaken a guardrail in section 7 to make something easier. Ask instead.
