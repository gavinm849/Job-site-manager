# Job Site Manager

Job tracking for trades: jobs, parts and barcodes, time, photos, receipts, quotes, invoices and reports.

This folder is a Progressive Web App (PWA). It runs from any static web host, such as GitHub Pages.

## What is in here
- `index.html` - the whole app
- `manifest.webmanifest` - name, colors and icons so it can be installed
- `sw.js` - the service worker that lets it open without internet
- `icons/` - app icons
- `vendor/` - local copies of the Excel reader, barcode reader and fonts

## Updating
1. Change your files on GitHub.
2. Open `sw.js` and change the version, for example `jsm-v1` to `jsm-v2`.
3. Commit. Phones and computers pick up the new version the next time the app opens online.

## Signing in
- The first person to open the app creates the owner account and gets a recovery code. Save it.
- Forgot your password? Crew can email the owner from the sign-in screen. The owner uses the recovery code.
- Accounts live on one device in this version. To use an account on another device, download a backup on the first device (Settings) and restore it on the sign-in screen of the new one.

## Things to know
- Data is saved in the browser on each device. There is no sharing between devices yet.
- Clearing browser data erases it. Use Settings > Download a backup regularly.
- Photos are not kept after the app is closed in this version.
