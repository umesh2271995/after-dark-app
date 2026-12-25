# After Dark — iPhone web app

This is a private, iPhone-first Progressive Web App (PWA). It runs in Safari and can be added to the Home Screen. No Mac or Xcode is required.

## Included
- Turn-based challenge drawing for two players
- Four intensity stages
- Custom challenge creator and delete controls
- Player name settings
- Pass / Done controls and session counter
- Local browser storage; no accounts, analytics, or server-side database
- Offline cache after the first successful load

## Install on iPhone
A PWA needs to be served from an HTTPS website before iOS can install it as a Home Screen app. The easiest no-code route is GitHub Pages:

1. On iPhone, open Safari and sign in to GitHub (create a free account if needed).
2. Create a new **public** repository named `after-dark-app` (the app itself contains no personal data or credentials).
3. In the repository, choose **Add file → Upload files** and upload all five files from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png`. Commit the upload.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/after-dark-app/`.
7. Open that address in Safari on your iPhone. Tap Share → **Add to Home Screen** → enable **Open as Web App** if shown → Add.
8. Launch After Dark from the new Home Screen icon. Open it once while online so the offline cache can be created.

## Privacy
Custom cards and player names are stored in localStorage in the Safari website data for this site on this device. They are not uploaded to GitHub or transmitted to a server by the app. Do not put sensitive identifying details in card text. Clearing Safari website data can erase saved cards and names. Anyone with access to the unlocked phone may open the app.

## Important
The GitHub repository is public in this setup, so its source files can be viewed by others. The app's personal game data is not in the repository. For a private code repository, GitHub Pages availability may depend on the account plan. You can also use another HTTPS static host.
