# Riya & Siddhesh — Wedding Invitation

A mobile-first, scroll-to-unfold wedding invitation for 19–20 January 2027.

## Included assets
- `assets/images/shiv-parvati-hands.webp` — the exact Shiva–Parvati joined-hands photo supplied by the couple (not AI-redrawn).
- `assets/images/rs-monogram.webp` — the exact gold R&S monogram image supplied by the couple.
- `assets/images/ganpati-mark.svg` — a small, fixed Ganpati emblem at the top of the page.
- `assets/music/shiv-parvati-wedding-score.mp3` — optional instrumental background music. Guests must tap Play; browsers block autoplay.

## Preview locally
Open `index.html` in a browser. For a local server, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a public GitHub repository.
2. Upload the contents of this folder to the repository root (the `index.html` file must be at the root, with the `assets` folder beside it).
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
4. Wait for GitHub Pages to publish and open the URL shown in Settings → Pages.

Keep the folder structure intact. All images and audio are local relative paths, so they will travel with the site when uploaded.
