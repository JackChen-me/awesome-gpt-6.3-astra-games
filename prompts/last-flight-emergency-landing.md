# The Last Flight, Landing an Airliner After Its Engine Explodes

By [Diego \| AI 🚀 - e/acc](https://x.com/diegocabezas01) · [View on X](https://x.com/diegocabezas01/status/2134635931940401166) · [Play](https://gptaiacademy.com/experiments/the-last-flight/) · posted Dec 20, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-games/gpt-6-3-astra/last-flight-emergency-landing/?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6.3-astra-games)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/diegocabezas01/status/2134635935568429338). It belongs to Diego \| AI 🚀 - e/acc.

```text
Build THE LAST FLIGHT, the most photorealistic, cinematic, interactive 3D flight experience you can get running in a browser.

I want to see how far GPT-6.3 Astra can push real-time graphics, physics, environmental simulation, sound design and interactive storytelling.

You have complete creative and technical freedom over the implementation. Make ambitious engineering decisions, experiment with different approaches and solve difficult rendering problems from first principles when necessary.

THE EXPERIENCE

Imagine you're sitting in a window seat on a commercial airliner approaching San Francisco International Airport during golden hour.

You're looking out over the wing. The sun is low on the horizon. Light scatters through layers of clouds. The aluminum surface of the wing catches the sunlight. You can see individual rivets, maintenance markings, subtle scratches and imperfections in the window.

Far below, sunlight reflects off San Francisco Bay. Boats leave wakes behind them. Cars move along highways. Clouds cast enormous soft shadows over the landscape.

The engine hums. The wing flexes gently with turbulence. You hear a passenger turn the page of a book behind you.

Everything feels peaceful.

The user thinks they're exploring an extraordinarily realistic airplane simulation.

Then, exactly 18 seconds later...

BOOM.

The engine outside the window suffers a catastrophic mechanical failure.

And suddenly, you're responsible for landing the airplane.

That contrast between extraordinary tranquility and absolute chaos is the creative foundation of this entire experience. Protect it throughout development.

ART DIRECTION AND VISUAL REFERENCES

Before implementing the detailed environments, research real photographic and video references.

Study commercial aircraft interiors, passenger window views, aircraft engines, cockpit instruments, emergency landings, atmospheric scattering, clouds, aerial photography and the geography surrounding SFO.

Use Google Maps, satellite imagery and real airport layouts to understand the approach.

Use image generation to establish ambitious cinematic visual targets for these five moments:

1. The peaceful passenger window view.
2. Looking back into the occupied passenger cabin.
3. The moment of engine failure.
4. The cockpit overlooking the approach.
5. The exterior touchdown at sunset.

Save these references and use them throughout development to evaluate the actual rendered game. Begin implementation without waiting for my approval.

The final experience must consist of genuine, interactive 3D environments and simulations.

Study the references for composition, scale, lighting, materials and believable physical detail. Avoid using flat generated images as substitutes for explorable geometry or physically animated objects.

THE FIRST 18 SECONDS

This is the most important visual part of the entire experience. Make it spectacular enough to go viral independently of the game.

Let me drag the mouse to look around freely in 360 degrees and scroll to zoom.

I want to be able to inspect the engine, look down through the window, turn toward the aisle, examine neighboring passengers and look behind me.

Every direction should be as convincing as the opening composition.

Build a detailed, occupied airplane cabin. Passengers should breathe, blink, move naturally, adjust their posture, use their phones and interact with their surroundings.

Think about the small imperfections that communicate reality.

The fabric weave of the seats. Scratches on plastic surfaces. Fingerprints catching sunlight on the window. Reflections of the cabin on the glass. A drink responding to turbulence. The changing shadow of a passenger's head.

The aircraft must genuinely be traveling through a three-dimensional world.

Make the experience feel like footage recorded from a real passenger's perspective, with subtle natural head movement and believable camera exposure.

No menus, start screens, instructions, background music or gameplay indicators.

Only a small, understated 18-second countdown in the top-right corner.

The countdown begins once the scene is fully loaded and visible. Disable flight controls during this period.

THE INCIDENT

At exactly 18 seconds, trigger a sudden, convincing engine failure.

Research the physical behavior of a commercial turbofan failure and use that understanding to design the sequence.

I want to experience the initial mechanical impact, a violent compressor surge, a brief burst of flame, fragments separating from the engine housing, smoke being carried backward by the airflow and the aircraft reacting to asymmetric thrust.

The illumination from the fire should affect the wing, window and surrounding cabin.

Debris should have mass, momentum, angular velocity and aerodynamic drag.

Passengers should react individually, with different reaction times. Some freeze, others scream, others grab their seats or turn toward the window. Loose objects respond to the aircraft's acceleration.

Make the event understandable even if the user happens to be looking away from the engine when it occurs.

Design the sound and camera movement carefully. I want the user to feel the sudden change in the aircraft's physical state.

Avoid exaggerated Hollywood behavior that would make the aircraft impossible to land.

THE REVEAL

Create a seamless cinematic transition from the passenger's perspective into the cockpit.

Maintain the aircraft's position, orientation, velocity, damage, weather and lighting throughout the transition.

The cockpit comes alive with warning sounds, functioning instruments and the runway somewhere in the distance.

A minimal message appears:

YOU HAVE CONTROL.

The user realizes this is a game.

THE GAME

The objective is to perform an emergency landing at San Francisco International Airport with one engine disabled.

Design a challenging but accessible 90–150 second emergency approach.

Build a believable flight simulation accounting for lift, drag, gravity, momentum, engine thrust, asymmetric forces, atmospheric conditions, turbulence, stall behavior, control surfaces, ground effect, landing gear suspension, braking and runway friction.

The aircraft should feel enormous, heavy and responsive according to its physical characteristics.

Use flight assistance and forgiving controls so someone who has never played a flight simulator can succeed after a few attempts.

The player must still genuinely control the aircraft and determine the outcome.

Controls:

- Up and Down — Pitch
- Left and Right — Bank
- W and S — Thrust
- G — Landing gear
- F — Flaps
- Space — Brakes
- C — Cockpit and exterior chase camera
- Mouse drag — Look around
- Scroll — Zoom
- R — Retry the landing
- P — Pause
- H — Hide interface
- M — Mute

Include intuitive touch controls.

Introduce the controls naturally after the emergency begins. Keep the interface elegant, restrained and easy to understand.

THE COCKPIT

Create an exceptionally detailed modern commercial airliner cockpit.

The instruments, warning indicators, control columns, throttle levers and flight displays should be connected to the actual simulation.

I want to see the artificial horizon respond to banking, the altimeter respond to descent and the engine instruments reflect the damaged engine.

Every important visual system should agree with the underlying physics.

THE WORLD

Recreate the San Francisco Bay approach as accurately as practical.

Study real terrain elevations, shorelines, runway orientation, airport buildings and surrounding infrastructure.

Build a world that remains convincing from thousands of feet above the ground all the way down to individual runway markings.

Include moving highway traffic, ships, realistic water, airport terminals, parked aircraft, ground crews, service vehicles, runway lighting, taxiways and detailed surrounding terrain.

Use recognizable landmarks only where geographically appropriate.

Make the descent continuous, with no obvious geometry transitions, disappearing terrain, repetitive textures or abrupt changes in detail.

THE LANDING

This should be the most physically satisfying moment in the game.

Model individual landing gear contact with the actual runway surface.

The tires spin up on contact. Suspension compresses under the weight of the airplane. Tire smoke briefly appears. The aircraft responds to uneven touchdown. Spoilers deploy. Braking transfers weight forward.

A successful landing should depend on genuine physical conditions including descent rate, speed, alignment, bank angle, landing gear state and remaining runway.

Make sure the visible geometry and collision geometry agree.

Test one-wheel touchdowns, slightly off-center landings, bounced landings, hard landings and runway overruns.

Never declare a crash when the aircraft has visibly landed safely.

Upon success, transition into a beautiful cinematic exterior shot of the damaged aircraft stopped on the runway, emergency vehicles approaching and passengers applauding.

Display:

EVERYONE MADE IT.

Show the landing statistics and final score.

For failures, create believable, non-graphic crash sequences and allow immediate retries without repeating the introduction.

RENDERING AND SOUND

Choose the architecture and technologies that best achieve this vision.

Explore advanced real-time rendering, physically based materials, global illumination, HDR, atmospheric scattering, volumetric clouds, realistic reflections, dynamic shadows and cinematic exposure.

Determine which lighting can be calculated ahead of time and which effects must respond dynamically to the aircraft, camera and environment.

I particularly care about how materials respond differently to light.

Sunlight bouncing off the wing should illuminate nearby surfaces. Window reflections should respond to viewing angle. Clouds should have physical depth. Fire should illuminate moving objects. The cockpit should respond naturally to changing exterior brightness.

Use high-quality, appropriately licensed 3D models, textures and sound assets where they improve the result.

Use Blender, image generation, procedural modeling, custom shaders and other available tools as appropriate.

Use ElevenLabs SFX V3 when available for high-quality environmental and emergency sounds.

Design spatial audio that changes with the listener's position, aircraft state, engine condition and camera perspective.

Listen to the resulting audio and refine the mix.

HOW I WANT YOU TO WORK

Use Persistent mode to pursue the complete result.

You are authorized to use subagents. Delegate independent areas of work where doing so improves quality, including aircraft modeling, cabin interiors, terrain, rendering, physics, sound and testing.

Start by getting a playable version running locally and give me the localhost link as early as possible. Continue developing and improving it while I explore.

Build developer tools early that allow you to inspect the simulation and reproduce specific situations.

Create repeatable test scenes for:

- Passenger window view.
- Cabin interior.
- Engine failure.
- Cockpit transition.
- Final approach.
- Touchdown.
- Emergency stop.
- Crash and retry.

Expose useful simulation state, aircraft position, velocities, forces, collision contacts and rendering performance to automated tests.

Use Playwright to inspect the running game in Chrome.

Capture screenshots and video sequences. Examine the actual rendered results from multiple angles, including extreme zoom levels and views behind the camera.

Compare the results against the photographic and generated references.

Inspect motion between frames. Check for sliding objects, unnatural passenger movements, clipping, floating geometry, incorrect shadows, disconnected animations and physically inconsistent interactions.

When something looks wrong, identify its underlying cause, fix it and repeat the same test.

Play complete journeys using actual player controls. Demonstrate that the emergency landing is achievable.

Measure real performance, frame times, loading times and rendering costs. Target smooth 60 FPS on my Apple Silicon Mac while preserving visual quality.

DELIVERABLES

- A complete, fully playable browser game.
- A running local server with a clickable link.
- Organized source code and local assets.
- An offline build if technically practical.
- No ZIP files.
- A cinematic 16:9 thumbnail.
- A gameplay walkthrough under three minutes with synchronized sound.
- A concise summary of verified results and remaining limitations.

Do not stop at a prototype or the first functional implementation.

Use the time available to continue improving the weakest parts of the experience. Make independent creative and engineering decisions. Challenge your own assumptions and change your approach when the results demand it.

The standard is simple.

I want someone watching the first 18 seconds to wonder whether they're looking at real footage from an airplane window.

Then I want them to experience the sudden realization that the fate of everyone on board is in their hands.

Make every decision serve that moment.
```

[All games in this collection](../README.md)
