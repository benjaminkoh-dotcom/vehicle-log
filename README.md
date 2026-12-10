# Vehicle Maintenance & Fuel Log

A phone web app for one vehicle. Your records are stored only in the browser on your phone.

## Files

Publish these together, in the same folder:

`index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`

## Publish to free hosting

Only the app's code is published. Your records are never uploaded. Anyone who knows the address can open the app, but they see their own empty copy.

**GitHub Pages**

1. Create a new public repository on GitHub, for example `vehicle-log`.
2. Upload the six files above ("Add file" > "Upload files"), then commit.
3. Open Settings > Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute or two the app is at `https://<your-username>.github.io/vehicle-log/`.

Netlify Drop (drag a folder containing the six files onto it) also works.

## Add it to your home screen

Do this **before** you enter any records. On iPhone the home screen app and Safari keep separate data.

- **iPhone:** open the address in Safari, tap Share, then "Add to Home Screen".
- **Android:** open the address in Chrome, tap the three-dot menu, then "Add to Home screen" or "Install app".

Open it once from the icon while online. After that it works offline.

## Back up and move data

- **Settings > Export full backup** makes a `.json` file that restores everything. Send it somewhere off the phone, such as your laptop or cloud drive. The app reminds you after 30 days.
- **Settings > Export for analysis** makes CSV files for Excel or Google Sheets. CSV files cannot be imported back.
- **Import backup** can *replace* your data or *merge* with it. Merge matches records by ID and keeps the newest edit. Merge never deletes, so a record you deleted will return if the backup still holds it.
- Some phones (Android in particular) will not share `.json` files. The app downloads the file instead; find it in your Downloads folder and send it from there.

You can lose your records if you lose the phone, remove the app, or clear browser data. Keep backups.

## Release an update

1. Export a full backup on your phone.
2. Edit the files, and raise `VERSION` in `sw.js` by one.
3. Upload the changed files to the same address.
4. Open the app while online, wait a few seconds, close it fully and open it again.

Keep the address the same, because data belongs to the address. If you change how data is structured, raise `SCHEMA` in `index.html` and add a function to `MIGRATIONS` that converts the old structure.

## How the figures are worked out

- **Efficiency** uses the full-tank method: the distance between two full fills, and all litres added after the first up to and including the second. Partial fills roll forward. A missed fill breaks the chain.
- **Fuel cost per km** is the fuel cost in those intervals divided by their distance.
- **Total cost per km for a year** is everything paid that year divided by the distance driven. Distance is the highest odometer reading in the year minus the highest before it (or the first in the year).
- **Warnings** appear when you open the app. There are no background notifications.

## Run on a computer

```powershell
python -m http.server 8137
```

Then open http://localhost:8137.
