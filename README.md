# Bubblebay

Two low-poly underwater driving games built with Three.js, set in Bubblebay, a seafloor town. You drive the Clamcar, a clam-shell car with a propeller.

- **Delivery** (`delivery.html`): drive around town, pick up packages and deliver them before the timer runs out.
- **Serpent Chase** (`chase.html`): an endless run toward the camera while a giant eldritch sea serpent chases you.

Open `index.html` to pick a game. No build step: each game is one HTML file that loads Three.js r128 from cdnjs. Serve the folder with any static server (for example `python3 -m http.server`) or GitHub Pages.

## Controls

| | Delivery | Serpent Chase |
|---|---|---|
| Drive | W/S or ↑/↓ | automatic |
| Steer | A/D or ←/→ | A/D or ←/→ |
| Boost | Shift | Shift |
| Jump | Space | Space |
| Other | N skip job, R reset, F full screen, P pause, M mute, G effects | F full screen, P pause, M mute, G effects, Enter retry |

In Serpent Chase the road starts almost empty and gets busier every 500 m: rows of obstacles come closer together, more lanes get blocked, and fewer obstacles can be jumped.

### Power-ups (Serpent Chase)

Glowing orbs appear on the road every 200 to 380 m, with a ★ warning chip at the bottom of the screen. Drive through one to collect it.

| Orb | Effect |
|---|---|
| Bubble Shield (cyan) | 8 s of immunity: obstacles you hit are smashed instead of slowing you |
| Boost Tank (gold) | Fills the boost meter, and boosting costs nothing for 5 s |
| Pearl Magnet (pink) | Pulls nearby pearls to the car for 10 s |
| Ink Blast (violet) | Squirts ink in the serpent's face and pushes it back 13 m |

### Hydra ambush (Serpent Chase)

When the serpent roars (at most once every few seconds after an ambush ends), the camera swings around behind the Clamcar so you look down the road ahead. A small brood serpent and a hydra rise beside the road and spit hydro jets. A red target mark shows where each jet will land: steer off it or jump. A hit slows you down like an obstacle does, and the Bubble Shield blocks it. After about 14 s they sink back into the sand and the camera swings back to the normal chase view. While the view is reversed, steering keys still follow the screen (left goes left).

To turn the ambush off, set `HYDRA_AMBUSH` to `false` in `chase.html`.

### Sea caves and new scenery (Serpent Chase)

Every 1500 m the road runs through a 300 m sea cave. The serpent can't follow you in, so it circles round over the rock and drops back in behind you at the far end. Inside, sunbeams fall through holes in the roof, and the road is full of gold treasure pearls (worth 3 each) and extra power-up orbs. Rocks also drop from the ceiling: a red target mark shows where each one will land. After each cave the scenery changes, from the town to the Kelp Forest to the Glow Reef and round again. `CAVE` and `CL` in `chase.html` set how often caves appear and how long they are.

### Performance

Scenery is merged into one mesh per material (about 700 draw calls per frame instead of 2,700), and kelp sways in the vertex shader. There is no frame cap, so the game runs at your display's refresh rate (120 Hz included). Render resolution drops automatically when frames run long and climbs back when there is headroom.

### Music and fps counter

Serpent Chase has its own looping chase theme, synthesized in the browser. It speeds up and gets fuller as the serpent closes in or a hydra ambush starts, and it sounds muffled and echoey inside sea caves. Delivery keeps its lighter town tune. M mutes both. Both games show a frame-rate counter at the top right: green at 55 fps or more, yellow from 30, red below 30.
