# Wrecking Cars — pendientes

The whole game lives in one file, `index.html`. It uses Three.js 0.165 from jsDelivr through an import map, with no build step.

## How to work on it
- **Physics.**
  - Rigid body at 120 Hz with raycast suspension and Pacejka-like tyres.
  - Crushing is energy-based: `crushDepth(E,F0)`.
  - The frame bends, panels swing on hinges, and cars can catch fire, leak fuel and explode.
  - Mechanical parts take damage: `car.cm = {eng,gbx,rad,str}`, plus temperature, oil, fuel, suspension, brakes and half-shafts. The K key shows the status panel.
- **Test hooks.** `window.__wc` exposes `player`, `cars`, `sim(sec)`, `openMenu`, `openHelp`, `cam(yaw,pitch,dist)`, `ignite`, `explode`.
  - `sim(sec)` runs the physics synchronously. Use it to test crashes, because a preview tab in the background throttles requestAnimationFrame.
  - The Help popup and the menu block input. Call `openMenu(false)` and `openHelp(false)`, and set `player.input.handbrake=0`.
  - A fresh car: `dispatchEvent(new KeyboardEvent('keydown',{code:'KeyR'}))`.
- **Local preview.** Serve the folder with a local server and replace the jsDelivr three URL with a local copy of `three@0.165.0` if there is no network.
- **Rules.**
  - Do not use subagents; the user asked for everything to be done directly.
  - Reply to the user in Spanish, briefly.
  - Original names, no copyrighted characters or art: the items are realistic adaptations.

## 1. Main menu (requested)
- A real start screen before entering the world: title WRECKING CARS, plus buttons:
  - MUNDO LIBRE
  - CARRERA ONLINE (crear sala / unirse con código)
  - PRÁCTICA CON BOTS
  - GARAJE (elegir coche y color)
  - CONTROLES
  - AJUSTES (calidad gráfica, AO, volumen)
- Today `#menu` is only a car picker with a CONDUCIR button, and Esc opens it. Keep Esc as the in-game pause/selector, and add "Volver al menú principal".
- Keep the controls popup with "No volver a mostrar" (localStorage `wreckingcars.hideHelp`).

## 2. More cars (requested)
- There are 8 models in `MODELS`: sedan, hatch, pickup, coupe, suv, muscle, van, wagon.
  - Each one has: `name`, `type`, `L`, `W`, `H`, `wb`, `fo`, `track`, `wheelR`, `tireW`, `cgH`, `mass`, `drive` (F/R/4), `torque`, `peak`, `redline`, `gears`, `final`, `CdA`, `rest`, `eye`, `trans` (manual/auto), and optional flags `sporty`, `spoiler`, `chromeGrille`, `noRear`.
  - The body is lofted from profile `keys`.
- Add several more, each with a different silhouette:
  - supercar with a mid-mounted engine
  - rally hatch with 4x4
  - limousine or luxury sedan
  - box truck or tow truck
  - classic 70s car
  - compact city car
  - police interceptor
  - taxi
  - dune buggy
- The menu card shows MANUAL/AUTOMÁTICO, the type, traction, Nm and kg.

## 3. Race mode (main request)
### Requirements from the user
- **Tracks.** 5 tracks with different themes, each lap about 2 minutes. Races are 2 to 3 laps depending on the map.
- **Variants.** Two modes: CON PODERES (kart-racing style items, realistic) and SIN PODERES.
- **Online.** P2P multiplayer through the web with room codes, the same way the user's earlier games did it (see "Red P2P" below).
- **Cars and players.**
  - Each player picks a car.
  - Destruction physics stays on.
  - Name selector: other players see the name above your car.
- **Disabled car.** If the engine is destroyed, the player respawns in an identical car in perfect condition at the previous checkpoint.
  - There is a checkpoint every 20 m along the track. Checkpoints are secret; the player does not see them.
- **Minimap** bottom-right, with the track shape and the player icons.
- **Weapon damage.**
  - Missiles destroy cars almost completely, so the engine is destroyed and the car respawns.
  - With the Blindaje pesado item the car takes almost no damage.
- **Item odds.** The "puesto probable" column (1.º–12.º) is scaled to the number of racers:
  - `escalado = N<=1 ? aleatorio 1..12 : round(1 + (puesto-1)*11/(N-1))`.

