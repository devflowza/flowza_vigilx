---
paths:
  - "apps/web/**"
  - "packages/shared/**"
---

# Dashboard (apps/web)

- One Supabase client: `src/lib/supabase.ts`, built from `VITE_SUPABASE_URL` and
  `VITE_SUPABASE_ANON_KEY` only. When they are missing, `isConfigured` is false and
  every screen must still render with empty states instead of throwing.
- Access control is Row Level Security in the database. `hasRole(...)` from
  `src/lib/auth.tsx` only decides what to show; never treat a hidden button as
  protection, and never fetch with a wider key to "fix" an empty result.
- Writes go through `src/lib/mutations.ts`; row shapes are in `src/lib/types.ts`.
  Policy values are written as `{ value }` to match the `{"value": ...}` convention.
- A new screen is a file in `src/routes/`, a route in `src/App.tsx` and a nav entry
  in `src/components/Layout.tsx`, gated by the same roles as its data.
- Show message content only where the database allows it, and keep metadata-first:
  lists show subject/snippet-level data, not bodies.
- `tsc` runs with `strict`. `npm run build` type-checks before bundling; the
  "chunks are larger than 500 kB" notice at the end is expected.
- `packages/shared` builds to `dist/` (ignored). The web app does not import it
  today; it keeps its own copies of the role and severity types, so update both.
