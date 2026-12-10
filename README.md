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
