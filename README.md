# Pitch Marker

A phone web app for laying out soccer pitches with GPS, built around getting the corners square (90°) using the phone camera and gyroscope.

Pitch sizes for Football Victoria juniors (MiniRoos 4v4, 7v7, 9v9 and junior 11v11) and seniors, or any custom size. Junior sizes are typical figures, so check your association's rules.

## How it works (Android AR)

1. Put down **cone A**. Aim the dot at it and tap **Set A**.
2. Point the dot roughly where you want **cone B**. The whole pitch, in true proportion, appears on the ground through the camera and follows the dot. Tap **Set direction** (and flip sides if needed).
3. Follow the **yellow line on the ground** to B and put the cone in the ring.
4. Repeat for **C** and **D**. Every corner is 90°.
5. Pick what to mark next from the menu, and follow the line to each cone:
   - **Goals:** 4 posts, centred on each goal line (goal width set per age group (FV MiniRoos: 4v4 2 m, 7v7 3 m, 9v9 5 m) and editable).
   - **Centre line:** a halfway cone on each touchline plus the centre spot.
   - **Boundary cones:** cones along all four lines at 5, 10, 15 or 20 m spacing, starting from the nearest one.
6. Walk back to A to see how much the tracking drifted, then check both diagonals with a tape. The app tells you how far to slide C and D if they differ.

Needs an Android phone with Chrome and "Google Play Services for AR" (ARCore). iPhone browsers don't support web AR.

## Accuracy

AR tracking drifts slowly as you walk, typically a few centimetres to a metre over a full-size pitch depending on light and grass texture. The walk back to A shows the drift, and the tape check on the diagonals fixes it.

## Running it

Browsers only allow GPS on `https://` pages, so host the folder somewhere with https:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Netlify Drop:** drag the folder onto app.netlify.com/drop.

Open the link on your phone and choose "Add to Home Screen".

It's plain HTML, CSS and JS with no build step. Files: `index.html` (the app), `vendor/three.min.js` (3D library, kept local so it works offline), `manifest.json`, `sw.js` (offline cache), `icon.svg`.