### Items
| Ítem | Puestos | Efecto |
|---|---|---|
| Mancha de aceite | 1–4 | Dropped behind the car. Whoever drives over it slides and loses traction. |
| Bidón de aceite múltiple | 1–5 | 3 oil slicks, dropped one by one. While held it trails behind as a defence (blocks one hit per charge). |
| Sistema de defensa antiaérea | 1–6 | Short-range burst that destroys nearby missiles, including the cruise missile, and pushes away cars that are too close. |
| Misil no guiado | 1–7 | Fires straight and fast. Bounces off walls until it hits a rival or detonates. |
| Batería de 3 misiles no guiados | 2–8 | Orbits the car protecting the sides. Fires up to 3, one after another. |
| Suspensión hidráulica de salto | 2–8 | Vertical jump: avoids ground attacks and clears low walls. |
| Inyección de Nitro (NOS) | 2–9 | Short boost. No speed loss on rough ground while it lasts. |
| Misil guiado | 2–9 | Locks on the car right ahead in the standings and steers itself (follows the track centerline, then homes in). |
| Granada de proximidad / Mina | 3–9 | Thrown forward, or backward when holding ↓. Detonates after a fuse or when something comes near. Blast radius damages everyone. |
| Camuflaje óptico + Dron ladrón | 3–9 | Invisible and intangible to attacks for a few seconds. Steals the item of another racer. |
| Lanzador de 3 misiles guiados | 4–10 | Orbiting shield. Fires 3 guided missiles. |
| Misil crucero (al líder) | 4–10 | Ignores everyone else, flies the whole track high and fast, and explodes on whoever is 1st. The antiaérea can shoot it down. |
| Tanque triple de Nitro | 5–11 | 3 separate nitro charges. |
| Blindaje pesado + Sobrecarga de motor | 7–12 | Immune to damage (crush ×0.04), higher top speed, and knocks any car it touches off the track. |
| Nitro de flujo continuo | 8–12 | Unlimited boosts for a few seconds. |
| Propulsor a reacción con piloto automático | 9–12 | A rocket on autopilot follows the track at extreme speed and runs over everything. |
| Pulso electromagnético (EMP) | 9–12 | Hits all rivals: limits engine power and makes them lose their item. Duration is longer the higher they are placed. |

### Design worked out (not implemented yet)
- **Tracks.**
  - A closed star-shaped polar curve `r(θ)=1+Σ a_k sin(kθ+φ_k)` with eccentricity, so it never crosses itself.
  - Resample every 2 m and scale to the target length, about 3.8–4.3 km. Use bots to measure lap time and tune it to about 120 s.
  - Check that the minimum curve radius is ≥22 m and that non-adjacent parts of the track are ≥36 m apart. If not, reduce the amplitudes and retry.
  - Elevation: sum of sines, maximum grade 12%.
  - Jumps: a kicker bump baked into the road height.
  - Road half-width about 7.5 m, a 1.2 m red/white curb, run-off area, then the walls at about 12 m from the centre.
- **Themes.**
  - Cañón del Desierto: dunes, mesas, cacti, jumps.
  - Puerto Industrial: containers, cranes, sea.
  - Paso Alpino: snow, pines, mountains, big elevation changes.
  - Costa Tropical: beach, palms, sea, sunset.
  - Neón Nocturno: night city, emissive neon, wet road.
  - Each theme sets the sun, sky, fog, exposure and environment intensity. The night theme turns the headlights on.
