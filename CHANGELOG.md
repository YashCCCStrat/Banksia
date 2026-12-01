# Changelog

All notable changes to Banksia Drive are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### To do
- Test the on-screen touch controls on a real phone or tablet (they were not tested on a physical touch device).
- Optional: vendor Three.js into the repo so the page works without the CDN.

## [1.1.0] - 2026-12-01

Charts instead of paragraphs, and a vehicle to choose. The page now has four ways to travel and the cards show what each group said in the survey.

### Added
- **Vehicle choice**: car, bus, bike and walk, switched with buttons or keys `1` to `4`. Each has its own model, speed, steering, camera distance and collision size.
- **Survey voice panel** ("How do you travel?"): stacked bar of that group's priorities, typical trip-time bar, and a hint for the vehicle. Group sizes: car drivers 280, public transport users 73, cyclists 36, walkers 67. Cyclists are flagged as a small group.
- **Game mechanics** (illustrative, not forecasts):
  - Car: the queue on the Greendale road caps speed at 5 and a "stuck" timer counts the delay.
  - Bus: three yellow stop rings on the Outer Banksia road; stop inside one for about a second to board passengers (4, 6 and 5). A scheduled bus also runs the route.
  - Bike: green bike lanes on the North Banksia road give a speed bonus; riding in traffic drains a comfort meter. Close calls are counted.
  - Walk: zebra crossings keep comfort up; crossing the road near traffic drains it. Crossings used are counted.
- **Commute challenge**: starts at the Outer Banksia road end and times you to the roundabout, per vehicle. Times appear in the panel and in the summary card. Labelled "game speeds, not real travel times".
- **Infographic cards**: tiles for headline numbers, donut chart of priorities, waffle charts ("of 100 people"), gauge for the Outer Banksia rating, rating-distribution bar, dot plot of ratings by area, per-mode bar charts with a YOU marker, evidence-strength meters, warning callouts and pill-style area chips.
- A "YOU" strip on each priority card shows the percentage for the vehicle you chose.
- Extended `window.__banksia` test handle (`setMode`, `startCommute`, `STOPS`, `S`, `resetRun`, `mode`).

### Changed
- Card text cut to a short priority line plus charts; limitations are shown as callouts and meters.
- Area label now uses pills (people, % drive, rating, % long trips, top pick).
- Left panel now holds the priority list and the vehicle panel and scrolls on short screens.

### Testing performed
- Headless Chrome: no page errors across all four vehicles and all five cards.
- Speeds after 1.8 s of throttle: car 15.3, bus 6.95, bike 8.48, walk 2.82.
- Bus stops: all 3 registered and 15 passengers boarded.
- Comfort: bike on the road fell to 65 in 4 s; in the bike lane it stayed at 100.
- Commute challenge completed for car, walk, bike and bus from shortened test starts; times shown in the summary card.

### Known limitations
- The survey cannot predict mode switching. The vehicle choice shows what each group said; it does not simulate behaviour change.
- Game speeds, queues and comfort values are invented for play.
- Software rendering in the test browser ran at about 10 frames per second, so frame-rate on real devices is untested.
- Touch controls still untested on a physical device.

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

[Unreleased]: https://github.com/YashCCCStrat/Banksia/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/YashCCCStrat/Banksia/releases/tag/v1.1.0
[1.0.0]: https://github.com/YashCCCStrat/Banksia/releases/tag/v1.0.0
