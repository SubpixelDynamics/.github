<p align="center">
  <img src="./subpixel-dynamics.png" width="540" alt="Subpixel Dynamics">
</p>

# Subpixel Dynamics

How much of *Unreal* can you fit into 4 MB of video memory?

We build renderers and tools for 1990s graphics hardware. Our first target is the **ATI 3D Rage Pro** running Windows 98. At 640 × 480 in 16-bit colour, two frame buffers and a depth buffer alone take up about 1.76 MiB. That leaves a little over 2 MiB for textures and everything else the driver needs.

That tight squeeze is where our first two projects meet.

## Current projects

**CIFDrv** brings *Unreal Gold* and *Unreal Tournament* to ATI’s native 3D C Interface (CIF). The renderer manages which textures stay in video memory, draws the scene and falls back to the game's original textures when compressed versions are unavailable.

**UVQConv** does the expensive part ahead of time. It runs on a modern Windows PC and converts Unreal textures into the Rage Pro’s vector quantization (VQ) format. Copy the resulting `.VQT` files to the game’s `System` directory and CIFDrv can use them without modifying the original game packages.

## On the test bench

*Unreal Gold* 226 is our reference build. On a physical 4 MB Rage Pro, a tester reported **19 fps at 640 × 480** and **25 fps at 400 × 300** during the opening flyby with fog enabled. Our longer-term target is a steady 30 fps at 640 × 480.

*Unreal Tournament* is still experimental. One particularly useful test is starting a practice match on CTF-Coret. Loading the map directly worked, but starting through the menus crashed the original renderer in two consecutive 86Box runs. With the new texture precaching code, both repeat runs reached the pre-match screen. Sustained play on a real card is the next test.

We use 86Box to reproduce bugs and compare builds. We report emulator results separately from performance on original hardware.

## Roadmap

Our next priority is *Unreal Tournament* stability. After that, we want to find out how much of the renderer we can reuse across engines.

| Project | What we want to try |
| --- | --- |
| Quake II | Build a native `ref_cif.dll` renderer that works with the original executable. |
| GLQuake | Test a shared CIF library in a second engine, starting with texture caching, clipping and draw calls. |
| MiniGL | Translate the OpenGL calls used by selected games into CIF. |
| Glide to CIF | Get one Glide game running on the Rage Pro, then expand compatibility game by game. |
| S3 ViRGE | Explore native S3D rendering and measure how much performance depends on the renderer. |

Along the way, we’d like to build a Windows 98 benchmark suite that draws the same scenes through different graphics APIs. We want to compare image quality, frame pacing and what happens when the textures stop fitting in memory.

## Have a Rage Pro?

We’d love to hear how it runs. Especially useful tests include switching resolutions in-game, checking the glass in Vortex2 and playing a full practice match on CTF-Coret.

When reporting a result, include your card and memory size, CPU, driver version, game and renderer builds, resolution, and whether you used VQ textures. A screenshot and a short set of steps to reproduce a glitch go a long way.
