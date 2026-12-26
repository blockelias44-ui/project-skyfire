# PROJECT SKYFIRE

A browser-based 3D fighter flight combat prototype built with Three.js 0.188.0.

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
- B: apply wheel brakes after touchdown
- C: switch cockpit / chase camera
- G: landing gear toggle
- Space or left mouse button: fire cannon
- P or Escape: pause

## Current prototype
- Procedural F-16-inspired aircraft model
- Chase and cockpit camera modes with a live cockpit instrument panel (airspeed, altitude, heading, vertical speed, throttle and landing gear)
- Chase and cockpit camera modes
- Throttle-driven acceleration, speed-dependent pitch/roll authority, coordinated banking turns and visible animated aileron/elevator/rudder surfaces
- Ground takeoff conditions, banking turns and low-speed stall warning
- Runway and ocean training range with procedural mountainous islands, marked runway edges and thresholds, approach lights, hangars and an air traffic control tower
- Layered multi-puff cloud formations at varied heights, plus distant AI aircraft
- Guided training sortie: take off, climb above 2,500 feet, reach the navigation beacon, then return and land on the runway
- Landing assist reports runway alignment and gear state; touchdown checks runway bounds, landing gear, speed and descent rate, with wheel braking for rollout
- Pre-flight sortie selection: guided landing training, unrestricted free flight or an airborne combat sortie
- Hostile aircraft patrol the range and manoeuvre to pursue the player during combat; destroy all three to complete the intercept objective
- HUD, navigation distance, heading, and pause/restart flow
- Tactical radar showing the navigation beacon and nearby aircraft relative to the player's heading
- Playable cannon prototype with 240 rounds, hit detection, target health, destruction effects and kill counter

This is an early single-player prototype, not a finished realistic flight simulator or multiplayer game. Flight characteristics are simplified and assisted. Combat currently uses a basic forward-firing cannon against three target aircraft; missiles, countermeasures, damage to the player's aircraft, multiplayer networking and the four selectable jet classes are future milestones.
