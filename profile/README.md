<p align="center">
  <img src="https://raw.githubusercontent.com/SubpixelDynamics/.github/main/profile/subpixel-dynamics.png" width="540" alt="Subpixel Dynamics">
</p>

# Subpixel Dynamics

**What can a 4 MB graphics card from 1997 really do?**

We build native renderers, graphics API wrappers and texture compression tools for vintage 3D accelerators. Our first target is the **ATI 3D Rage Pro** running original games under Windows 98.

At 640 × 480 in 16-bit colour, two frame buffers and a depth buffer take up 1.76 MiB. That leaves just over 2 MiB for textures and everything else the driver needs. We use the card’s native 3D C Interface (CIF) and vector quantization (VQ) texture compression to see how far we can stretch that budget.

## Play on a Rage Pro

| Game | Download | What to use |
| --- | --- | --- |
| Unreal 225f, Unreal 226f and Unreal Gold 226 | [CIFDrv](https://github.com/SubpixelDynamics/CIFDrv/releases/latest) | Use the separate experimental 225f build for 225f. Both 226 editions use the Unreal226 build. |
| Unreal Tournament 432 and 436 | [CIFDrv](https://github.com/SubpixelDynamics/CIFDrv/releases/latest) | Choose the shared UT432-DeusEx build. |
| Deus Ex 1.002f | [CIFDrv](https://github.com/SubpixelDynamics/CIFDrv/releases/latest) | The same DLL runs the original retail release. Support is experimental. |
| Quake II 3.14 and 3.20 | [Quake2-CIF](https://github.com/SubpixelDynamics/Quake2-CIF/releases/latest) | Use the original Windows executable with `ref_cif.dll`. The ZIP includes `packvq.exe` for textures. |
| Need for Speed II Special Edition | [Glide2-CIF](https://github.com/SubpixelDynamics/Glide2-CIF/releases/latest) | The wrapper translates 3dfx Glide calls to CIF. Launch `NFS2SEA.EXE`. The ZIP includes the optional NFS2VQ converter. |

**Using CIFDrv on a 4 MB card?** Run [UVQConv](https://github.com/SubpixelDynamics/UVQConv/releases/latest) on a modern Windows PC first. Copy the generated `.VQT` files into the game’s `System` folder. The original packages stay intact. Follow the [per-game setup guide](https://github.com/SubpixelDynamics/CIFDrv#installation) for the renderer settings.

## On the test bench

On a **physical 4 MB Rage Pro**, a tester measured **19 fps at 640 × 480** and **25 fps at 400 × 300** during the Unreal Gold opening flyby with fog enabled. Our target is a steady 30 fps at 640 × 480.

We use our [86Box RAGE build](https://github.com/SubpixelDynamics/86Box/releases/tag/unreal-cif-build-52414745) to reproduce bugs and compare builds. Driver timings can differ sharply on a real card. In the Unreal Gold flyby, ending a render pass took 4.15 ms per frame on a Celeron 366 with a Rage Pro and just 0.036 ms in 86Box. That’s why we’re testing whether drawing the sky and world in one pass improves frame rates on hardware.

| Tested in 86Box | What we’d like to see on physical hardware |
| --- | --- |
| Unreal Gold opening flyby | [Compare three configurations](https://github.com/SubpixelDynamics/CIFDrv/releases/tag/main-8-a2c89ba4) at 640 × 480, starting with the baseline, then enabling depth ranges, then adding quad lists. |
| Unreal Tournament 436 on CTF-Coret | Start a practice match through the menus and check precaching, textures and HUD text. |
| Deus Ex Training and Liberty Island | Check transmission portraits, text, lighting and textures on the docks. |
| Quake II 3.14 and 3.20 | Confirm the renderer loads and report frame rates with and without VQ textures. |
| Need for Speed II SE on Outback and Proving Grounds | Compare blitting with page flipping and check fog, transparency and distant road markings. |

Please open an issue in the relevant project with your CPU, card, VRAM, driver version, game and renderer builds, resolution, VQ settings and average frame rate. Include the game log and a screenshot if you spot a visual glitch.

## Where next?

[**Game Catalogue**](https://github.com/SubpixelDynamics/Game-Catalogue) tracks 340 distinct game and platform combinations across our Unreal Engine 1 and Glide lists. It also compares the rendering options in 157 PC releases. We’re using it to choose candidates for investigation.

[**Hardware Catalogue**](https://github.com/SubpixelDynamics/Hardware-Catalogue) connects graphics cards to their APIs and SDK versions. Look up a card to see its development kits and 86Box coverage, or start with an SDK to find the processors it targets.

- **Unreal Engine 1** — We’ve collected 34 SDK variants. We want to check whether the renderer interfaces in Rune and Star Trek: Deep Space Nine – The Fallen match the retail games.
- **Glide** — We’ll compare the calls used by other Windows games against the ones Glide2-CIF already handles. Diablo II’s Glide 3 path would need separate work.
- **OpenGL** — [CIFCore](https://github.com/SubpixelDynamics/CIFCore) already handles display management, texture caching and rendering for Quake2-CIF and Glide2-CIF. We want to explore GLQuake and a MiniGL implementation using that shared library.
- **Other hardware** — We’d like to explore native S3D rendering on the S3 ViRGE and build a Windows 98 benchmark suite to compare image quality, frame pacing and texture memory use across graphics APIs.
