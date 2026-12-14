# UniVibe Admin (v3)

Staff-only console for UniVibe. One static page, no build step.

## Deploy
- **Netlify:** drag the folder (or this zip, unzipped) into the site's Deploys area. Publish directory: the root.
- **GitHub → Vercel/Netlify:** the files must sit at the top level of the repo (`index.html` next to this README).

## What it does
- **Overview:** clickable tiles. Each tile opens the list behind the number (e.g. "Hidden posts" opens hidden posts). 14-day trend, content mix (image / video / text), recent staff actions with undo.
- **Report queue:** reports grouped by the post they're about. Each card shows the post itself (text, media type and file count, link to the media), the reasons, and the action buttons that apply to that post: Hide, Remove, Restore, Resolve reports, Dismiss, Open author.
- **Posts:** filter by status and content type, search by text or author. Click any row to open the post: full text, the image or video, direct media link, counts, every report on it, and its history with undo/redo.
- **Users:** search by username or email, filter active/suspended, sort (newest, oldest, suspended first, most posts, name). Click a user to see their profile, counts, recent posts (click to open), and to suspend or restore them. Super admins can change roles.
- **Analytics:** 7/14/30/90-day trends for signups, posts, comments and reports, with daily breakdown.
- **Actions & undo:** the full staff log. Undo and redo for post hide/remove/restore and account suspensions.
- **Universities:** list all, enable or disable (super admins only, reason required).

## Rules the server enforces
- Only staff can read anything. Only admins and super admins can suspend. Only super admins can change roles, suspend other admins, or enable/disable universities.
- Every action needs a reason and is logged in `moderation_actions`.
- Suspended accounts cannot create posts or comments (database trigger).
- Undo/redo restores the recorded before or after state. Role changes and university changes are logged but not undoable from the UI.

## Not done yet
- Signing a suspended user out or blocking their sign-in (needs an Auth ban through a server function).
- Announcements (needs an `announcements` table).
- Two-factor login for staff (Supabase Auth setting).
- Rotating the Supabase service-role key (exposed in the earlier audit).

## Branding
- The UniVibe logo is embedded directly in `index.html` (sidebar, login, favicon). No separate image file is needed.
- Palette matches the logo: violet, cyan and green.
