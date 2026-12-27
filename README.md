# The Art of Becoming — free standalone PWA

This package is a mobile-first Progressive Web App for GitHub Pages. It includes local saving, installability, offline app-shell caching, and optional cross-device cloud sync using Supabase.

## What is free, and what sync needs

- GitHub Pages can host the public static app for free on a public repository.
- Cross-device sync needs a cloud database and authentication. This package uses Supabase's free tier. Free-tier limits and terms can change; check the current Supabase pricing page before relying on it long-term.
- You create and control your own Supabase project. The app does not send your data anywhere until you configure the Supabase URL/key and sign in.
- The Supabase anon/publishable key is intended for browser use. Never put a `service_role` or secret key in this app.
- RLS policies in `schema.sql` restrict each signed-in account to its own row.

## 1. Create your Supabase project

1. Go to https://supabase.com/ and create a free account/project.
2. In your project, open **SQL Editor** and run the full contents of `schema.sql`.
3. Open **Project Settings → API** (or **Connect**) and copy:
   - Project URL
   - anon / publishable key (NOT the service_role / secret key)

## 2. Add your Supabase settings

Open `index.html` in a text editor (GitHub's web editor is fine). Near the beginning of the script, replace:

```js
const SUPABASE_URL="PASTE_YOUR_SUPABASE_PROJECT_URL_HERE";
const SUPABASE_ANON_KEY="PASTE_YOUR_SUPABASE_ANON_KEY_HERE";
```

with your Project URL and anon/publishable key. Save the file. These two values are designed to be public in a browser app; the database's Row Level Security policies are what protect user records. Do not paste a service role key.

## 3. Publish with GitHub Pages

1. Sign in at https://github.com/.
2. Create a **public** repository named `art-of-becoming`.
3. Upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `schema.sql` (README is optional).
4. In repository **Settings → Pages**, set **Build and deployment** to **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for the Pages deployment. Your URL will look like `https://YOUR-USERNAME.github.io/art-of-becoming/`.

Keep the app repository public, but do not put personal data, exports, passwords, or secret keys in it. The dashboard records are stored in Supabase, not in GitHub.

## 4. Sign in and sync

1. Open the published HTTPS URL in Chrome.
2. Create an account using your email and a strong, unique password.
3. Confirm the email if Supabase asks you to.
4. Sign in. The app creates a private row for your account and syncs the dashboard JSON.
5. On another device, open the same URL and sign in to the same account.

**Important:** Supabase Auth email confirmation and redirect settings may need adjustment. In Supabase **Authentication → URL Configuration**, add your deployed GitHub Pages URL to the allowed Site URL / Redirect URLs if requested.

## 5. Install on Android

1. Open the published URL in Chrome.
2. Tap ⋮ → **Install app** (or **Add to Home screen**, depending on Chrome version).
3. Confirm. The app icon uses the included parchment-and-antique-gold design.

## Data and privacy notes

- Local browser storage is retained on each device as a convenience; signed-in cloud data is stored in your Supabase project.
- Do not clear browser data until you have verified your cloud sync or exported a backup.
- Sync is a last-write-wins snapshot, not a live collaborative editor. Avoid editing the same dashboard on two devices at exactly the same time.
- Export/backup is not yet built into this starter package; make occasional manual backups by using browser developer tools only if you know how, or ask for a backup/export feature to be added.
- This is a personal organizer, not a secure vault. Do not store passwords, full bank/card numbers, or highly sensitive health information.
- The app shell can load offline after its first successful visit, but cloud sign-in/sync requires internet.
- If you change the app code later, update the cache version in `sw.js` (e.g. `art-of-becoming-v2`) so installed copies fetch the new app shell.

## Troubleshooting

- **It says local mode:** verify that both Supabase constants in `index.html` have been replaced, then redeploy.
- **Email confirmation link fails:** add your exact GitHub Pages URL to Supabase Auth's redirect URL allow-list.
- **Table not found / permission denied:** run `schema.sql` in the correct Supabase project and confirm the user is signed in.
- **Sync is not showing on second device:** sign into the same account, check the Supabase project, and verify the `dashboard_data` row exists for your auth user.
