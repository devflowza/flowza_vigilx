---
description: Run every check this repo has (typecheck, build, Deno edge-function tests) and report the result
allowed-tools: Bash(npm ci), Bash(npm run typecheck), Bash(npm run build:all), Bash(deno test:*), Bash(deno --version)
---

Run these in order and report each as passed or failed, with the failing output:

1. `npm run typecheck`
2. `npm run build:all` — builds `packages/shared` and the dashboard. The "chunks are
   larger than 500 kB" notice is expected and is not a failure.
3. `deno test supabase/functions/_shared/dlp/engine_test.ts supabase/functions/_shared/risk/score_test.ts supabase/functions/_shared/connectors/types_test.ts`

If `node_modules` is missing, run `npm ci` first. If `deno` is not installed, report
step 3 as "not run: Deno missing" rather than as passed. Do not run `npm run lint`
(the script it calls does not exist) or `npm run test` (it runs nothing).

Do not fix anything unless asked: this command only reports.
