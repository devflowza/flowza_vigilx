---
paths:
  - "supabase/migrations/**"
---

# Migrations, RLS and the audit log

- Files are `NNNN_what_it_does.sql`, applied in order (`0001_init_schema.sql`,
  `0002_seed.sql`, `0003_cron.sql`). Add the next number; never edit one that has
  been applied.
- Every table has row level security enabled and explicit policies. A new table
  without both, in the same migration, is a bug. After applying a migration, run the
  Supabase security advisors to catch missing-RLS findings (see `README.md`).
- Policies use the helpers from `0001`: `app_has_role(array[...])`,
  `app_managed_department_ids()` and `app_current_app_user_id()`. Only `ceo` and
  `admin` may read message content; `dept_manager` is scoped to their own department.
  Keep new policies to that model.
- `audit_log` is append-only: triggers block UPDATE and DELETE. Do not drop or
  weaken those triggers. Signed-in users may insert only rows whose actor is
  themselves (`audit_insert`); do not loosen that check.
- The event tables are written only by the Edge Functions (service role). Do not
  add insert/update policies on them for `authenticated`.
- Configuration lives in `policies` as `value_json = {"value": ...}`.
  `monitoring_active` is seeded off and must stay off in seeds.
- Retention is `app_purge_expired()` in `0003`: it redacts expired content, then
  deletes aged metadata. A new table that stores content or personal data needs to
  be added to it.
- Schedules use `cron.schedule('sentinel-<name>', ...)` calling
  `app_invoke_function('<function-name>')`; the job name is the upsert key, so reuse
  it to change a schedule. Stagger minutes so jobs do not all fire together.
- `security definer` functions set an explicit `search_path`.
- Seeds contain placeholder data only: no real people, addresses or customers.
