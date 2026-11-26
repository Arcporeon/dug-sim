# DUG Zone Pick

The zone pick plan and simulator for Drive Up & Go at the Century Dr Safeway, set up as a website you can add to a phone Home Screen as an app.

## Files

Upload every file in this folder together. The site needs all of them:

- `index.html`: the whole app (plan page, compare, picker, handoff, method)
- `manifest.webmanifest`: the app name, colors and icons for the Home Screen
- `sw.js`: offline support, so the app opens in the store with no signal
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`: app icons

## Put the site on GitHub Pages

1. On github.com, create a new repository named `dug-zone-pick`.
2. Choose **Add file → Upload files**, select every file from this folder, and commit.
3. Open **Settings → Pages**. Under **Build and deployment**, pick **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Wait a minute or two. The site goes live at `https://YOUR-USERNAME.github.io/dug-zone-pick/`.

A GitHub Pages site is public: anyone with the link can open the site. The plan page names the store and the author.

## Add the app to an iPhone Home Screen

1. Open the GitHub Pages link in Safari.
2. Tap **Share → Add to Home Screen**, then **Add**.

The app opens full screen with its own icon. After the first visit, the app also opens with no signal.

## Update the app

Upload a new `index.html` over the old file and commit. The app picks up the new version the next time the phone has signal. If you change `sw.js` or the icons, raise the version number in the first line of code in `sw.js` (`dug-zone-pick-v1` to `dug-zone-pick-v2`).
