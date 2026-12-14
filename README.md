# My Period Tracker — PWA

A static, installable Progressive Web App. Period records are stored in the browser's local storage on the device; they are not uploaded to a server or synced across devices.

## Deploy with Vercel

1. Extract this ZIP file.
2. Create a new GitHub repository (for example, `my-period-tracker`).
3. Upload **the contents of this folder** to the repository root. `index.html`, `manifest.webmanifest`, and `sw.js` should be at the root, not inside another nested folder.
4. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
5. No build command or framework preset is needed. Use the repository root as the project root and leave the build/output settings at their static-site defaults.
6. Open the deployed HTTPS URL on your Android phone in Chrome. Use the browser menu → **Install app** or **Add to Home screen**.

## Important privacy and backup notes

- The app works offline after it has loaded successfully once while online.
- Your period records stay in that browser on that device. They do not automatically sync to another phone or browser.
- Use **Export backup** in the app periodically. Keep the backup somewhere private.
- If you clear browser/site data or uninstall/clear the browser, local records may be lost. Import a backup to restore them.
- This app is a personal tracking aid, not a medical diagnosis or contraception tool. Cycle estimates are not guarantees.

## Updating the app

After changing files in GitHub, Vercel redeploys. The service worker cache version is `period-tracker-v1` in `sw.js`; increment it (for example, to `period-tracker-v2`) when you make an update that must replace cached app files immediately.
