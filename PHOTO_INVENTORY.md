# Photo inventory — cleaned collection

## Active gallery images

All active gallery images are supplied by the project owner. They are stored as WebP files and are used as general campus photographs. They are **not assigned to individual rooms** unless the project owner has identified the location.

| File | Description / use | Notes |
|---|---|---|
| `assets/images/campus-exterior.webp` | College exterior | Kept as the single copy of an exact duplicate pair. |
| `assets/images/zudio-side-gate.webp` | Zudio-side gate | The project owner identified this photograph as the Zudio-side entrance. Gate access still needs confirmation. |
| `assets/images/campus-aerial.webp` | Aerial campus view | General campus view. |
| `assets/images/central-courtyard-daylight.webp` | Central courtyard / atrium | General architectural view. |
| `assets/images/atrium-upward-view.webp` | Atrium looking upward | Distinct angle; retained. |
| `assets/images/atrium-interior.webp` | Atrium interior | Distinct view; lower resolution but useful as a separate angle. |
| `assets/images/atrium-vertical-view.webp` | Vertical atrium view | Distinct portrait framing; retained. |
| `assets/images/atrium-roof-view.webp` | Atrium roof view | Distinct upward view; retained. |
| `assets/images/atrium-student-area.webp` | Atrium student area | General campus view. |
| `assets/images/staircase-area.webp` | Staircase area | Retained as a distinct view; the exact staircase is not mapped to a floor. |
| `assets/images/interior-corridor-2.webp` | Interior corridor | Cropped to remove visible video-player controls; brightness, contrast and sharpness adjusted lightly. The photo still has limited detail in shadow areas. |
| `assets/images/classroom-view.webp` | Classroom | General classroom view; no room number inferred. |
| `assets/images/curved-upper-walkway.webp` | Curved upper-floor walkway | General architectural view; exact floor not asserted. |
| `assets/images/atrium-wide-view.webp` | Wide atrium view | Slightly soft but distinct wide-angle view; retained. |

## Duplicate and quality decisions

- **Exact duplicate:** `campus-exterior.webp` and `campus-front-view.webp` have identical SHA-256 content and identical 1000×1000 dimensions. The active collection keeps `campus-exterior.webp` only.
- **Similar but not duplicates:** `interior-corridor-1.webp` and `interior-corridor-2.webp` show a similar corridor area. The second image is clearer and contains readable signage; it is retained in the gallery. The first is visibly soft / motion-blurred and is excluded from the active gallery.
- **Low-detail image:** `interior-floor-view.webp` is a tilted, soft close view of the floor and does not add a strong navigational reference. It is excluded from the active gallery.
- **Distinct atrium views:** the upward, vertical, roof, wide, student-area and interior atrium photographs show different viewpoints and have been retained rather than treated as duplicates.
- No aggressive sharpening, AI reconstruction, invented detail or room-specific association was applied.

## Original-image backup

The original 17 WebP files from the uploaded ZIP are preserved unchanged in `backups/original-images/`. This includes the exact duplicate and the two lower-quality images excluded from the active gallery. Nothing unique was permanently deleted.

## Processing notes

- Original photographs were already WebP-compressed and generally small enough for a mobile-first site, so they were not batch-recompressed.
- `interior-corridor-2.webp` is the only active image edited in this cleanup: cropped from 1131×584 to 1036×548 to remove visible playback controls, then lightly brightened, contrasted and sharpened.
- The 14 active image files are stored in `assets/images/`.
- General campus photos remain general gallery images. The Zudio-side gate is the only photo location explicitly identified by the project owner.
