# Pitch Marker

A phone web app for laying out soccer pitches with GPS, built around getting the corners square (90°) using the phone camera and gyroscope.

- Pitch sizes for Football Victoria juniors (MiniRoos 4v4, 7v7, 9v9 and junior 11v11) and seniors, or any custom size. Junior sizes are typical figures, so check your association's rules.
- **Sight mode (main method):** a camera + gyroscope optical square. Stand over corner A, put the crosshair on cone B and lock it, then turn until the screen reads 90.0°. A guide line shows where the helper should place the next cone. You can also measure the angle of an existing corner.
- **Square:** tape-measure checks (diagonals and 3‑4‑5 triangle) that tell you how far to move the cones.
- **GPS backup:** averaged GPS corner A and direction point B, calculated corners and marks, and live walking directions. Phone GPS is only good to about 1–3 m.
- Works offline once loaded, and can be installed to your home screen.

## Accuracy

Phone gyros hold about ±0.3–0.5° over a quick turn, which is about 87 cm at most over 100 m. Stand directly over the cone, sight the base of the far cone, and swing back to the locked cone to check for drift (it should read 0.0°). Then finish with the tape checks.

## Running it

Browsers only allow GPS on `https://` pages, so host the folder somewhere with https:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Netlify Drop:** drag the folder onto app.netlify.com/drop.

Open the link on your phone and choose "Add to Home Screen".

It's plain HTML, CSS and JS with no build step. Files: `index.html` (the app), `manifest.json`, `sw.js` (offline cache), `icon.svg`.
