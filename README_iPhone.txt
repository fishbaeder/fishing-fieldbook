FISHING FIELDBOOK — IPHONE STARTER APP

WHAT'S INCLUDED
- Mobile-first fishing journal app.
- Trip records with date, waterbody, platform, weather, water conditions, depth, structure and notes.
- Fish records with species, length (inches), weight (pounds), lure, technique, depth, water temperature, notes and optional photo.
- Basic catch summaries and CSV/JSON export.
- PWA manifest and service worker for Add to Home Screen and offline app-shell caching.

IMPORTANT LIMITATIONS
1. This is a starter app package, not a hosted public website or an App Store app. It must be hosted at an HTTPS address before iPhone installation.
2. Data is saved in the browser's local storage on the device. It does not automatically synchronize to your computer or Google Drive yet.
3. Export JSON backups regularly. CSV exports can be imported into Google Sheets or Excel.
4. Offline caching stores the app shell after the first online load. Photos and entries are stored locally in Safari; do not clear website data without exporting a backup.
5. Google Drive/Sheets automatic synchronization is not configured. It needs a secure Google-authorized integration and hosting setup.
6. Relative weight (Wr) is not calculated yet. The app collects species, length and weight, but standard weight must be calculated using a validated species-specific standard-weight equation or table. No formula is guessed or substituted.

IPHONE INSTALLATION
1. Upload the contents of this folder to an HTTPS static host (for example, GitHub Pages or another static web host).
2. Open the published HTTPS URL in Safari on your iPhone.
3. Tap the Share icon.
4. Choose "Add to Home Screen".
5. Enable "Open as Web App" if offered, then tap Add.
6. Launch the new Fishing Fieldbook icon. Visit the app once while online so its app files can be cached for offline use.

COMPUTER REVIEW
- On the phone, open Backup and download the JSON backup and CSV files.
- Transfer the CSV files to your computer and import them into Google Sheets or Excel.
- To move the complete data set to another device, use the JSON backup and Restore function.

NEXT DEVELOPMENT STEPS
- Host the app at an HTTPS URL.
- Add secure Google Sheets/Drive synchronization.
- Add validated standard-weight equations/tables and compute Wr for each supported species.
- Expand analysis charts and seasonal comparisons.
