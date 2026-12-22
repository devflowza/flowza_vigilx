---
paths:
  - "supabase/functions/**"
  - "supabase/config.toml"
---

# Edge Functions (Deno)

- Functions run on Deno: imports use `npm:` / `jsr:` specifiers and relative paths
  **with the `.ts` extension**. They are not part of the npm workspaces, so
  `npm run typecheck` does not cover them; `deno test` type-checks the files the
  tests import.
- Tests sit next to the code as `*_test.ts` and cover pure logic only (no network,
  no database). A new test file must also be added to the `deno test` line in
  `.github/workflows/ci.yml`, `CLAUDE.md` and `.claude/commands/verify.md`, because
  CI lists the files explicitly.
- Get the database client from `adminClient()` in `_shared/db.ts`. It uses the
  service role and bypasses RLS, so the function is responsible for access control
  and for auditing: call `logContentFetch` whenever raw content is fetched or stored,
  `logSystemAction` for policy changes and bulk queries.
- Read policy flags with `getPolicy(db, key, fallback)`; values are stored as
  `{"value": ...}`.
- **Notice before collection.** Ingest functions skip `google_admin` sources and
  never store bodies while `monitoring_active` is false. Keep that check in any new
  ingest path; `mcp` (single-account dev/test) sources are the only ones that run
  before go-live.
- Ingestion is idempotent: upsert on the provider's ids and advance the per-source
  cursor in `sync_state`, recording `last_status` / `error_detail` on failure.
- Connectors implement `SourceConnector` (`_shared/connectors/types.ts`) and emit the
  normalized DTOs. The `google_admin` and `mcp` implementations of a source must emit
  identical shapes. Register new ones in `_shared/connectors/factory.ts` only.
- Call Claude only through `_shared/claude/index.ts` (`classify`, `summarize`,
  `generateReport`): it owns the model IDs, prompt caching and refusal handling.
  These helpers return `ok: false` / `null` on refusal or error; the caller must fall
  back to the deterministic result, never throw away the item.
- The functions are invoked by `pg_cron` with the service-role key and are listed in
  `supabase/config.toml` with `verify_jwt = false`. A new function needs a
  `config.toml` entry and, if scheduled, a `cron.schedule` line in a new migration.
- Secrets come from `Deno.env.get(...)`; the names are listed in `.env.example`.
  Never log a secret or raw message content.
