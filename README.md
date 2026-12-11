# PACUSA Student Hub — Homepage starter

This is the first frontend milestone for PACUSA Student Hub.

## Included
- Responsive public homepage
- PAC-inspired green, gold and white visual direction
- Sample upcoming-event cards
- Digital meal-pass explainer
- Student Voice preview page
- Mobile navigation

## Important status
This is a **frontend prototype**, not a live registration system. Event cards are sample content. Registration, unique student-number enforcement, QR generation/redemption, feedback submission and administrator tools require the backend and database integration in later phases.

## Branding note
The public PAC University materials show a green, gold/yellow and white identity. An official downloadable brand guide with exact HEX values was not located during initial research, so the CSS uses an approximate web palette:
- Deep green: `#14543b`
- Dark green: `#0d3d2b`
- Gold: `#d8b65c`
- White: `#ffffff`
- Warm cream: `#f7f5ed`

Replace these with approved PAC University brand values and use an authorised PACUSA/PAC University logo asset before public launch. Do not treat the text-based P mark as the official university logo.

## Preview locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Create a GitHub repository named `pacusa-student-hub`.
2. Upload the contents of this folder to the repository root (not the outer ZIP folder).
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. GitHub will provide the published Pages URL.

## Next build steps
1. Create the Node.js/Express backend.
2. Configure Firebase Admin credentials as environment secrets on the backend host.
3. Implement atomic uniqueness for student registration numbers and per-event registrations.
4. Add administrator authentication and role-based access.
5. Connect events and announcements to Firestore.
6. Generate signed/unguessable meal pass identifiers and validate redemption server-side.
7. Add feedback moderation and audit logs.

Never put Firebase Admin service-account credentials or other server secrets in this GitHub Pages frontend.
