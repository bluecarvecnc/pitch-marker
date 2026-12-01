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

## Checking an existing field

Tap **Check an existing field**, then walk to each painted corner and tap where the lines meet. The app reports:

- all four corner angles, the side lengths against the chosen size, and both diagonals
- then, for **goals, penalty spots, penalty areas, goal areas and the centre line**, it shows a ring where each mark *should* be (worked out from the corners you tapped). Tap the real mark and it tells you how far out it is and which way.

At the end you get a pass/fail report you can copy. Pass marks follow the "pass if within" setting. Marking sizes are on the start screen. The 11v11 defaults are the Laws of the Game sizes; the MiniRoos penalty areas are set to 12 × 5 m, so confirm those with your association.

## Stopping drift: Re-align

AR tracking slowly drifts as you walk. To cancel it, stand at any cone you've already placed (or a corner you've marked when checking a field), tap **⌖ Re-align on a cone**, aim the dot at the bottom of the cone and tap **Re-align here**. The whole drawing snaps back onto that cone.

Re-align on a second cone at least 8 m away within 90 seconds and the app also corrects rotation. A good habit: re-align on the nearest corner before marking goals, the centre line or boundary cones, and on the two corners of a goal line before checking its goal and boxes.

## Accuracy

AR tracking drifts slowly as you walk, typically a few centimetres to a metre over a full-size pitch depending on light and grass texture. The walk back to A shows the drift, and the tape check on the diagonals fixes it.

## Running it

Browsers only allow GPS on `https://` pages, so host the folder somewhere with https:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Netlify Drop:** drag the folder onto app.netlify.com/drop.

Open the link on your phone and choose "Add to Home Screen".

It's plain HTML, CSS and JS with no build step. Files: `index.html` (the app), `vendor/three.min.js` (3D library, kept local so it works offline), `manifest.json`, `sw.js` (offline cache), `icon.svg`.
