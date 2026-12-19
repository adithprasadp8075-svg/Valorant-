# NEON DISTRICT — Phase 1

An original browser-based 3D tactical-FPS training prototype. It uses a stylized sci-fi training arena and abstract target drones; it does not use assets, names, maps, characters, or artwork from existing games.

## Run locally

1. Install Node.js 20 or newer.
2. Open this folder in a terminal.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL printed by Vite.

## Controls

- **W A S D** — move
- **Mouse** — look
- **Left click** — fire
- **Space** — jump
- **Left Ctrl** — crouch
- **Left Shift** — sprint
- **R** — reload
- **Esc** — release mouse cursor

## Phase 1 scope

- Three.js 3D scene and first-person camera
- Basic movement, jump and crouch
- Arena boundaries and cover collision
- Raycast target practice with hit feedback
- HUD for health, ammo and targets hit

## Current limitations

This is Phase 1 only. It does not yet include weapon selection, bots, round economy, operator abilities, plant/defuse objectives, authoritative multiplayer, accounts, or matchmaking. The HUD values are prototype values, not a completed match system.

## Next phase

Add six distinct fictional game weapons with configurable game-only stats, recoil feel, reload behavior and ammo handling.


## Mobile controls

Open the Vite URL in a mobile browser (Chrome recommended):
- Left virtual joystick — move
- Drag on the right side — look/aim
- FIRE — shoot
- JUMP — jump
- CROUCH — toggle crouch
- RUN — hold to sprint
- RELOAD — refill prototype magazine

For a phone on the same Wi-Fi as the development PC, start Vite with `npm run dev -- --host 0.0.0.0` and open the Network URL shown in the terminal. Mobile play requires the development PC and server to stay on.
