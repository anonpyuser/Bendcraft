# Bendcraft — Conduit Bending Calculator

A mobile-friendly conduit bending calculator for electricians. Bendcraft is a static HTML/CSS/JavaScript application with no server or build dependencies.

## Features

- Offset, rolling offset, 3-point and 4-point saddle, 90° stub-up, back-to-back 90s, kick 90, and segmented bend calculations
- Inches and millimeters, with fractional-inch display
- Saved bend calculations using your browser's local storage
- Built-in touch keypad with large number buttons, backspace, clear, next-field navigation, and one-tap common fractions — no phone keyboard needed
- iPhone-friendly layout and **Add to Home Screen** support; the app opens straight into the bending calculator

## Run locally

Open `index.html`. For full browser features (especially clipboard, manifest, and installability), run a local static web server or host the site with HTTPS.

## Publish with GitHub Pages

1. Upload the **files in this folder** to the root of the `Bendcraft` repository (not the ZIP itself).
2. On GitHub, open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**. Select the `main` branch, `/ (root)`, and click **Save**.
4. Once deployment completes, the site is at `https://YOUR-USERNAME.github.io/Bendcraft/`.
5. On iPhone, open the site in Safari and choose **Share → Add to Home Screen**.

The site uses relative file paths, so it works at a GitHub Pages project URL as well as the root of a domain.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Conduit-bending calculator interface |
| `app.js` | Bend calculation logic and saved calculations |
| `measurement-keypad.js` | Touch-first number and quick-fraction entry |
| `measurement-keypad.css` | Keypad layout and tap-target styling |
| `manifest.json` | Web app metadata |
| `.nojekyll` | Bypass unnecessary Jekyll processing on GitHub Pages |

## Field accuracy

Calculations use theoretical centerline geometry unless otherwise noted. Confirm bender take-up, shoe radius, star/arrow conventions, minimum spacing, and job-specific requirements with the actual tool and manufacturer before fabricating conduit.

## Data privacy

Saved calculations reside in browser storage on the device where they were entered. They are not synced between devices or stored in GitHub.
