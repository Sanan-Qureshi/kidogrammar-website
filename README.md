# KIDOGRAMMAR website

A responsive static website for GitHub Pages. It uses plain HTML, CSS and JavaScript — no build tools or framework required.

## Files
- `index.html` — home page
- `python.html`, `cpp.html`, `data-science.html`, `machine-learning.html`, `astronomy.html` — individual course pages
- `styles.css` — site-wide styling
- `script.js` — small mobile-navigation interaction
- `assets/logo.webp` — supplied KIDOGRAMMAR logo

## Publish on GitHub Pages
1. Create a new GitHub repository (for example, `kidogrammar-website`).
2. Extract this ZIP and upload **all files and folders inside** it to the repository's root. Keep `index.html` at the root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages settings.

## Updating the website
- Edit course curriculum and project lists in the relevant course HTML file.
- Change colours, spacing and typography in `styles.css`.
- Replace `assets/logo.webp` if you have an updated logo, keeping the same filename.
- Update contact information in the HTML files if it changes.

## Notes
- The site is static and can be hosted on GitHub Pages for free.
- Google Fonts are loaded from Google Fonts; if a visitor is offline, fallback fonts will be used.
- The website describes the weekly Google Meet model and flexible timing. It does not include a booking or payment system.
- The Mathematics Support card now scrolls to a dedicated section, where the enquiry button opens a pre-addressed email with a suggested message.
- Course pages reflect the curriculum and project ideas supplied for this first draft.
