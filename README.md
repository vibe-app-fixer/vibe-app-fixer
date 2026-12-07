# Vibe App Fixer

**I find the exact line that broke your AI-built app — then hand you the fix.**

AI-assisted, human-verified, tested. You get a written report with the file and line, a failing→passing test, and a short recording — not "trust me, I'm an expert".

---

## Who this is for

You built an MVP with **Lovable / Bolt / v0 / Replit / Supabase**. It worked in the builder. Now:

- auth breaks on real users,
- Supabase RLS lets one tenant read another tenant's rows,
- a key ended up in the browser bundle and the bill spiked,
- deploy passes but the live app returns 401/403/500 or a blank page.

If that's you — start with the $49 diagnostic below.

---

## The offer

### 1. Diagnose — **$49**, 48 hours

A 2–4 page report:

- the **exact cause** (file / line / config), not "problem in architecture",
- a minimal reproduction (1 command or 3 clicks, 30–60s recording),
- a prioritized table of 5–8 findings (P0 / P1 / P2),
- one ready-to-paste patch snippet for the critical item,
- a 1-page "what to check before demo" checklist.

**Not included:** applying fixes, production DB access, full pentest.

### 2. Fix — **$149**, 3 business days

Everything above **plus**:

- the applied fix as a readable commit (clean diff, no whole-file reformat),
- a test that was red and is now green, with logs,
- a 60–90s Loom: "was → now → verify yourself in 30s".

Your $49 is credited.

### 3. Package — **$399**, 7 business days

Up to 3 related fixes + a **safety check** (secrets in repo, keys in client bundle, Supabase RLS/policies, auth redirects), a "was → now" table, a 1-page "don't break it again" note, 7 days of answers, free re-check on day 7.

---

## Guarantee

- **Diagnose:** if I can't name a concrete cause and show how to reproduce it in 48h — **full $49 refund**, you keep the report.
- **Fix:** if the same bug reproduces using the same steps after my fix — **refund of the fix**.

I do **not** promise: 100% security, uptime/SLA, "never breaks again", or a full audit. The scope is exactly what's listed above.

---

## What I check

| Area | Concrete checks |
|---|---|
| Secrets | git history (`gitleaks`, `git log -S "sk-"`), `.env` tracked, keys in client bundle (`sb_secret_`, `service_role`, `sk-`, `AIza`, `ghp_`) |
| Supabase | RLS on all `public` tables, `using (true)` / `with check (true)` policies, `anon`/`authenticated` grants, `SECURITY DEFINER` functions, public storage buckets, views without `security_invoker` |
| Auth | session in URL, redirect allowlist, PKCE, client-only gated admin routes |
| Deploy | build vs runtime logs, `VITE_*`/`NEXT_PUBLIC_*` exposure, SPA rewrites, 401/403 on protected API routes, CORS, rate limits |

Tooling: `gitleaks`, `TruffleHog`, `Trivy`, `Semgrep CE`, `supabase db advisors`, Supabase SQL Editor — all open-source / $0.

---

## Proof (honest)

> **MODEL / SYNTHETIC CASE STUDY.** This is a self-built local sandbox — no real client, no live production system, no third-party application was accessed or tested. All data is generated.

`before → after` on the local demo:

| Check | Was broken | Fixed |
|---|---|---|
| RLS on `public.invoices` | OFF — anon read 68/68 rows | ON + owner policy — anon reads 0 |
| RLS on `public.messages` | 44/44 rows readable | ON — 0 rows |
| Secret in client bundle | `service_role` in `NEXT_PUBLIC_*` | server-only, rotated |
| Access tests | 2 / 37 passed | 37 / 37 passed |

Screencast: `evidence/demo.gif` · raw: `evidence/demo.cast` (asciinema, ~75s).

Reproduce locally:
```bash
docker compose up -d
psql "$DATABASE_URL" -f before/schema.sql
psql "$DATABASE_URL" -f scripts/probe.sql        # shows exposed rows
psql "$DATABASE_URL" -f fixes/001_rls.sql
psql "$DATABASE_URL" -f scripts/probe.sql        # 0 rows
npm test                                          # 37/37
```

No network calls to third parties; only the local database and synthetic rows.

---

## How to start

1. Send the repo link (or just the error text) in any issue thread or DM.
2. I show the **first finding free** — right there, no pitch.
3. If you want the full pass: pay **$49**
4. Report in 48 hours. Card checkout also available: [Contra link].

---

## About

I'm early in freelance — no invented client logos or 5-year portfolio. What I do have is a repeatable debugging workflow, a public before/after demo, and a test log in every report. AI assists the analysis; every finding is verified by me against a live reproduction.

GitHub: `@vibe-app-fixer` · Email: `vibe.app.fixer@proton.me`

---
