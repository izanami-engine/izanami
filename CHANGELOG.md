# Changelog

## alpha-2

**Ray tracing**
- Hardware ray tracing on Direct3D 12 and Vulkan
- Traced shadows for many lights, the sun, skinned and masked meshes, foliage, instanced meshes and voxel worlds
- Ray traced reflections where the screen has no answer, with lit hits and the right colours

**Lighting**
- Many local lights at once, with denoised shadows and resampling, switched on in the project settings
- Area lights render faster and their reflections lose noise and stripes; scenes without area lights skip their cost
- Sun shadows follow a moving sun (a day cycle) without lagging behind
- Faster screen-space reflections; water traces its own mirror rays and keeps what is in front of it out of its refraction

**Multiplayer**
- The dedicated server is in the download: build your game's module for it, host your game on it and package it
  for the machine that runs it (docs/DEDICATED_SERVER.html)
- A player that is still loading on its first start no longer fails to join with "connect timed out"

**Plugins**
- Your own native plugins: Project Settings > Plugins > New Plugin makes one from a template - a component, a Lua
  method and a Blueprint node to start from - and Compile Game Code builds it with the project (docs/PLUGINS.html)
- A plugin built against the SDK loads in the SDK's editor and game
- Plugins add Lua functions through the plugin API; they show in the Lua API reference and in code completion

**Engine**
- Jolt Physics 5.7.0: fixes a race in the physics jobs that could corrupt memory or hang, fast bodies passing
  through others, and contacts with thin and broken triangles
- InstancedMeshComponent: one mesh drawn hundreds of thousands of times, with stable ids, values per instance,
  partial updates, levels of detail and motion vectors for instances that move
- Hakai, a destruction plugin: boxes and convex meshes break into pieces under damage or from Lua and Blueprints,
  with a budget for the debris
- Creating hundreds of small meshes at once no longer stalls a frame on Direct3D 12
- Smoother frame pacing: the refresh-paced presentation mode follows the monitor its window is on (with two
  monitors it could follow the other one), no longer tears and gets an image to the screen sooner; a display with
  a variable refresh rate sets the pace itself
- Faster starts: Vulkan reuses stored pipelines, materials build their extra programs only when they are needed,
  and the engine's caches clean up after themselves

**Templates and samples**
- The First-person template's arena gets side light and a deeper sky
- HakaiDemo: walls, a pillar and a block to shoot apart
- The Cinder sample is no longer part of the download

**Known limitations**
- Ray tracing needs a GPU with hardware ray tracing; without one the engine keeps its shadow maps and probes.
- Hakai breaks convex meshes as they are and other meshes as their box, and its pieces are not replicated.

## alpha-1

First public alpha.

**Editor**
- Level editing with Hierarchy, Inspector and Content Browser (with import), undo and autosave
- Play and Simulate inside the editor
- Project Browser with templates
- Editors for materials, VFX, animation (state machines, blend spaces, retargeting), UI, terrain, water and ocean

**Game logic**
- Blueprints: classes, components and graphs, compiled when you save
- Lua: scripts on actors, with autocomplete in VS Code (Build > Open in VS Code)
- C++: game modules the editor builds and hot-reloads

**Engine**
- Vulkan and Direct3D 12, with temporal upscaling and frame generation
- Physics, navigation, behavior trees and audio
- Multiplayer with a server and clients
- Build > Package Project creates a standalone game
- Help > Report a Problem collects logs and crash reports

**Templates and samples**
- Blank and First-person templates, each as Blueprints & Lua or C++
- Cinder, a small multiplayer shooter

**Known limitations**
- The editor stops working after its expiry date. Packaged games keep running.
- For now the docs are the Getting Started guide and the Lua API reference. Guides for every editor are coming.
- The Blank template is just a flat plane, so you can't see yourself moving until you add something.
