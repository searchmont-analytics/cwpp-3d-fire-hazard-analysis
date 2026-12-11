# CWPP 3D fire hazard analysis: practice yard

A browser-based 3D practice yard for learning FireSmart home ignition zone assessments. Students orbit or walk around a fictional house and yard, click the fuel and structure items they would note on a home assessment, choose each item's zone and the best fix, and get a score at the end.

Built as a prototype for Community Wildland Fire Protection Plan (CWPP) course facilitators, so every student works through the exercise themselves instead of watching.

## What's in it

- A house with an attached deck, a driveway, a shed, a fence and a treeline, built from simple shapes in three.js
- 14 assessable items across the Immediate (0–1.5 m), Intermediate (1.5–10 m) and Extended (10–30 m) zones, including a few that are already FireSmart
- Zone rings measured from the house and its attached deck, and a distance readout that works like a measuring tape
- Orbit and first-person walk modes (W A S D or arrow keys, on-screen arrows on touch screens)
- A score summary with a "Copy my results" button for pasting into the course chat
- A "FireSmart'd view" that shows the same yard after mitigation
- A facilitator view that marks every item, and a hard mode with no hover highlight

## Running it

It is a single static page (`index.html`). three.js loads from the jsDelivr CDN, so it needs an internet connection but no build step or server code.

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root.
- **Locally:** serve the folder with any static server, for example `python3 -m http.server`, then open `http://localhost:8000`. Opening the file directly from disk may be blocked by the browser because it uses ES modules.

## Notes

- The property is fictional.
- Assessment guidance follows FireSmart Canada's Home Ignition Zone principles. This is an unofficial prototype, and the answer key should be reviewed against current course materials before use.
