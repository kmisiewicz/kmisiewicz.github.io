---
title: Ragdoll Party
description: An online party brawler where every player is a fully physical robot.
tags: [Unity, C#, Multiplayer, Physics, AI, Claude]
image: /images/covers/ragdoll-party.jpg
wip: false
---

{% include video.html vimeo="1257452510" %}

Ragdoll Party is an online party brawler made in Unity 6.7 inspired by games like Party Animals or Gang Beasts. You play a test robot with a fully physical body. The last one standing wins the round. I made it with help of Claude Code (Opus 5.5 and 5.6) to test current LLMs capabilities.

### Active ragdoll
Robots are physical rigs built of bones connected with joints. Joints chase an animated pose, and a gait planner decides where each foot goes, so the body sways, braces and stumbles when something hits it. Grabbing uses real joints between the hands and what they hold. That is why a tug-of-war, a carried crate and a robot hanging from a ledge all come from the same system.

{% include gallery.html images="ragdoll-party-grab.jpg, ragdoll-party-knocked-off.jpg" alt="Robots grabbing each other and falling off the edge" %}

### Host simulates everything
The host simulates every body and prop and sends their poses in compact messages every physics step. The other players send only their input and show the host's poses, with sounds played at the moment they are seen. It runs on Netcode for GameObjects over Unity Relay. I tried distributed authority and client-side prediction to eliminate the delay, but the simulation kept breaking when two players interacted with each other or with the same object.

### Maps
**Chamber 13** is a lab whose floor sinks tile by tile into toxic coolant, with a tesla coil, a steam geyser, conveyor belts and a console that sends waves through the floor.

{% include gallery.html images="ragdoll-party-coil.jpg, ragdoll-party-console.jpg" alt="Chamber 13: the tesla coil, sunken tiles and the console" %}

**Vaporwave** is a ruined resort over a digital void. Its sections glitch away one by one, lasers sweep the temple and marble busts drop from the sky. Falling into the water isn't the end: you can swim back while your stamina lasts.

{% include gallery.html images="ragdoll-party-vaporwave.jpg, ragdoll-party-bust.jpg" alt="Vaporwave: the whole map and a falling bust" %}

Knocked-out players lob explosive barrels, goo balloons and runaway extinguishers back into the fight.

{% include gallery.html images="ragdoll-party-aim.jpg, ragdoll-party-blast.jpg" alt="A knocked-out player aiming from above and the barrel exploding" %}

### AI usage
Using an LLM put me in the role of a game designer and tester. It helped me create textures, models, shaders and 2 animations I didn't have in my assets. It struggled with 3D and often tried to create everything using primitives (spheres, cubes and capsules). It generally sped up the work, the testing of ideas and my learning. It still needed a lot of corrections, but a year ago it wasn't this capable.
