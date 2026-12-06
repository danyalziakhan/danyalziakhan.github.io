---
title: ACV DLSS
summary: A ReShade add-on that gives Assassin's Creed Valhalla a real NVIDIA DLSS integration by taking over the game's own anti-aliasing pass, with NVIDIA Reflex and support for frame generation.
tools: [C++, HLSL, Direct3D 12, NVIDIA DLSS SDK, NVIDIA Reflex]
nexus: https://www.nexusmods.com/assassinscreedvalhalla/mods/428
repo: https://github.com/danyalziakhan/acvdlss
---

## The problem

Valhalla ships with its own TAA and AMD's FSR 1, and nothing newer. The two earlier games in the series have community DLSS mods, which is where the idea came from, but Valhalla had none. DLSS cannot simply run on the finished frame either. It needs the scene before anti-aliasing, the motion vectors, the depth and the exact sub-pixel jitter the camera used, all in the formats NVIDIA expects. None of that is exposed by the game.

## What I built

I captured frames and disassembled the game's shaders to find the TAA pass. It reads seven textures from one descriptor table, and the first three are what DLSS needs: the frame, its packed motion vectors and linear depth. The add-on recognizes that table when the game binds it, and on the next draw it:

1. unpacks the motion vectors and converts depth into what DLSS expects,
2. runs DLSS with the jitter and camera data read from the game's own constant buffers,
3. optionally sharpens the result with AMD's RCAS,
4. writes the result into the TAA pass's own output texture.

The game's TAA is skipped, and everything drawn after that point, including the HUD, works on the DLSS image without knowing anything changed.

A few problems only showed up in play.

- **Screen effects smeared.** The game draws its vignette, the raven view's radial blur and some underwater effects before TAA. They are fixed to the screen, so DLSS treated them as part of the scene and smeared them through its history whenever the camera turned. The add-on takes them out of the image DLSS reads and draws them again on the output, using the game's own values.
- **Jitter.** The game cycles its camera through 8 sub-pixel positions, which is fine for its TAA but too few for DLSS when upscaling. The add-on makes it use 16 or 32, as NVIDIA recommends.
- **Texture detail.** With FSR active the game renders below the size it loads texture detail for, so the add-on applies a negative mip bias to make up for it, only on tiling material textures and never on screen effects. NVIDIA's guidelines ask for a further -1 on top, but in this game that requests detail it never loads and the ground turns black under leaves and debris, so I left it out.

## Reflex and frame generation

The add-on also implements NVIDIA Reflex. The wait is placed at the game's own frame start, right before it reads input, which is where a game with built in Reflex puts it. In testing at about 35 fps, GPU bound, it cut input latency by about a third with no loss in frame rate.

Because the add-on gives the game a genuine DLSS integration, OptiScaler can run DLSS, FSR or XeSS frame generation on top of it. It hands OptiScaler the frame before the HUD is drawn, so the HUD stays sharp in generated frames without any HUD workaround. The game's motion vectors and depth are also published as textures, so ReShade effects such as motion blur can use real motion data instead of estimating it.

## The result

DLAA at native resolution, DLSS upscaling below it, and any of NVIDIA's current models selectable from an in game panel, with a toggle key to compare against the game's TAA. The work the add-on adds after DLSS costs 0.045 ms a frame with the game's own vignette, measured at 1920x1200.

It is open source under the MIT license and works alongside [ACV Fidelity]({{ "/mods/acv-fidelity/" | relative_url }}).
