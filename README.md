# UniVibe Admin

Staff-only web console for UniVibe (Supabase backend).

## Files
- `index.html` — the whole app (single static page, no build step).

## Deploy (Vercel, from GitHub)
1. Import this repo in Vercel.
2. Framework preset: **Other**. Root directory: **blank**. No build command, no output directory.
3. Deploy. The site is served from `index.html` at the root.

## Security model
- The page only contains the Supabase **publishable** key. It never contains the service-role key.
- Sign-in is Supabase email + password. Every data call is an RPC that checks `auth.uid()` and the caller's `profiles.role` on the server.
- `super_admin` only: changing roles, enabling/disabling universities.
- Every moderation action is written to `moderation_actions` (the audit log).

## Before going public
- Turn on two-factor login for staff accounts.
- Turn on Vercel deployment protection (or keep the site noindex and unlinked).
- Rotate the Supabase service-role key (still exposed from the earlier audit).

## Known limits
- No account suspension yet (needs a `suspended_at` column on `profiles`).
- No announcements module yet (needs an `announcements` table).
- Post and report actions need a reason; that reason is what the audit log shows.
