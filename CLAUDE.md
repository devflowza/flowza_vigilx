# Sentinel

Internal monitoring, compliance and business-intelligence platform over company-owned
Google Workspace accounts (see `README.md`). It ingests email, Drive and finance
activity, runs DLP / SLA / risk analysis, raises alerts and writes executive reports.
Supabase (Postgres with RLS, `pg_cron`, Edge Functions on Deno) is the backend; the
dashboard is React 18 + TypeScript + Vite + Tailwind + Recharts. Analysis uses the
Anthropic API from the Edge Functions.

## Commands

npm workspaces (`apps/*`, `packages/*`), Node 20 or newer. Run `npm ci` at the repo
root first in a fresh checkout.

| Task | Command |
|------|---------|
| Dev server (dashboard, port 5173) | `npm run dev` |
| Type check (web + shared) | `npm run typecheck` |
| Build the dashboard | `npm run build` |
| Build shared + dashboard | `npm run build:all` |
| Edge-function unit tests | `deno test supabase/functions/_shared/dlp/engine_test.ts supabase/functions/_shared/risk/score_test.ts supabase/functions/_shared/connectors/types_test.ts` |

- **The tests are Deno tests**, not npm ones. `npm run test` exits 0 without running
  anything (no workspace has a `test` script). "Run the tests" means the `deno test`
  line above (Deno 2.x), which is what CI runs.
- **`npm run lint` fails**: the root script calls a `lint` script that `apps/web`
  does not have, and no linter is installed. Do not report it as a code problem.
- The dashboard runs without a backend: with no `VITE_SUPABASE_URL` it shows empty
  states. To connect it, copy `.env.example` to `apps/web/.env.local`.

Before calling a change done, run typecheck, build and the Deno tests (`/verify`).
CI (`.github/workflows/ci.yml`) runs the same checks. There are no UI tests: check
dashboard changes in the browser.

## Layout

- `apps/web/` — the dashboard. `src/routes/` has one file per screen, `src/App.tsx`
  the routes, `src/lib/` the Supabase client, auth/roles, row types and mutations.
- `packages/shared/` — the enums (severities, alert types, roles) shared by name.
- `supabase/migrations/` — numbered SQL: schema + RLS + audit triggers, seed, cron.
- `supabase/functions/` — one folder per Edge Function; `_shared/` holds the
  connectors, DLP engine, risk scoring, Claude wrapper, audit helper and DB client.
- `docs/compliance/` — notice, DPIA, acceptable-use, jurisdiction and DSAR documents.
  `docs/runbooks/` — Google Workspace setup.
- `.agents/skills/` — vendored Supabase skills, pinned by `skills-lock.json`. Do not
  edit them by hand.

## Rules that are easy to get wrong

- **Compliance controls are features, not obstacles.** Do not weaken or bypass the
  `monitoring_active` gate (default off), the append-only `audit_log`, RLS, data
  minimisation or retention to make something work. If a task seems to need that,
  stop and ask.
- **Never put a secret in a `VITE_` variable or in git.** The browser gets only the
  Supabase URL and the publishable anon key. Everything else (Anthropic, Google
  service account, WhatsApp, SMTP, PayPal, service role) is an Edge Function secret.
- **The service-role client bypasses RLS.** It exists only in
  `supabase/functions/_shared/db.ts`; never import it or its key into `apps/web`.
- **Every fetch or store of raw message content is audited** with `logContentFetch`
  (`supabase/functions/_shared/audit/index.ts`).
- **Never edit an applied migration.** Add the next numbered file. Every new table
  gets RLS enabled and policies in the same migration.
- **Dashboard and functions read only the normalized tables**, never a connector.
  Only `connectors/factory.ts` knows the concrete connector classes.
- **Enum values live in several places.** Roles, severities and alert types are in
  `packages/shared/src/index.ts`, `apps/web/src/lib/` and the SQL check constraints /
  role helpers. Change them together.
- This is an **internal tool and the repository is public**: no real employee data,
  message content, credentials or customer names in code, fixtures, tests or docs.

More detailed rules load only when the matching files are touched:
`.claude/rules/edge-functions.md`, `.claude/rules/database.md`, `.claude/rules/web.md`.

## Git

- Work on a branch and open a pull request; CI runs on every pull request.
- Commit messages are a plain sentence saying what changed (see `git log`).
