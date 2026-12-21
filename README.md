# Bubblebay

Two low-poly underwater driving games built with Three.js, set in Bubblebay, a seafloor town. You drive the **Clamcar**, a clam-shell car with a propeller.

![The Bubblebay game picker](docs/images/menu.jpg)

| | |
|---|---|
| **Delivery** (`delivery.html`) | Drive around town, pick up packages and deliver them before the timer runs out. |
| **Serpent Chase** (`chase.html`) | An endless run toward the camera while a giant eldritch sea serpent chases you through town, kelp forests and sea caves. |

**Contents:** [Getting started](#getting-started) · [Delivery tutorial](#delivery-tutorial) · [Serpent Chase tutorial](#serpent-chase-tutorial) · [Tips](#tips) · [Tuning](#tuning) · [Performance](#performance) · [Project files](#project-files)

---

## Getting started

There's no build step. Each game is one HTML file that loads Three.js r128 from cdnjs.

1. Clone the repository.
2. Serve the folder with any static server, for example:
   ```sh
   python3 -m http.server 8000
   ```
3. Open <http://localhost:8000> and pick a game. You can also link straight to a game with `index.html#delivery` or `index.html#chase`.

GitHub Pages works too: point it at the `main` branch.

### Phones and tablets

Both games work on phones and tablets. On a touch screen the game fills the whole screen and shows a steering pad and buttons drawn in the Clamcar's colours:

| Button | What it does |
|---|---|
| Steering pad (bottom left) | Put your thumb anywhere in the lower left of the screen and the pad jumps under it. Drag left or right to steer: a short drag for a gentle turn, a full drag for a sharp one. Let go to straighten up. |
| Propeller (**Boost**) | Hold to bubble-boost. The ring around it shows how much boost is left. |
| Hopping Clamcar (**Jump**) | Tap to jump. In Serpent Chase it pulses yellow when something you should jump is coming. |
| Green and pink chevrons (**Go**, **Brake**) | Delivery only: drive forward, brake and reverse. |

The game pauses by itself when you switch apps or lock the screen. The pause menu has the water-effects switch, and in Delivery also **Skip this job** and **Back to start**.

**Phones play in landscape.** On Android the screen locks sideways once the game goes full screen. iPhone browsers don't let a website lock the screen, so a phone held upright gets a "Turn your phone sideways" screen instead, and a run pauses if you turn the phone upright mid-game. Added to the home screen, Bubblebay opens full screen in landscape. Tablets can be held either way.

> Pressing **Play** switches to full screen. Press **F** to leave or re-enter it. If the browser blocks full screen, the game fills the window instead.

---

## Delivery tutorial

![Delivery: follow the red arrow](docs/images/delivery.jpg)

1. **Follow the red arrow.** It floats over the Clamcar and points to your next pickup. A yellow beacon marks the pickup spot itself.
2. **Drive into the beacon** to pick up the package. It appears on the car's roof, and the beacon turns mint green at the drop-off.
3. **Deliver it before the timer runs out.** Faster deliveries score more. If you run out of time, the package goes soggy and you get a new job.
4. **Use the minimap** (top right) to plan a route through the streets.
5. **Jump the urchins and crates** on the roads. A clean jump gives a **Clean jump!** and refills almost a third of your boost.

<img src="docs/images/controls-delivery.svg" alt="Delivery controls: W/S drive, A/D steer, Shift boost, Space jump, N skip job, R reset, P/M/F/G pause, mute, full screen, effects" width="640">

---

## Serpent Chase tutorial

### 1. The goal

The Clamcar drives on its own, toward the camera. The serpent is always behind it, on screen. Survive as long as you can. Your score is the distance you cover.

![Serpent Chase: the car drives toward the camera with the serpent behind it](docs/images/chase-run.jpg)

<img src="docs/images/controls-chase.svg" alt="Serpent Chase controls: A/D steer, Shift boost, Space jump, P pause, M mute, F full screen, G effects, Enter retry" width="640">

### 2. Read the HUD

- **Distance** and **level** are at the top left, with a bar showing progress to the next level.
- The **cyan meter** is your boost.
- The **red meter** shows how close the serpent is. When it fills, the screen pulses red, a heartbeat plays, and the serpent starts snapping.
- **Chips at the bottom of the screen** warn you about what's coming. The road comes from behind the camera, so these are your early warning:
  - **▲ Jump**: an urchin or crate. Jump it with Space.
  - **✕ Dodge**: a boulder or bone spire. You can't jump it, so steer around it.
  - **★ name**: a power-up orb.

Hitting an obstacle slows you down and lets the serpent close in. Passing one closely gives a **Close call!** and a little boost. Jumping cleanly over a yellow-warning obstacle gives a **Clean jump!** and a quarter of the boost meter, and back-to-back clean jumps without a hit give even more (up to 40% each).

### 3. Pearls, boost and power-ups

White pearls refill your boost. Hold **Shift** to bubble-boost away from the serpent.

<img src="docs/images/powerups.svg" alt="Power-up orbs: Bubble Shield, Boost Tank, Pearl Magnet, Ink Blast" width="640">

![The Bubble Shield around the Clamcar](docs/images/shield.jpg)

While a power-up is active, a timer chip shows under the HUD.

### 4. Levels

The road starts almost empty. Every 500 m you go up a level: rows of obstacles come closer together, more lanes get blocked, and fewer obstacles can be jumped. The serpent roars at each new level.

<img src="docs/images/run-timeline.svg" alt="Timeline of a run: Bubblebay to 1500 m, a sea cave, the Kelp Forest, another cave, then the Glow Reef" width="860">

### 5. The roar and the hydra ambush

Now and then the serpent rears up and **roars**, and a shockwave rolls out.

![The serpent roars](docs/images/roar.jpg)

Then the camera swings round **behind** the Clamcar, so you're looking down the road ahead. A purple brood serpent and a teal hydra rise from the sand beside the road and spit **hydro jets** at you.

- A **red target mark** appears where each jet will land. A ring closes in on it as the jet gets closer.
- **Steer off the mark** (or jump). A hit leaves you **Soaked!** and slows you down. The Bubble Shield blocks jets.
- Steering still follows the screen while the view is turned around: left is still left.
- After about 14 seconds the creatures sink back into the sand and the camera swings back.

<p>
<img src="docs/images/hydra-ambush.jpg" alt="Hydra ambush: hydras charge their jets while a red target mark appears on the road" width="49%">
<img src="docs/images/hydra-soaked.jpg" alt="A hydro jet splashes down on the Clamcar" width="49%">
</p>

### 6. Sea caves

Every 1,500 m the road runs into a **sea cave**. The serpent can't follow you in, so it circles round over the rock and drops back in behind you at the far end.

- Sunbeams fall through holes in the roof.
- **Gold treasure pearls** are worth 3 pearls each, and power-ups are more common.
- **Rocks drop from the ceiling.** A red mark shows where each one will land, so steer clear.

<p>
<img src="docs/images/cave-traps.jpg" alt="Inside a sea cave: a red target mark under a falling rock" width="49%">
<img src="docs/images/cave-treasure.jpg" alt="Inside a sea cave: rows of gold treasure pearls" width="49%">
</p>

### 7. New scenery

Each cave leads somewhere new: Bubblebay town, then the **Kelp Forest**, then the **Glow Reef**, and round again.

<p>
<img src="docs/images/cave-exit-kelp.jpg" alt="Leaving a sea cave into the Kelp Forest, the serpent dropping back in over the rock" width="49%">
<img src="docs/images/glow-reef.jpg" alt="The Glow Reef, with pale purple sand and glowing crystals" width="49%">
</p>

### 8. Getting caught

When the serpent reaches you, it rears up, strikes, swallows the Clamcar and burps. Then you see your distance, level, pearls and close calls. Press **Enter** or **Run again** to start a new run.

![The catch: strike, swallow, results](docs/images/catch-sequence.jpg)

---

## Tips

- **Watch the bottom of the screen.** Warning chips get bigger and brighter as obstacles get closer.
- **Save boost** for when the red meter is high, not for the empty road at the start.
- **Jump everything you can.** Clean jumps refill boost faster than close calls, and a jump streak pays more each time.
- **Thread pearl lines.** Each pearl refills almost a third of the boost meter, and a full meter lasts about three and a half seconds.
- **Ink Blast** is your panic button when the serpent is about to catch you.
- **In an ambush,** move as soon as a mark appears under you. The jets are aimed where you're going to be.
- **In caves,** you're safe from the serpent, so take risks for the gold pearls.

---

## Music and sound

Everything you hear is synthesized live in the browser, with no audio files. Serpent Chase has a looping minor-key chase theme. It speeds up and gets fuller as the serpent closes in or a hydra ambush starts, and it sounds muffled and echoey inside caves. Delivery has a lighter town tune. **M** mutes everything. Both games show an **fps counter** at the top right: green at 55 fps or more, yellow from 30, red below 30.

## Tuning

These constants near the top of each section in `chase.html` are easy to change:

| Constant | Default | What it does |
|---|---|---|
| `STEP` | `500` | Metres per difficulty level |
| `CAVE`, `CL` | `1500`, `300` | How often a sea cave appears, and how long it is (in metres) |
| `HYDRA_AMBUSH` | `true` | Set to `false` to turn the hydra ambush off |
| `PH` | `14` | How long an ambush lasts (in seconds) |

## Performance

Both games aim for at least 60 fps, on phones and tablets as well as computers.

- **Few draw calls.** Scenery is merged into a handful of meshes: plain-coloured pieces share one vertex-coloured material, so a whole 50 m stretch of Serpent Chase road, or a 100 m tile of the Delivery town, costs only a few draw calls. Serpent Chase now issues about 85 draw calls per frame (was 387) and Delivery about 72 (was 839).
- **Instancing.** The serpent's body plates, eyes and tentacles, and Delivery's 70 fish, are each drawn in one call. The serpent went from 212 meshes to 18.
- **Work on the GPU.** Kelp sways in the vertex shader in both games.
- **Lighter on touch devices.** Phones and tablets start at 1.25x resolution with a 1024 shadow map and a simpler post-effect buffer.
- **Automatic quality.** When frames keep running slower than 60 fps, the game first lowers its render resolution (not below 1x), then turns off shadows, then the water post effect. It never steps back down mid-session, so there's no flicker between settings.
- There's no frame cap, so the game runs at your display's refresh rate (120 Hz included).
- The water-effects switch is on **G** and in the pause menu, if you want a few more frames.

## Project files

```
index.html       game picker (#delivery / #chase)
delivery.html    Delivery
chase.html       Serpent Chase
manifest.webmanifest  home-screen app settings (full screen, landscape)
docs/images/     screenshots and diagrams used in this README
```
