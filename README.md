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
- Q / E: yaw
- Left Shift / Right Shift: increase throttle
- Left Ctrl / Right Ctrl: decrease throttle
- C: switch cockpit / chase camera
- G: landing gear toggle
- P or Escape: pause

## Current prototype
- Procedural F-16-inspired aircraft model
- Chase and cockpit camera modes
- Assisted flight dynamics, throttle, pitch, roll, yaw and altitude
- Runway, ocean, islands, clouds and distant AI aircraft
- Takeoff and climb objectives
- HUD and pause/restart flow

This is an early playable prototype, not a finished realistic flight simulator. Flight characteristics are intentionally assisted and arcade-accessible.
