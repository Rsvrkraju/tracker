# Bike Fuel & Earnings Tracker

A premium offline bike rider tracker for fuel, mileage, earnings, advance salary, service reminders, weekly/monthly reports, personal rides, and PWA install.

## Files

- `index.html` — main app
- `manifest.json` — PWA install settings
- `service-worker.js` — offline cache for GitHub Pages
- `assets/` — logo, icons, favicon, and share image
- `.nojekyll` — keeps GitHub Pages from processing the site with Jekyll

## Host on GitHub Pages

1. Create a new GitHub repository.
2. Upload all files from this folder to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
5. Open the GitHub Pages link after deployment.

## Install on phone

Open the GitHub Pages link in Chrome/Edge/Android browser, then tap **Add to Home Screen** or use the in-app install button when available.

## Important

The app stores your data in the browser using `localStorage`. The reset button only clears app data. It does not delete the app, service worker, or cache.
