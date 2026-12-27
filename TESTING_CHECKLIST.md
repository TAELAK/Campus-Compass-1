# EdQuest testing checklist

## Functional checks
- [ ] Search by exact room number (for example, `112`).
- [ ] Search by room name (`Library`, `Gymkhana`, `IT Lab`).
- [ ] Search by alias (`VP`, `VCP`, `Wi-Fi`).
- [ ] Search for a term with no match and confirm the empty message.
- [ ] Clear the search and confirm popular places return.
- [ ] Select each floor and confirm only that floor's entries appear.
- [ ] Open a place card and close its details dialog.
- [ ] Confirm verification labels are visible and the Room 317/318 discrepancy is not hidden.
- [ ] Confirm all gallery images load and have captions.
- [ ] Scan each QR code using a phone camera and compare its destination with the adjacent clickable link.

## Mobile checks
- [ ] Test at 360px, 390px and 430px viewport widths.
- [ ] Confirm text is readable and buttons are easy to tap.
- [ ] Confirm no horizontal scrolling.
- [ ] Test on an actual Android/iPhone browser.

## EdQuest user testing
- [ ] Ask five people unfamiliar with the campus to find three assigned rooms each; record time and confusion points.
- [ ] Ask ten students what locations visitors commonly cannot find. Record answers without inventing results.
- [ ] Ask five people to scan each QR code; record scan success and correct destination.
- [ ] Fix issues, repeat failed tests and document the date/device/browser.

## Evidence to collect
- [ ] Screenshot of a successful room search.
- [ ] Screenshot of a place detail with verification label.
- [ ] Screenshot of floor filtering.
- [ ] Screenshot of the photo gallery.
- [ ] Screenshot of QR section and phone scan results.
- [ ] Test participant results and changes made.


## Automated checks completed during ZIP cleanup (25 December 2026)

- [x] `app.js` and `places.js` pass Node.js syntax checks.
- [x] The place data currently contains 216 entries with 216 unique IDs (199 entries in the official-source array and 17 separate student-reported / approximate entries).
- [x] A basic data search for Room 112 returns the library records; the official-source entry for IT Lab 317 is present.
- [x] `app.js` contains `filter()` and `includes()` for search.
- [x] All 14 image paths referenced by the gallery exist.
- [x] All four QR image paths referenced by the page exist.
- [x] All four QR PNG files were decoded locally; each payload matches its intended destination in `app.js`.
- [x] The exact duplicate image was identified by matching file content; originals were preserved in `backups/original-images/`.

## Still requires manual testing

- [ ] Search, floor buttons, detail dialog and clear-search interaction in a normal desktop browser.
- [ ] Visual check at 360px, 390px and 430px widths on an actual browser/device.
- [ ] Confirm no horizontal overflow and that all gallery images visibly load.
- [ ] Scan each QR code with a phone camera and confirm it opens the same destination.
- [ ] Confirm live official URLs remain available and check the current admission cycle before applying.
- [ ] Confirm the 199 official-source entries against the original college PDF (the source PDF is not included in this ZIP).
- [ ] Verify the Room 317 / Room 318 discrepancy and student-reported directions with college staff.

**Testing limitation:** A headless Chromium run did not complete in this environment, so no successful browser-rendering or mobile-device test is claimed. The checks marked above are limited to file, syntax, data-reference and QR-payload checks.
