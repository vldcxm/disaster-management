# Disaster Management — First Warning

An interactive disaster management and early warning app. It is a simulation
for practice and learning — it shows no live hazard data.

Drag a slider to simulate a flood, cyclone, earthquake, landslide, heatwave or
tsunami on an illustrated coastal village and watch the warning level change.

## What's inside

- **Monitor** — simulate hazards and see what would trigger the siren, with a
  status strip up top showing the level, what to do, and quick actions
- **Guide** — safety guides for each hazard
- **Prepare** — a three-day go-bag checklist, a family plan, a
  share-my-location card, and a clearly-labelled demo map of nearby help
  (buttons open a Google Maps search only when tapped)
- **Drill** — decision drills for before it happens for real
- **Respond** — an incident response board: send the right team to the worst case first
- **Game** — a flood rescue boat game with levels and a high score

## v2 preview (not yet live)

This folder is a preview build. On top of the live version it adds:

- A mobile-first status/action strip on Monitor (level + what to do +
  Call 112 / Share my location / Nearby help), synced with the simulation
- Offline support (PWA): `manifest.webmanifest`, `sw.js`, `icon.svg` — once
  loaded over HTTPS or localhost, the app shell is cached and it can be
  installed to the home screen
- A demo nearby-help map in Prepare (illustration only, not real places)
- A **Demo tour** button in the header: auto-walks Monitor → Game with captions (pause/next/exit, Esc to leave)
- One-tap share-my-location to family (only on tap; nothing sent automatically)
- Game polish: vibration on hits/pickups, saved sound preference, smoother
  pointer steering, auto-pause when the tab is hidden
- Entrance animation and micro-interactions on first open

## Run it

Open `index.html` in any browser. No build step
(only Google Fonts, which degrades gracefully offline).

Offline/install features need the app served over HTTPS or `localhost`
(service workers don't run from `file://`), e.g.:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Official sources linked in the app

- [IMD — India Meteorological Department](https://mausam.imd.gov.in)
- [INCOIS — Indian National Centre for Ocean Information Services](https://incois.gov.in)
- [NDMA Sachet — Common Alerting Protocol alerts](https://sachet.ndma.gov.in)

In danger? Call **112**.
