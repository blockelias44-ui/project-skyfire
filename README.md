# PROJECT SKYFIRE

A browser-based 3D fighter flight simulator prototype.

## Run locally
This project uses Three.js from a CDN. Serve the folder over HTTP rather than opening `index.html` directly.

- Install Node.js.
- Run `npx vite --host 0.0.0.0` in this folder.
- Open the local URL printed by Vite.

Or deploy the folder to Netlify as a static site. The entry point is `index.html`; no build command is required.

## Controls
- W / S: pitch
- A / D: roll
- Q / E: yaw (banking also contributes to turning)
- Left Shift / Right Shift: increase throttle
- Left Ctrl / Right Ctrl: decrease throttle
- C: switch cockpit / chase camera
- G: landing gear toggle
- P or Escape: pause

## Current prototype
- Procedural F-16-inspired aircraft model
- Chase and cockpit camera modes
- Throttle-driven acceleration and assisted aerodynamic handling
- Ground takeoff conditions, banking turns and low-speed stall warning
- Runway and ocean training range with procedurally generated, color-banded mountainous islands
- Layered multi-puff cloud formations at varied heights, plus distant AI aircraft
- Three-stage sortie: take off, climb above 2,500 feet, reach the navigation beacon
- Pre-flight sortie selection: guided training with staged objectives or unrestricted free flight
- HUD, navigation distance, heading, and pause/restart flow
- Tactical radar showing the navigation beacon and nearby aircraft relative to the player's heading

This is an early playable prototype, not a finished realistic flight simulator. Flight characteristics are still simplified and assisted.
