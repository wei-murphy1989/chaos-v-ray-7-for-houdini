<h1 align="center">Chaos V Ray 7 For Houdini - Raytraced Rendering and Volumetric Lighting on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Chaos V Ray 7 For Houdini - V-Ray renderer, Houdini plugin, volumetric lighting, raytraced frames, GPU rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chaos V Ray 7 For Houdini on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Windows Setup Button</h2>

<p align="center">
  <a href="https://wei-murphy1989.github.io/chaos-v-ray-7-for-houdini/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Volume Grid cache option in the V-Ray Render Settings so OpenVDB pyro sims reload from disk instead of re-sampling on every frame.
* Fixed a crash in the IPR viewport when a shader used a Chaos Scatter instance together with a motion-blurred deforming mesh.
* Improved light-linking evaluation for large light rigs, cutting scene translation time before the first bucket by roughly 18 percent.
* Removed the legacy V-Ray Material Builder shelf tool and replaced it with the updated V-Ray Material node preset menu.
* Updated the bundled Chaos License Server to 6.1.3 and the V-Ray core to 7.00.04 for Houdini 20.5 on Windows.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.00.04 | 2026-03-18 | Volume Grid cache, scenefile mode fixes, Scatter stability |
| 7.00.03 | 2026-02-02 | Light-linking speedup, IPR refresh fixes, License Server 6.1 |
| 7.00.02 | 2026-01-12 | Hair material updates, denoiser preset changes, USD paths |
| 7.00.01 | 2025-12-09 | Installer rollup, Houdini 20.5 support, particle fixes |
| 7.00.00 | 2025-11-20 | New V-Ray core, GPU buckets, Chaos Scatter, material presets |

## Core features

* Raytraced rendering of Houdini SOP and DOP geometry through the V-Ray render delegate for SOLARIS and the classic ROP.
* Volumetric lighting with support for heterogeneous fog, God rays, and emission-driven light volumes.
* Chaos Scatter integration for instancing millions of objects on surfaces with per-instance variation.
* V-Ray GPU rendering with CUDA and OptiX devices, including hybrid CPU plus GPU bucket rendering.
* Material library featuring V-Ray Material, V-Ray Hair, V-Ray Skin, and V-Ray Flakes with Houdini parameter presets.
* Distributed rendering across Windows render nodes via V-Ray DR port and Chaos License Server.
* Light cache and Brute Force GI combined with adaptive dome light sampling for interior scenes.
* EXR and PNG output with render elements for AOV compositing, plus denoiser support through the V-Ray Denoiser and NVIDIA OptiX.

## Migration from previous versions

V-Ray 6 scenes open in V-Ray 7 and keep their shading networks, but the V-Ray Material has a renamed Specular Glossiness parameter that now maps to Roughness on load. The old Light Select render element is replaced by the Light Path Expression element, and the V-Ray Scene export format changed to an updated V-Ray Scene version that V-Ray 6 cannot read back. Material builder shelf shortcuts were removed in favor of the node preset menu.
​
Upgrade by installing the V-Ray 7 installer over the existing V-Ray 6 installation on Windows, then open the V-Ray Toolbar and run the Import V-Ray 6 Settings utility to carry over color mapping and sampler presets. Before uninstalling, back up the folder `C:\Users\<name>\Documents\Chaos Group\V-Ray\Houdini` so environment overrides and material libraries survive the upgrade. Restart Houdini after the installer finishes and confirm the License Server service is running.

## FAQ

### Does V-Ray 7 for Houdini render through SOLARIS and the classic ROP?

Yes. Both the USD render delegate for SOLARIS and the classic V-Ray ROP are installed by the same Windows installer, and you can switch between them per scene without reinstalling.

### Can V-Ray 7 for Houdini render on GPU in a mixed CPU and GPU setup?
​
Yes. V-Ray GPU detects CUDA and OptiX devices at startup, and enabling hybrid rendering in the V-Ray Render Settings adds the CPU as a rendering device alongside the GPU.

### Where are V-Ray render settings saved inside a Houdini scene?

Settings are stored as a V-Ray Render Settings node inside the out network, so they travel with the .hiplc file. Sharing presets across scenes uses the V-Ray preset menu or the Chaos Group documents folder.

### Does V-Ray 7 for Houdini work with Houdini's Apprentice license?

V-Ray renders with any Houdini license edition, but the V-Ray plugin itself requires a Chaos license. Apprentice scenes are limited by Houdini's own frame and watermark rules.

## Notes

Chaos, V-Ray, and Chaos Scatter are trademarks of Chaos Software EOOD. Houdini is a trademark of SideFX Software. Windows is a trademark of Microsoft Corporation. This page references third-party product names for identification only.

<!-- m:f4820f1c7a -->
