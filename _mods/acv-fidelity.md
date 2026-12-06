---
title: ACV Fidelity
summary: A ReShade add-on that takes Assassin's Creed Valhalla's graphics past its highest settings by changing the game's own shaders, with every setting measured for its GPU cost.
tools: [C++, HLSL, Direct3D 12, ReShade add-on API, Dear ImGui]
nexus: https://www.nexusmods.com/assassinscreedvalhalla/mods/434
repo: https://github.com/danyalziakhan/acvfidelity
---

## The problem

Valhalla at its highest settings still cuts corners that are easy to spot once you have seen them. Rocks and buildings swap to low detail models a short distance away, and grass ends in bare terrain. Ambient occlusion takes two directions with five steps each, so contact shade is thin and grass leaves dark halos on the ground. Water reflections are traced at half resolution, show stair steps along reflected edges and trail behind while the camera moves.

The usual fix is a ReShade preset, and a preset cannot fix any of this. It works on the finished frame, after the game has already decided what to draw and how to light it. A post process can make shade darker, but it cannot give the game's ambient occlusion more samples or make a tree keep its detailed model farther out.

## What I built

An add-on that works inside the game's renderer. I captured frames and disassembled the game's shaders to find its ambient occlusion, reflection and lighting passes and the constants that drive them, and traced where it splits level of detail into categories. The add-on recognizes those passes as the game runs and either changes their values or replaces them with my own HLSL. The game's art direction is kept, since everything still goes through its own lighting and color grading.

It covers six areas:

- **Level of detail.** Separate distances for objects, foliage and ground clutter, up to 2.5x for detail and 4x for grass and small plants, with a shorter fade between levels so the switch is harder to see.
- **Ambient occlusion.** A visibility bitmask method, following the paper *Screen Space Indirect Lighting with Visibility Bitmask*, in place of the game's horizon based one. Light now passes behind thin things such as grass and poles, so they stop leaving dark halos, and shade reaches 1 km instead of 256 m.
- **Indirect lighting.** Light from nearby surfaces bounces into shade and takes on their color. It reads the same visibility data as the occlusion, so the two always agree on what blocks the light.
- **Screen space shadows.** Sharp contact shadows where things touch, such as a rope on planks, and distant shadows for trees and terrain where the game's shadow maps get too coarse. They only darken sunlight, never the shade.
- **Surface reflections.** Wet stone, metal and polished wood reflect what is around them on screen, with specular occlusion darkening the game's own reflection where nearby objects block it.
- **Water reflections.** Up to 4096 steps per ray instead of 128, traced at full resolution instead of half, with a smooth upscale for the in between settings and no trailing during camera motion.

Each area has four presets, from the game's own look to Fidelity III, and everything applies live from an in game panel. One toggle key switches between the mod and the stock renderer for direct comparison.

{% include compare.html
   before="/assets/images/mods/acv-fidelity-overview-game.jpg"
   after="/assets/images/mods/acv-fidelity-overview-mod.jpg"
   before_label="Game"
   after_label="Fidelity III"
   caption="Ambient occlusion and indirect lighting in an interior. Drag the line to compare." %}

{% include compare.html
   before="/assets/images/mods/acv-fidelity-rain-game.jpg"
   after="/assets/images/mods/acv-fidelity-rain-mod.jpg"
   before_label="Game"
   after_label="Fidelity III"
   caption="Water reflections in rain, traced at full resolution with more steps per ray." %}

{% include compare.html
   before="/assets/images/mods/acv-fidelity-hills-game.jpg"
   after="/assets/images/mods/acv-fidelity-hills-mod.jpg"
   before_label="Game"
   after_label="Fidelity III"
   caption="Level of detail and clutter distance across open hills." %}

## What testing turned up

Most of the time went into testing in game, and several limits in the shipped mod come straight from it.

- **The detail ceiling.** I set the 2.5x maximum for level of detail from stability runs at different values. Higher values broke geometry and crashed the GPU when the raven climbed fast, so during fast raven climbs the add-on now eases detail down to Fidelity I over about six seconds and raises it again after landing.
- **Loading screens.** Detail drops to the game's own values during loading, fast travel and respawns, then returns to the chosen setting about three seconds after the load ends.
- **A crash that was not mine.** ReShade's Generic Depth add-on could crash the game on fast travel. ACV Fidelity does not need it, and when it is left on, the add-on sets the ReShade option that stops the crash.
- **Wasted ray steps.** Fidelity III water reflections cost 8.2 ms in one lake view. Skipping steps that cannot hit anything cut that to 4.6 ms with an identical image.

## The result

Every feature has a measured cost at 1920x1200 on an RTX 3070 Ti, published with the mod so players can choose by numbers rather than guesswork:

| Feature | Fidelity I | Fidelity II | Fidelity III |
|---|---|---|---|
| Indirect lighting | 1.7 ms | 2.7 ms | 4.1 ms |
| Screen space shadows | 0.32 ms | 0.36 ms | 0.42 ms |
| Surface reflections | 0.49 ms | not measured | 0.94 ms |
| Water reflections | 0.80 ms | 1.4 ms | 7.7 ms |

The add-on is open source under the MIT license and works alongside [ACV DLSS]({{ "/mods/acv-dlss/" | relative_url }}).
