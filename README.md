# UniVibe Admin (v5)

Staff-only control panel for UniVibe. One static page, no build step. Upload `index.html` to Netlify
(drag the folder into Deploys) or push it to the top of a GitHub repo.

## What you can control from it
- **Controls → App switches:** turn Posting, Comments, Chat, Photo/video uploads, and New sign-ups on or off,
  each with the message users see. Maintenance mode blocks the whole app with your message.
  The server enforces posting, comments, and chat switches, so an old or modified app cannot bypass them.
- **Controls → Announcements:** publish a message to every user (info / warning / critical), with optional expiry.
  Show or hide any announcement.
- **Posts → open a post → Turn off comments:** lock comments on one post, or turn them back on.
- Everything else from v3: reports, posts, users (suspend/restore, email search), analytics, actions with undo,
  universities.

## Permissions
- Admins and super admins can change switches, announcements and post comment locks.
- Only super admins can change roles, suspend other staff, or enable/disable universities.
- Every change needs a reason and is written to the audit log.

## Still to wire in the app
The Android app needs to call `get_app_settings` on launch and when it reconnects, show the announcements,
and disable the matching buttons with the server's message. That is client work and is not in this panel.
