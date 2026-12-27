# Campus Compass — VIVA College

A mobile-first campus directory built with plain HTML, CSS and JavaScript. No framework or backend is required.

## Run locally
1. Download and extract this ZIP.
2. Open `index.html` in a modern browser.
3. Search for a room number, room name, department or facility.
4. Select a floor to filter the directory.
5. Open a place card to read its status, landmark and guidance.
6. Scan the QR codes with a phone camera or use the direct links.

## Files
- `index.html` — page structure
- `styles.css` — responsive visual design
- `places.js` — manually editable array of place objects
- `app.js` — search (`filter()` and `includes()`), floor filtering, detail dialog, gallery and QR rendering
- `assets/images/` — selected, compressed campus photographs (14 active gallery images)
- `backups/original-images/` — unchanged copies of all 17 original image files from the uploaded ZIP
- `assets/qr/` — generated QR code PNG files
- `PHOTO_INVENTORY.md` — photo source and use notes
- `TESTING_CHECKLIST.md` — EdQuest test plan

## Data accuracy
The current `places.js` contains 216 entries: 199 entries marked in the source file as transcribed from the college room-allotment / facilities PDF, plus 17 student-reported or approximate entries. The referenced PDF is not bundled in this ZIP, so the 199-entry transcription has not been independently re-audited against the source document during this photo-cleanup pass. Preserve the existing records, but verify them against the current official college document before treating them as authoritative. The source entries document room/floor names only; exact walking turns, current usage, opening hours and room-specific photos are not assumed. Student-reported locations are separately labelled. The project notes a discrepancy: the official room list identifies Room 317 as IT Lab and Room 318 as Staff Room, while the reported IT Lab at Room 318 remains flagged for verification.

Some general facilities have no published floor assignment and are grouped under “Floor not specified”. Do not infer room numbers from blank or generic room entries.

## Official QR destinations
- College homepage: https://vivacollege.org/
- Admission process: https://vivacollege.org/Admission-process.aspx
- Eligibility: https://vivacollege.org/Admission-Eligibility.aspx
- University admission registration: https://muugadmission.samarth.edu.in/ (linked in the college's published admission notice; availability and current cycle must be checked before applying)

## Publish with GitHub Pages
1. Upload the contents of this folder to the root of your GitHub repository (keep the `assets` folder).
2. In GitHub, open **Settings → Pages**.
3. Select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
4. Wait for the deployment to finish and open the Pages URL.

## Photo cleanup
The active gallery contains 14 selected photographs. An exact duplicate and two low-quality gallery candidates were removed from the active image folder, but all 17 original image files are preserved unchanged in `backups/original-images/`. See `PHOTO_INVENTORY.md` for the comparison and processing notes.

## Important
This project is a navigation aid, not an official college publication. Confirm uncertain directions, gate access, room use and facilities with college staff. Conduct the EdQuest usability tests before presenting it as validated.
