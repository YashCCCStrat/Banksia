# Changelog

All notable changes to Banksia Drive are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### To do
- Enable GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root) so the live site is reachable at https://yashcccstrat.github.io/Banksia/. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).
- Test the on-screen touch controls on a real phone or tablet (they were not tested on a physical touch device).
- Optional: vendor Three.js into the repo so the page works without the CDN.

## [1.0.0] - 2026-12-01

First release: a single-page, drivable 3D map of the fictional City of Banksia that presents three strategic mobility priorities from a 500-response survey.

### Added

**World and scene**
- Island-shaped world (radius 190 units) surrounded by sea, with a sandy shore ring and a drivable limit at radius 176.
- Five districts laid out as circular pads: Banksia Central (hub, radius 38), North Banksia, Rivergum, Outer Banksia and Greendale (radius 34 to 36 each).
- Roads from a central roundabout to each outer district, plus a short entry road with an arch ("CITY OF BANKSIA"). Road width is 8 units with a dashed centre line.
- A banksia-flower sculpture on the roundabout island.
- Buildings generated per district with a seeded random generator (seed 2025), so the layout is the same on every load. Central has tall towers (6 to 18 units); other districts have low houses with pitched roofs. Density per district: Central 30, North 16, Rivergum 15, Greendale 8, Outer 7.
- Instanced trees (trunk and cone foliage with five green shades), densest in Greendale (about 90), plus scattered trees across the island.
- A decorative river in Rivergum that acts as a solid obstacle.
- Ambient traffic (six cars) travelling back and forth on the North, Rivergum and Outer Banksia roads.
- Drifting low-poly clouds, hemisphere and directional lighting, soft shadows that follow the car, and distance fog.

**Driving**
- Arcade car physics: acceleration, reverse, drag, brake, boost, speed-dependent steering and wheel spin, front-wheel steering visuals, body roll and pitch, and brake lights.
- Circle colliders for buildings, trees, the roundabout island, the river, the bus and shelter, and the arch posts. Hitting an obstacle pushes the car out and slows it.
- Smooth third-person chase camera with speed-based distance, height and field of view. A slow orbit camera is shown behind the intro screen.
- Keyboard controls (W A S D or arrow keys, Shift to boost, Space to brake, R to reset) and on-screen buttons on touch devices.

**Survey content**
- Four beacons with floating labels, pulsing rings and light beams:
  - Pink "Read this first": how far the numbers can be trusted.
  - Blue Priority 1: Public transport that works for the fringe (Outer Banksia bus stop and bus).
  - Green Priority 2: Safer crossings and active travel for people who do not drive (Central zebra crossings, protected bike lanes and pedestrians).
  - Orange Priority 3: Targeted road performance, not blanket capacity (Greendale queue of cars and traffic light).
- Each priority card uses four parts: Priority, Evidence, Who or where, Limitation, plus a bar chart of how each travel mode chooses that priority.
- An area chip that appears inside each district with its respondent count, share who drive, public transport rating, share of trips of 46 minutes or longer, top priority and a margin-of-error note.
- A summary card, unlocked after all three priorities are visited.

**Interface**
- Intro screen, left-hand progress list with "Go" buttons that move the car to each beacon, a round minimap (north-up, car heading, beacon markers that shrink once visited), a toast message when all three priorities are visited, and a controls hint bar.
- Responsive layout: on narrow screens the card becomes a bottom sheet and the HUD shrinks.
- Keyboard focus outlines on buttons, ARIA labels on the canvas, card and controls, and a reduced-motion setting that switches off card and toast transitions.
- A fallback message if Three.js cannot be loaded.

**Repository**
- `README.md`, `CHANGELOG.md` and the `docs/` folder (documentation, data and method notes, deployment guide).
- `.nojekyll` so GitHub Pages serves the page as plain static files.

### Fixed during development (before release)
- Brake lights crashed the render loop because the tail-light material was referenced as a mesh. The loop now updates the material colour directly, and the queue of cars in Greendale gets red brake lights the same way.
- Removed leftover placeholder code from the teleport function used by the "Go" buttons.
- Scene lighting was too bright and washed the grass out to cream. Hemisphere light went from 0.78 to 0.58 and sun light from 0.9 to 0.6.

### Testing performed
- Loaded in headless Google Chrome with a software WebGL renderer: no page errors, only a harmless GPU performance warning.
- Drove forward from the spawn point and confirmed the car moves.
- Used the progress buttons to reach each of the four beacons: each card opened, each beacon was marked visited, the counter read "3 of 3 priorities visited" and the summary button appeared.
- Reviewed screenshots of the intro, the roundabout, and the Priority 1, 2 and 3 cards.
- Checked every figure on the cards against the survey analysis (see [docs/DATA-AND-METHOD.md](docs/DATA-AND-METHOD.md)).

### Known limitations
- The data and city are fictional, and the survey data appears synthetic (see the data notes).
- The scenery is illustrative and is not measured.
- Needs WebGL and an internet connection (Three.js r128 loads from cdnjs).
- Touch controls were not tested on a physical device.
- Collisions use simple circles, so cars can clip corners of large buildings.
- No sound.

### Corrections to earlier statements made while preparing this release
- Outer Banksia's 73% car-driver share is indicative only: the overall area-by-mode test gives p of about 0.11. The card now says so.
- Priority by travel mode is the one strong pattern (p below 0.001). An early pass of the analysis did not test it; it was added when the analysis was repeated using the "look at it another way" step.

[Unreleased]: https://github.com/YashCCCStrat/Banksia/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/YashCCCStrat/Banksia/releases/tag/v1.0.0
