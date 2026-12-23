# Locked Project — PWA 1.0

## Deploy
Upload the **contents** of this folder to the root of the `Locked-Shooter` GitHub repository, then enable GitHub Pages from the `main` branch and `/ (root)`.

## Install
Open the deployed site in Chrome and choose **Install app** or **Add to Home screen**. Load it once while online; the service worker then caches the app shell and successfully loaded runtime resources for offline use.

## Updates
Replace the deployed files with the next build. The service worker uses a versioned cache; increment `CACHE_VERSION` in `sw.js` for each release. Existing game `localStorage` data is preserved as long as the site origin and path remain unchanged.

Developer: shadowkamsy
