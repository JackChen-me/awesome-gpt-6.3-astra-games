# Runway 26, an F/A-18 Hornet Flight Simulator in the Browser

By [dumpling.sol](https://x.com/dumpling_sol) · [View on X](https://x.com/dumpling_sol/status/2134121909222621573) · [Play](https://runway-26-hornet.jlo357628.chatgpt.site/) · posted Dec 19, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-games/gpt-6-3-astra/runway-26-hornet-flight-sim/?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6.3-astra-games)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/dumpling_sol/status/2134121909222621573). It belongs to dumpling.sol.

```text
Build a fully playable, photorealistic 3D F/A-18 Hornet flight simulator in the browser, matching the attached reference image as closely as possible. Aim for AAA graphics, cinematic immersion and realistic but accessible flight mechanics.

WORLD
- Start behind the jet on Runway 26, heading 262°, 1,800 m long.
- Coastal desert airbase, golden-hour sunlight from the left, mountains, ocean, islands, palm trees, hangars, control tower and ground vehicles.
- Detailed terrain, runway markings, tire marks, realistic water, atmospheric haze, clouds and dynamic shadows.
- Large, freely explorable 3D environment.

AIRCRAFT
- Highly detailed F/A-18 with realistic materials, weathering, panel lines, rivets, reflective canopy and twin engines.
- Animated landing gear, wheels, flaps, rudders, elevators, airbrakes and engine nozzles.
- Glowing afterburners, exhaust distortion, wingtip vapor and Mach 1 condensation cone.

GRAPHICS
- Physically based rendering, cinematic lighting, ambient occlusion, reflections, bloom and filmic color grading.
- Dynamic depth of field keeping the aircraft sharp.
- Speed-dependent motion blur, widening FOV, subtle camera vibration, chromatic aberration and blue peripheral streaks that intensify at high speed.
- Smooth chase, wide chase and wing cameras with free orbit and zoom.
- Keep effects realistic and the HUD perfectly sharp.

PHYSICS
- Continuous 3D rotation without artificial angle limits or gimbal lock.
- Unlimited barrel rolls, axial rolls, inside/outside loops, inverted flight, steep dives and vertical climbs.
- Model thrust, gravity, lift, drag, inertia, momentum, angle of attack, G-forces, stalls and speed-dependent control authority.
- Smooth responsive controls, realistic acceleration, takeoff at approximately 145 knots, landing, braking, collisions, crashes and recovery.
- Fixed 120 Hz physics timestep.

HUD
- Match the reference with a minimal transparent white aviation HUD.
- Heading compass, airspeed, altitude, pitch ladder, artificial horizon, Mach, G-force, angle of attack, vertical speed, throttle, gear, flaps and brakes.
- Live bottom-left minimap, expandable navigation map, bottom-center keyboard shortcuts and contextual flight warnings.

CONTROLS
W/S throttle, 9/0 full power/idle, arrows pitch and roll, Q/E yaw, J afterburner, L gear, G flaps, Space brakes, X recover upright, C camera, M map, H controls, P pause, R restart, V hide HUD, B cinematic effects, U sound, F fullscreen.

Include responsive mobile controls with virtual joystick, throttle slider and touch buttons.

GAMEPLAY
- Runway start, free flight, aerobatics starting at 6,562 ft and landing practice.
- Dynamic stereo jet engines, wind, afterburners, touchdown sounds and sonic boom.
- Open directly into gameplay without a landing page.

TECH STACK
React 19, TypeScript, Vite, Three.js, React Three Fiber, WebGL2, custom GLSL shaders, Web Audio API, Canvas HUD and custom flight physics.

Optimize for smooth 60 FPS using adaptive resolution, LOD, instancing, texture optimization and a software-rendering fallback.

Build the complete working game using real 3D geometry. No static mockups, placeholders or fake functionality.

Continuously test, play, inspect screenshots, compare against the reference, fix bugs and improve graphics, physics and performance until the goal is achieved. Iterate autonomously for up to one hour, then deploy the finished playable game.
```

[All games in this collection](../README.md)
