# Aero K WebApp v9 – MEL / CDL / NEF Auto Lists

- Keeps the v8 dashboard layout, navigation, enlarged typography, Gmail import for DEFER/CMS, WORK page and Drive sync.
- Removes the extra aircraft-registration filter from the middle of the MEL page. The shared header Tail No. selector remains.
- Upload PDF, XLSX, XLS, CSV or JSON from MEL Entries, MEL Item, CDL or NEF.
- Extracts PDF text by page line; scanned PDFs can fall back to browser OCR when Tesseract is available.
- Normalizes ATA/Chapter, Item, title, effectivity, condition and remarks into a common record shape.
- Shows a Chapter/Item count and sample preview; user confirmation is required before registering parsed data.
- Uploading an MEL source populates both MEL Entries and MEL Item lists. CDL and NEF populate their own lists.
- Original source files are kept in browser IndexedDB; extracted list data is stored in localStorage and included in the existing Drive sync payload.

Important: PDF formats vary. Always verify extracted Chapter and Item records against the approved source revision before operational use. The app does not replace the controlled maintenance publication.
