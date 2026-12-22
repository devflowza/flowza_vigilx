---
name: add-edge-function
description: Use when adding a new Supabase Edge Function to Sentinel (a new ingest source, analysis step, dispatcher or report job), or when a function exists but never runs on schedule.
argument-hint: "[function name, e.g. ingest-calendar]"
---

Add the function `$ARGUMENTS` so that it is deployable, scheduled and audited. Copy
the nearest existing function of the same kind (`ingest-drive` for an ingest,
`compute-metrics` for a rollup) rather than starting blank, and follow
`.claude/rules/edge-functions.md`.

Done means:

1. `supabase/functions/<name>/index.ts` exists, uses `adminClient()` and `getPolicy`
   from `_shared/db.ts`, and returns a small JSON summary of what it did.
2. `supabase/config.toml` has a `[functions.<name>]` block matching the others.
3. If it runs on a schedule, a **new** numbered migration adds
   `select cron.schedule('sentinel-<name>', '<cron>', $$select app_invoke_function('<name>')$$);`
   at a minute that does not collide with the existing jobs in `0003_cron.sql`.
4. Pure logic is in `_shared/` with a `*_test.ts` beside it, and that test file is
   added to the `deno test` list in `.github/workflows/ci.yml`, `CLAUDE.md` and
   `.claude/commands/verify.md`.
5. `/verify` passes. Deploying and applying the migration are separate steps the
   maintainer decides on; do not do them as part of this.

## Gotchas

- An ingest function must skip `google_admin` sources, and store no bodies, while
  `monitoring_active` is false. Leaving the check out collects data before notice.
- Any path that fetches or stores raw content calls `logContentFetch`.
- Upsert on provider ids and update `sync_state`; cron will call the function again
  and a plain insert creates duplicates.
- A new source also needs its connector registered in
  `_shared/connectors/factory.ts`, for both modes that should support it; an
  unregistered `mode:kind` throws at run time, not at build time.
- Imports need the `.ts` extension and `npm:` / `jsr:` specifiers; a bare
  `@supabase/supabase-js` import works in `apps/web` but not here.
- A new table used by the function needs RLS and a retention decision
  (`.claude/rules/database.md`).
- Without the cron line nothing calls the function: it deploys fine and never runs.