- **Heightmap.**
  - A 2 m grid over the track bounding box plus 300 m.
  - Rasterize the samples within about 57 m to get, per cell: height (flat road across its width, blending into the theme's terrain over 40 m), distance to the centreline, the nearest sample index (for O(1) progress lookup), and the surface type.
  - In race mode `groundHeight` uses bilinear sampling of this grid.
  - Grip and drag by surface: road 1, curb 0.95, run-off 0.72 with drag ×5. Nitro and the armour ignore the off-road penalty.
- **Walls.**
  - Oriented segments in a separate grid (`cell.segs`), using the same `GRID`/`gkey` as the city.
  - In `collideWorld`, a hull point behind a segment's normal (within 2.5 m, below `y0+3.2`) creates a contact of kind 1, so the crush model works against barriers.
  - `gridAt`, the poles loop in `collideWorld` (it reads the city `grid` directly) and `inBuilding` (camera) must switch to the race grid when a race is active.
  - Visuals: a concrete barrier plus a catch fence.
  - Hide the city: list the scene objects added by `buildWorld()` and toggle their visibility. Dispose the city cars during the race and run `populate()` again on exit.
- **Race logic.**
  - Laps and checkpoints: `cp=floor(s/20)`, advance only 1 to 6 checkpoints forward. A wrap increments the lap, and lap 0 is on the starting grid.
  - Ranking: finished racers by time, the rest by progress.
  - Respawn when the engine is destroyed or the car can't start, after 2.5 s on its roof, after 6 s stuck, or when off the track.
  - The R key also respawns at the checkpoint. 2 s of ghost mode (no collisions) after spawning.
  - Countdown with start lights on the gantry, "SENTIDO CONTRARIO" warning, finish line, then autopilot after finishing, and a results table.
- **Bots** (practice and to fill online rooms):
  - Follow a point ahead on the centreline with a lane offset.
  - Advisory speed per sample from curvature and braking distance (μg≈8.5, braking 7 m/s²).
  - Reverse to get unstuck. Use items with simple rules.
  - Automatic gearbox.
  - Set them as `car.ai` so the existing loop updates them and they don't fall asleep.
- **Car class changes.**
  - Options `remote` and effect timers: `boostT`, `starT`, `rocketT`, `cloakT`, `empT`, `slickT`, `ghostT`, `goldT`.
  - In `step()`: torque multiplier, nitro force, μ×0.28 on oil, lower drag with nitro or armour.
  - In `crush()`: ×0.04 with the armour or the rocket, and an `onCrush` hook for the network.
  - Remote cars skip all random logic (fire, blowouts, mechanical damage, part detaching). Their owner sends a `dm` damage message.
  - `explode()` and `collidePair()` only change cars that are not remote.

### P2P network (same pattern as the user's earlier game)
- PeerJS 1.5.4: `<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>`.
- **Room code.** 6 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`. The host opens `new Peer('wcars-'+code,{debug:1})`. A guest opens `new Peer({debug:1})`, then `peer.connect('wcars-'+code,{reliable:true})`, with a 12 s timeout.
- **Errors.** `unavailable-id` = "Ese código ya está en uso". `peer-unavailable` = "No existe una sala con ese código". If `Peer` is undefined (no network), only offline practice is available.
- **Topology.** Star: the host relays to everyone.
- **Messages.**
  - Lobby: `join{name,model,color}`, `welcome{id}`, `lobby{players,settings}`, `upd`, `start{track,powers,laps,grid}`.
  - State: `s` from each guest to the host, and a bundled `S` from the host to all at 20 Hz. Each car sends: position, quaternion, velocity, angular velocity, steering, progress, lap, effect flags, item.
  - Events: `e` with kinds:
    - projectiles: `pj` (spawn), `hit`, `pd` (destroyed);
    - hazards: `hz+`/`hz-` (oil and mines), `boom`;
    - effects on other cars: `ram`, `emp`, `steal`/`give`;
    - other: `box`, `rsp` (respawn), `cr` (crush event).
  - Also `fin`, `end`.
- **Remote cars.** Dead reckoning: `target = p + v*age`, lerped with a factor of about 12/s, and snapped beyond 6 m. Collisions against a remote car only affect the local car.
- **Authority.** Each victim decides whether it was hit and broadcasts it. Blasts are applied by each client to its own cars.
- For local testing without internet, add an optional `?peer=host:port` parameter that points to a local PeerServer (`npx peer --port 9000`).

### Race HUD
- Item slot top-left, with a roulette of about 1.4 s. The E key uses the item; holding ↓ throws it backward.
- Lap, time and position top-right.
- Standings list on the left.
- Minimap bottom-right; the speedometer moves above it.
- Name tags as sprites above the cars.
- Messages: VUELTA FINAL, INHABILITADO, SENTIDO CONTRARIO.
- Esc opens a race menu: continuar / reaparecer / abandonar.
- Pause and slow motion only in offline practice.
