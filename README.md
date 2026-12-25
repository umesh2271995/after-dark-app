# After Dark — Game Edition (iPhone PWA)

A two-player, iPhone-first Progressive Web App. It runs in Safari and can be added to the Home Screen; no Mac or Xcode is required.

## Game Edition updates
- Animated virtual dice and a 12-space themed game path
- Roll-to-move challenge flow
- Four intensity stages with more specific, affectionate and sensual prompts
- Turn-based play, pass/done controls, player names and session counter
- Custom challenge creator and delete controls
- Shared-agreement reminders and local-only storage
- Offline cache after the first successful HTTPS load

## Update an existing GitHub Pages installation
1. Download and extract this ZIP on your iPhone in the Files app.
2. Open your `after-dark-app` repository in Safari and choose **Add file → Upload files** (or open `https://github.com/YOUR-USERNAME/after-dark-app/upload/main`).
3. Select all six files from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, and `README.md`.
4. GitHub will show that files with matching names already exist. Confirm the replacements, then tap **Commit changes**.
5. Open `https://YOUR-USERNAME.github.io/after-dark-app/` in Safari and refresh. If the old version remains, close the app/site and reopen after a minute; the service worker may briefly serve its cached copy.
6. If you already added it to the Home Screen, launch it again. You do not need to add a second icon.

## First-time install
1. Create a GitHub repository named `after-dark-app`.
2. Upload all six files from this folder and commit them.
3. Open repository **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/after-dark-app/`.
6. Open that address in Safari. Tap Share → **Add to Home Screen** → enable **Open as Web App** if shown → Add.

## Privacy and consent
Player names and custom cards are stored in browser localStorage on this device. They are not uploaded to GitHub or sent to an app server. Clearing Safari website data can erase them. Anyone with access to the unlocked phone may open the app. The repository is public in this setup, so source files can be viewed by others.

Either player can pass, pause or stop at any time without explanation. Only play a prompt when both partners actively want to; agree on boundaries before moving to a more adventurous stage.
