# Hush Tag

**Asymmetric VR hide-and-seek where the seeker plays blind.**

One seeker cannot see — they hear. Every footstep, hand swing, and scraped wall is a signal. Hiders use sight and Gorilla-style arm locomotion to hide, climb, and stay quiet. The seeker stops moving to listen harder.

Built with Godot 4 + OpenXR for standalone Meta Quest.

## Status

Early prototype. The **sound-perception core** is being built first — before avatars, before art, before full netcode — because that's the part that decides whether the game is fun.

## Design pillars

1. **Movement is loud.** Gorilla-style arm locomotion makes noise proportional to speed. Moving fast = moving loud. A good hider moves like they're holding their breath.
2. **Stopping to listen is the core tension.** The seeker hears further and clearer when still — but a still seeker is a stationary target and a slow one.
3. **Sound is the renderer.** The seeker's world is built from spatial audio: direction, distance, occlusion, room reverb. No visual crutches, no bat-sense UI.
4. **Everyone is audible to everyone.** No asymmetric sneaking. If you can hear it, they can hear it.

## Tech stack

- **Engine:** Godot 4.x
- **XR:** OpenXR, standalone Meta Quest
- **Networking:** ENet, host-authoritative (dedicated server later)
- **Audio:** Godot 3D spatial audio + custom perception layer

## Getting started

_Prerequisites: Godot 4.x, an OpenXR-capable device (or desktop for non-VR testing)._

```bash
git clone https://github.com/vanmassey/hush-tag.git
cd hush-tag
godot --headless --import   # first-time import
