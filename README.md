# Pitch Marker

A phone web app for laying out soccer pitches with GPS, built around getting the corners square (90°).

- Pitch sizes for Football Victoria juniors (MiniRoos 4v4, 7v7, 9v9 and junior 11v11) and seniors, or any custom size. Junior sizes are typical figures, so check your association's rules.
- Capture corner A and a direction point B with averaged GPS. The app calculates corners B, C and D at exactly 90°, plus the halfway line, spots, penalty and goal areas, and goal posts.
- Live directions to each point: distance, compass arrow, and "X m towards the B end, Y m into the pitch".
- Square-up tools: a diagonal check and a 3‑4‑5 triangle check that tell you how far to move the cones.
- Practice mode (tap the map to move), works offline once loaded, and can be installed to your home screen.

## Accuracy

Phone GPS is good to about 1–3 m. The calculated layout is exactly square, but each cone placed by GPS can be a metre or two off. Finish with the tape checks in step 4 to get true 90° corners. For centimetre accuracy, use an external RTK GPS receiver. On Android it can feed the browser through the "mock location" developer setting.

## Running it

Browsers only allow GPS on `https://` pages, so host the folder somewhere with https:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Netlify Drop:** drag the folder onto app.netlify.com/drop.

Open the link on your phone and choose "Add to Home Screen".

It's plain HTML, CSS and JS with no build step. Files: `index.html` (the app), `manifest.json`, `sw.js` (offline cache), `icon.svg`.
