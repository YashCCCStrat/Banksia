# Banksia Drive

An interactive 3D map of the fictional City of Banksia. Drive a car to three beacons to explore the three strategic mobility priorities that come out of a 500-response transport and mobility survey.

Each priority is shown in four parts: Priority, Evidence, Who or where, and Limitation.

**Live site:** https://yashcccstrat.github.io/Banksia/

## Controls

- Drive: W A S D or arrow keys (on-screen buttons on touch devices)
- Boost: Shift
- Brake: Space
- Reset the car: R

## Notes

- The survey and the city are fictional (a workshop exercise).
- The numbers on the cards come from the survey data. The scenery (queues, bus stop, crossings) is illustrative and is not measured.
- Area-level figures rest on 85 to 113 respondents each, so they carry about ±10 points of margin. The strong pattern is that priorities differ by travel mode.

## Documentation

- [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md): what it does, controls, the three priorities, world layout, code map, driving model, how to change things, testing and limitations
- [docs/DATA-AND-METHOD.md](docs/DATA-AND-METHOD.md): where every number comes from, the tests used and the data quality findings
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md): publishing with GitHub Pages, updating and troubleshooting
- [CHANGELOG.md](CHANGELOG.md): version history

## Running locally

It is a single static page. Open `index.html` in a browser. It loads Three.js (r128) from cdnjs, so it needs an internet connection.


## What is new in 1.1.0
Choose to travel by car, bus, bike or on foot (keys 1 to 4), see what people who travel that way said in the survey, and race the commute challenge. Cards now use charts instead of paragraphs. The game parts are illustrative; see [CHANGELOG.md](CHANGELOG.md).
