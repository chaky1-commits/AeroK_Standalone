# Aero K Aircraft Maintenance Manager — GitHub Pages

## Deploy
1. Create a new GitHub repository (for example `aerok-maintenance-manager`).
2. Upload **all files inside this folder** to the repository root: `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for the Pages URL shown in Settings → Pages, then open it in Chrome.

## Included
- Responsive HOME / MEL / DEFER / CMS / WORK / OCR pages.
- Shared search and aircraft registration filter.
- WORK grouped by ATA ascending.
- Add/edit/delete maintenance records.
- JSON backup/restore and CSV/JSON import.
- MEL revision JSON/CSV import.
- Browser OCR using Tesseract.js CDN (requires internet for the OCR engine).
- Browser local storage and basic offline app shell caching.

## Important limitations
- Data is stored in the current browser on the current device. GitHub Pages does not provide a shared database or multi-user synchronization.
- OCR output is only a draft. Verify every extracted value against the source report before saving or using it.
- The initial records are explicitly marked DEMO DATA. Delete them and import approved operator data before operational use.
- This static app is not an approved maintenance information system and must not be used as the sole basis for maintenance or dispatch decisions. Verify against current approved operator documents and procedures.
- Tesseract.js is loaded from jsDelivr; first-time OCR requires internet access.
