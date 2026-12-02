# A Little World For Samm

A static birthday website (plain HTML, CSS and JavaScript). No install, no build step, no backend.

## Files
- `index.html` - the whole website
- `public/images/` - the five cat stickers (webp)
- `public/audio/song.mp3` - the background song (starts after the curtains open; the ♪ button mutes it)
- `package.json`, `vite.config.js`, `vercel.json` - Vite build setup for Vercel

## Deploy online (GitHub + Vercel, nothing to install)
1. Unzip this file (your phone or computer can do it).
2. On github.com click **New repository**, name it (e.g. `samm-birthday`), keep it Public or Private, click **Create repository**.
3. Click **uploading an existing file**, drag in ALL files and folders from inside the unzipped folder (`index.html`, `public`, `package.json`, `vite.config.js`, `vercel.json`, `.gitignore`) (the files themselves, not the zip), then click **Commit changes**.
4. On vercel.com sign in with GitHub, click **Add New > Project**, pick the repository and click **Import**.
5. Framework Preset should say **Vite** (vercel.json sets it). Build Command `npm run build`, Output Directory `dist`. Click **Deploy**.
6. Vercel gives you a link. Send it to Samm.

## Edit later
Open `index.html` on GitHub, click the pencil icon, change the text, commit. Vercel redeploys automatically.
