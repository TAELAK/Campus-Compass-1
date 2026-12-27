# QR destination register

Checked on **25 December 2026**. Each QR image was decoded locally and its encoded destination matched the adjacent URL in `app.js`.

| Label | Destination | Evidence / scope |
|---|---|---|
| Official college website | https://vivacollege.org/ | Official VIVA College homepage. |
| Admission process | https://vivacollege.org/Admission-process.aspx | Official VIVA College admission rules and process page. |
| Admission eligibility | https://vivacollege.org/Admission-Eligibility.aspx | Official VIVA College eligibility page. Course-specific requirements should be rechecked against the latest prospectus / notice. |
| University admission registration | https://muugadmission.samarth.edu.in/ | Portal is named in VIVA College's official first-year degree admission notice for AY 2026–27: https://vivacollege.org/pdf/FIRST%20YEAR%20NOTICE%20-2026%20-27%20%282%29%20%281%29.pdf#page=1 |

## Important date warning

The University of Mumbai / Samarth portal URL is supported by the college's 2026–27 notice. That notice is for a past admission cycle as of 25 December 2026. The QR code is a shortcut to the portal, **not confirmation that applications are currently open or that the same portal / schedule applies to the next cycle**. Check the latest notice on the official college website before applying.

## Local QR decoding check

Decoded payloads from the four PNG files:

- `assets/qr/college-website.png` → `https://vivacollege.org/`
- `assets/qr/admission-process.png` → `https://vivacollege.org/Admission-process.aspx`
- `assets/qr/admission-eligibility.png` → `https://vivacollege.org/Admission-Eligibility.aspx`
- `assets/qr/university-registration.png` → `https://muugadmission.samarth.edu.in/`

A successful local decode confirms the QR image contains the intended URL. It does not guarantee that the destination website will always be online or that an admission portal is accepting applications.
