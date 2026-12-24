# Aero K Aircraft Malfunction Status — Web Preview

## Open
Open `index.html` in a modern browser. The app is responsive for desktop and mobile widths.

## Pages
- HOME: Aero K dashboard, common search and aircraft selector.
- MEL: MEL Entries / MEL Item / CDL / NEF tabs, Chapter list and chapter detail view.
- DEFER: Flight Maintenance Log and Cabin Maintenance Log style listing.
- CMS: severity counts and warning records.
- WORK: ATA ascending grouped work history. It uses the same global header search and Tail No. selector; there is no separate WORK SEARCH.

## Data
This preview starts with clearly illustrative sample records. Data is saved in browser localStorage. Do not use sample data for maintenance decisions.

- Work records: use JSON import by browser console/localStorage or extend the Records import flow. Expected fields include `registration`, `ata`, `date`, `flight`, `route`, `occ`, `type`, `malfunction`, `correctiveAction`, `kind`, `severity`.
- MEL revision: use JSON or CSV. JSON may contain arrays under `MEL Entries`, `MEL Item`, `CDL`, `NEF`, plus optional `revision`. CSV columns should include `chapter`, `chapterTitle`, `item`, `title`, `category`, `condition`, `remarks`; choose the destination category when prompted.

## Limitations
This is a front-end preview, not a deployed multi-user production service. Browser localStorage is device/browser-specific. PDF and Excel revision extraction, live Google OAuth, KakaoTalk web share intake, production OCR, access control, server database, and synchronization require backend/integration work. The original Android ML Kit OCR workflow remains in the supplied Android source; this static web preview does not claim to perform OCR. Always verify maintenance information against the current approved operator documents.
