# RajDrops

A small offline web app (PWA) for logging eye drops: 3 drops in order, a few minutes apart, several rounds a day. It rings and vibrates when it's time for the next drop.

## Put it online (GitHub Pages)

1. Create a new public repo, e.g. `RajDrops`.
2. Upload all files from this folder to the root of the repo (`index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`).
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. After a minute it's live at `https://<your-username>.github.io/RajDrops/`.

## Install on the phone

- **Android (Chrome):** open the link → menu ⋮ → **Install app** / **Add to Home screen**.
- **iPhone (Safari):** open the link → Share → **Add to Home Screen**. Open it from the home screen icon (notifications only work that way on iPhone, iOS 16.4+).

Then open the app once, tap **Test the alarm**, and allow notifications.

## How the alarm works (and its limits)

- While waiting between drops, the app keeps the screen awake. When the time is up it beeps, vibrates (Android), turns the screen orange and shows a notification.
- **Keep the app open on screen during the wait.** If the phone is locked or another app is open, the phone may pause the app and the alarm can be late or silent. Web apps can't set a real system alarm without a server.
- iPhone doesn't support vibration from web apps; the sound still plays.

## Updating

Change files, then bump `VERSION` in `sw.js` (e.g. `rajdrops-v2`) so installed phones fetch the new version. Data is stored on the phone only (localStorage), and keeps the last 30 days.
