# Banksia Drive: documentation

Banksia Drive is a single static web page (`index.html`) that turns a transport and mobility survey into a drivable 3D world. It was built for a strategy workshop in which a "Strategy Team" for the fictional City of Banksia has to agree three balanced strategic mobility priorities from survey evidence.

Contents

1. [What it does](#1-what-it-does)
2. [How to use it](#2-how-to-use-it)
3. [The three priorities](#3-the-three-priorities)
4. [The world: layout and coordinates](#4-the-world-layout-and-coordinates)
5. [Architecture and code map](#5-architecture-and-code-map)
6. [Driving model and camera](#6-driving-model-and-camera)
7. [Interface and accessibility](#7-interface-and-accessibility)
8. [How to change things](#8-how-to-change-things)
9. [Performance notes](#9-performance-notes)
10. [Testing](#10-testing)
11. [Known limitations](#11-known-limitations)
12. [Glossary](#12-glossary)

Related: [DATA-AND-METHOD.md](DATA-AND-METHOD.md) (the survey analysis behind every number) and [DEPLOYMENT.md](DEPLOYMENT.md) (publishing the site).

---

## 1. What it does

- Shows a stylised island city with five districts connected by roads to a central roundabout.
- Lets the visitor drive a car around it.
- Places four glowing beacons in the world. Driving into a beacon opens a card:
  - a "Read this first" card about how far the numbers can be trusted,
  - three strategic priority cards, each in the four-part structure used in the workshop: **Priority** (what Council should focus on), **Evidence** (what supports it), **Who or where** (which cohorts or areas need attention) and **Limitation** (what we are still unsure about).
- Shows district-level survey figures in a small chip when the car is inside a district.
- Tracks which priorities have been visited and unlocks a summary card when all three are done.

The point of the format is to keep the evidence next to the place it concerns, and to keep the limitations as visible as the findings.

## 2. How to use it

### Controls

| Action | Keyboard | Touch |
|---|---|---|
| Accelerate | W or Up arrow | Up button |
| Reverse | S or Down arrow | Down button |
| Steer left | A or Left arrow | Left button |
| Steer right | D or Right arrow | Right button |
| Boost | Shift | not available |
| Brake | Space | not available |
| Reset the car to the entrance | R | not available |

Touch buttons appear on devices with a coarse pointer (phones and tablets).

### Suggested route

1. Press **Start driving**. The car starts at the entrance, facing the roundabout.
2. Drive into the pink "Read this first" beacon, just left of the entrance.
3. Visit priorities 1, 2 and 3 in any order. The left-hand list has a **Go** button for each beacon that moves the car near it.
4. When all three are visited a message appears and the **Open the summary** button is shown.

### Cards

- A card opens when the car enters a beacon's circle (radius 11 units).
- Press the cross to close the card. It stays closed until the car leaves the circle and comes back.
- The card also closes by itself when the car leaves the circle.

### Area chip

Inside any district circle (and when no card is open) a chip at the top shows: the area name, respondent count, share who mainly drive, average public transport rating out of 5, share of trips of 46 minutes or longer, the area's top priority, and a reminder that area figures carry about ±10 points of margin.

### Minimap

The round map at bottom left is north-up. Roads are dark lines, districts are pale circles, beacons are coloured dots (they shrink once visited) and the car is a triangle showing its heading.

## 3. The three priorities

These are the cards exactly as shown. The numbers are explained in [DATA-AND-METHOD.md](DATA-AND-METHOD.md).

### Priority 1: Public transport that works for the fringe
- **Priority:** make public transport a credible option for outer areas, starting where trips are longest and car use is highest.
- **Evidence:** 28.6% choose it as their top priority (±4 points), but it is not statistically ahead of road capacity (p about 0.36). 63% of public transport users choose it, against 25% of drivers. Outer Banksia rates public transport 2.73 out of 5, against 3.09 elsewhere (p about 0.003).
- **Who or where:** Outer Banksia (73% drive, 40% of trips take 46 minutes or longer). Rivergum (34%) and North Banksia (33%) also pick it first.
- **Limitation:** the low Outer Banksia score mostly comes from drivers (62 of its 85 respondents drive; only 9 use public transport). The survey cannot say whether the problem is frequency, coverage or reliability.
- **Scenery:** a bus and a shelter at the end of the long Outer Banksia road.

### Priority 2: Safer crossings and active travel for people who do not drive
- **Priority:** make walking, cycling and crossing roads safer, especially for people who do not mainly drive.
- **Evidence:** safer crossings is the top pick among walkers (30%), cyclists (31%) and car passengers (32%). Among non-drivers (n = 220), 59% choose walking, cycling or crossings, against 36% of drivers. Cycling safety is the worst-rated item (average 2.5 out of 5, half of respondents score it 1 or 2), and cyclists rate it no higher than drivers do.
- **Who or where:** walkers, cyclists and car passengers. People with an accessibility need (n = 48) and the 70+ group (n = 58, 38% choose walking or crossings) are indicative only.
- **Limitation:** the non-car groups are small (36 to 73 people each). Area and age differences are not significant. Combining three categories is an analyst choice: on their own, crossings (19.6%), cycling (14%) and walking (12.4%) each trail public transport.
- **Scenery:** zebra crossings on the four spokes near the roundabout, protected green bike lanes along the North Banksia road, and four pedestrians crossing.

### Priority 3: Targeted road performance, not blanket capacity
- **Priority:** fix the specific bottlenecks that frustrate drivers, and keep it in balance with the other modes.
- **Evidence:** road capacity is drivers' top pick: 39% (110 of 280). 56% of respondents mainly drive and 35% rate congestion 1 or 2 (average 2.89 out of 5). It is second overall at 25.4%, statistically level with public transport.
- **Who or where:** road capacity is chosen by 27 to 29% of respondents in four areas, but only 15% in North Banksia.
- **Limitation:** "capacity" is ambiguous: the survey cannot tell targeted fixes from new lanes. It can pull against priority 1, and the gap with public transport is within the margin of error.
- **Scenery:** a queue of six cars with red brake lights and a traffic light on the Greendale road.

### Summary card
- Two publics want different things: 64% of drivers choose public transport or road capacity, while 59% of non-drivers choose walking, cycling or crossings.
- A balanced set funds all three priorities. The data does not support claiming that public transport is clearly first.
- Next evidence to collect: why Outer Banksia rates public transport low (ask users and non-users separately), weighting to census, and a mode-by-area test.

## 4. The world: layout and coordinates

Units are arbitrary world units. The x axis points east, z points south (so north is negative z). The ground is a disc of radius 190 centred on (0, 0).

| District | Centre (x, z) | Radius | Buildings | Notes |
|---|---|---|---|---|
| Banksia Central | (0, 0) | 38 | 30 | Roundabout, towers, crossings, bike lanes |
| North Banksia | (0, -100) | 34 | 16 | |
| Rivergum | (100, -25) | 34 | 15 | River to the east (decorative, solid) |
| Outer Banksia | (85, 100) | 36 | 7 | Longest road (about 131 units); bus stop |
| Greendale | (-95, 50) | 34 | 8 | About 90 trees; queue of cars |

Other fixed positions

| Item | Position | Notes |
|---|---|---|
| Car spawn | (0, 30), facing north | Heading is 3.14159 radians |
| Entry road | (0, 12) to (0, 48) | Arch at z = 46 |
| Roundabout | centre (0, 0) | Asphalt radius 13, island radius about 6.6 |
| "Read this first" beacon | (-12, 30) | |
| Priority 1 beacon | on the Outer Banksia road at 84% of its length, 11 units to the side | |
| Priority 2 beacon | on the North Banksia road 27 units from the roundabout, 9.5 units to the side | |
| Priority 3 beacon | on the Greendale road at 55% of its length, 9.5 units to the side | |

The seeded random generator (seed 2025) means buildings, trees and cars appear in the same places every time.

## 5. Architecture and code map

Everything is in one file, `index.html`, with three parts: CSS, HTML for the interface, and one JavaScript block wrapped in an immediately-invoked function. The only external dependency is Three.js r128 loaded from cdnjs.

The script is organised in labelled sections:

| Section | What it contains |
|---|---|
| DATA | `MODE_LABELS`, `AREAS` (district positions, sizes, survey figures) and `CARDS` (all card text and chart values) |
| helpers | `$` element lookup, seeded random (`mulberry32`), `rr` random range, `pick`, `clamp` |
| renderer / scene | WebGL renderer, fog, camera, lights, ground, sea, shore, district pads |
| roads | `addRoad`, `spokes` list, `onSpoke` helper to position things along a road |
| roundabout | Roundabout disc, island, banksia sculpture |
| river | Decorative river and its colliders |
| beacon positions | `bPT`, `bACT`, `bROAD`, `bREAD`, and the `BEACONS` list (id, position, colour, label, badge) |
| placement test | `free(x, z, pad)` keeps buildings and trees off roads, beacons, the roundabout and other obstacles |
| buildings | Seeded placement and colliders |
| trees | One instanced mesh for trunks and one for foliage, with per-instance colours |
| car factory | `makeCar(colour)` builds the player and the other cars |
| scenery per beacon | Bus and shelter, crossings and bike lanes and pedestrians, car queue and traffic light, entry arch |
| ambient traffic | Six cars on three roads |
| clouds | Nine drifting cloud groups |
| beacons | Beam, ring, disc and label sprite for each beacon; district name sprites |
| car state and input | Keyboard and touch input, reset and teleport, `updateCar` |
| camera | `updateCamera` (orbit before start, chase camera after) |
| HUD | Progress list, card rendering, toast, summary button, start button |
| minimap | `drawMini` on a 2D canvas |
| loop | Per-frame update of the car, camera, beacons, chip, traffic, pedestrians, clouds, minimap and render |

A small debugging handle, `window.__banksia`, exposes the car, the beacons and a few functions. It was used by the automated test and is harmless in production.

### Data flow
1. `AREAS` and `CARDS` hold the survey numbers as plain values. Nothing is computed from the raw survey in the browser.
2. Beacons are created from the `BEACONS` list. Entering a beacon's radius calls `openCard(id)`, which builds the card HTML from `CARDS[id]`.
3. The area chip reads `AREAS` for whichever district contains the car.

## 6. Driving model and camera

### Car (all values per second unless stated)

| Parameter | Value |
|---|---|
| Top speed | 23 units/s (34 with boost) |
| Reverse top speed | 8 units/s |
| Acceleration | 20 (1.5 times that with boost), 42 when changing direction |
| Coasting drag | speed multiplied by exp(-0.9 dt) |
| Braking | speed multiplied by exp(-4.5 dt) |
| Steering rate | 1.9 rad/s at low speed, down to 1.1 rad/s at top speed |
| Steering grip | scales from 0 to 1 over the first 5 units/s, so the car cannot turn on the spot |
| Collision radius | 1.9 plus the obstacle's radius |
| Collision response | push out along the contact normal, speed multiplied by 0.6 |
| World limit | radius 176; speed multiplied by 0.6 on contact |
| Frame time cap | 0.05 s, so a slow frame cannot launch the car |

Reversing flips the steering direction so the car behaves like a real one.

### Camera
- Before the intro is dismissed the camera orbits slowly around the city.
- During play it follows behind the car. Distance is 12.5 plus 0.12 times speed. Height is 6.6 plus 0.05 times speed. Field of view is 55 degrees plus 0.28 times speed. The camera heading is smoothed so sharp turns do not snap.

## 7. Interface and accessibility

- Colours follow the workshop palette (teal, pink, blue, green, orange) on a light card background.
- Every card is a dialog region with live updates, and buttons have text or ARIA labels.
- All interactive buttons show a clear outline when focused with the keyboard.
- The "Go" buttons let people who find driving hard reach every card without steering.
- Cards use plain language, and all key numbers also appear as text (the bar charts are never the only source).
- `prefers-reduced-motion` switches off card and toast animation.
- Limits: the 3D scene itself is not readable by a screen reader, and the page cannot be fully operated without a pointer or keyboard that can drive. The progress list and cards are the accessible path to the content.

## 8. How to change things

### Edit the text or numbers on a card
Open `index.html`, find the `CARDS` object near the top of the script and edit the strings. The bar chart values are in the `chart` array and follow the order in `MODE_LABELS`: car drivers, car passengers, cyclists, public transport users, walkers.

### Update district figures
Edit the entries in `AREAS`: `n` (respondents), `drive` (% who drive), `pt` (average public transport rating), `long` (% of trips 46 minutes or longer) and `top` (text of the top priority).

### Move a beacon
Edit the lines that define `bPT`, `bACT`, `bROAD` and `bREAD`. The scenery for each priority is placed using the same road helper, so move it with the beacon.

### Make the world busier or quieter
Change the `dens` value of a district in `AREAS` (buildings), the tree targets in the trees section, and the loop that creates cars in the ambient traffic section.

### Change the look
Colours are hexadecimal numbers in the scene code (for example `0xa9d18e` for the grass) and CSS variables at the top of the stylesheet (`--teal`, `--pink`, `--blue`, `--orange`).

### Use real data instead of fixed numbers
The page stores finished numbers on purpose. To drive it from a data file, replace `AREAS` and `CARDS` with values loaded from a JSON file placed next to `index.html` and fetched at start-up. Keep the margin-of-error wording whenever the sample sizes change.

## 9. Performance notes

- Trees use two instanced meshes, so hundreds of trees cost two draw calls.
- Buildings are separate meshes (up to 76 in total), which is fine for this scale.
- The shadow map is 2048 by 2048 and covers an area of about 120 by 120 units around the car.
- Pixel ratio is capped at 2.
- If a device is slow, lower the shadow map size in the lights section, set the pixel ratio cap to 1, or reduce `dens` and tree targets.

## 10. Testing

Automated check (headless Chrome with a software WebGL renderer):
1. Load the page with Three.js served locally.
2. Click **Start driving**, hold the up arrow and confirm the car's position and speed change.
3. For each of the four beacons: move the car to it, drive forward, confirm the card opens and the beacon is marked visited.
4. Confirm the progress text reads "3 of 3 priorities visited" and the summary button is shown.
5. Confirm there are no page errors in the console.

Manual checklist before a release:
- Load in a current desktop browser and drive the whole route.
- Resize the window to phone width and confirm the card becomes a bottom sheet.
- Check every number on the cards against [DATA-AND-METHOD.md](DATA-AND-METHOD.md).
- Open on a phone and test the on-screen buttons (not yet tested on a physical device).

## 11. Known limitations

- Fictional city and apparently synthetic data. Do not use the numbers to make real decisions.
- Scenery is illustrative and is not measured.
- Needs WebGL and an internet connection (Three.js comes from cdnjs).
- Collisions use circles, so the car can clip the corners of large buildings.
- No sound.
- The touch controls have not been tested on a physical device.
- Area-level comparisons are weak: each area has only 85 to 113 respondents.

## 12. Glossary

| Term | Meaning |
|---|---|
| Beacon | A glowing marker that opens a card when the car drives into it |
| Spoke | A road from the roundabout to a district |
| Collider | An invisible circle used to stop the car passing through an object |
| Instanced mesh | One 3D object drawn many times in one call (used for trees) |
| Margin of error | The range within which the true value probably lies (here 95%) |
| Significant | Unlikely to be due to chance alone (here p below 0.05) |
| p-value | The probability of seeing a difference at least this large if there were no real difference |
| Wilson interval | A confidence interval for a percentage that behaves well for small samples |


## Version 1.1.0 additions

### Vehicles
| Vehicle | Key | Top speed (boost) | Notes |
|---|---|---|---|
| Car | 1 | 23 (34) | Slowed to 5 in the Greendale queue; stuck timer |
| Bus | 2 | 15 | Wide, stops inside yellow rings on the Outer Banksia road to board passengers |
| Bike | 3 | 9 (12.5) | +20% in green bike lanes on the North Banksia road; comfort meter |
| Walk | 4 | 4.2 (6.8) | Zebra crossings protect comfort; crossing near traffic drains it |

Speeds are game units per second, not real speeds.

### Comfort meter (bike, walk)
Comfort falls while on a road outside a bike lane or zebra crossing, faster when traffic is within 16 units, and recovers off-road, in a lane or on a crossing. Dropping below 35 counts as a close call; it re-arms above 60.

### Commute challenge
Button in the vehicle panel. Starts at the Outer Banksia road end and finishes within 15 units of the roundabout centre. The best time per vehicle is kept and shown in the summary card. Switching vehicle mid-run cancels it.

### Infographic components
Tiles, donut, waffle, gauge, rating distribution, dot plot, horizontal bars with a YOU marker, evidence meters (strong, moderate, weak, unknown), warning callouts, chips. All are inline SVG or CSS, no extra libraries.

### Group data used by the vehicle panel
Priority counts in order public transport, road capacity, safer crossings, cycling, walking: car drivers 69/110/40/31/30 (n=280); public transport users 46/1/13/5/8 (n=73); cyclists 5/5/11/9/6 (n=36); walkers 16/6/20/12/13 (n=67). Non-drivers combined: 74/17/58/39/32 (n=220). Trip-time distributions are percentages per group.
