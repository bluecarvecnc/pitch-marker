# Pitch Marker

A phone web app for laying out soccer pitches with GPS, built around getting the corners square (90°) using the phone camera and gyroscope.

Pitch sizes for Football Victoria juniors (MiniRoos 4v4, 7v7, 9v9 and junior 11v11) and seniors, or any custom size. Junior sizes are typical figures, so check your association's rules.

## How it works

The app walks you through one step at a time, using the phone camera as a crosshair and the gyroscope to measure the turn:

1. **Cone A**: put the first corner down and say which side the pitch goes.
2. **Cone B**: stand over A, lock the crosshair along the goal line. Your helper tapes the goal-line length and steps into the crosshair.
3. **Cone C**: stand over B, lock on A, turn until it reads 90.0° (goes green). Your helper tapes the touchline length into the crosshair.
4. **Cone D**: stand over C, lock on B, turn 90°, and your helper tapes the goal-line length.
5. **Verify**: tape D→A and both diagonals. If the diagonals differ, the app tells you exactly how far to slide C and D.

## Accuracy

Phone gyros hold about ±0.5° over a quick turn. Stand directly over each cone and aim at the base of the far cone. The diagonal check at the end corrects whatever error is left.

## Running it

Browsers only allow GPS on `https://` pages, so host the folder somewhere with https:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Netlify Drop:** drag the folder onto app.netlify.com/drop.

Open the link on your phone and choose "Add to Home Screen".

It's plain HTML, CSS and JS with no build step. Files: `index.html` (the app), `manifest.json`, `sw.js` (offline cache), `icon.svg`.
