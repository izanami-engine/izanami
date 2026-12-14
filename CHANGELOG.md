# Changelog

## alpha-2

**Ray tracing**
- Hardware ray tracing on Direct3D 12 and Vulkan
- Ray-traced shadows for local lights and the sun, including skinned, alpha-masked and instanced meshes, foliage and voxel worlds
- Ray-traced reflections fill gaps in screen-space reflections and account for lighting at the hit point

**Lighting**
- Shadows for many local lights at once (ReSTIR sampling + denoiser), opt-in in Project Settings
- Area lights: faster, less noise and banding in reflections, no cost in scenes without area lights
- Sun shadows no longer lag behind a moving sun (day/night cycles)
- Faster screen-space reflections
- Water: own reflection rays; fixed objects in front of the water showing up in its refraction

**Multiplayer**
- Dedicated server included: build your game module for it, host your game and package the server (docs/DEDICATED_SERVER.html)
- Fixed clients that were still loading on first start failing to join with "connect timed out"

**Plugins**
- Native C++ plugins: Project Settings > Plugins > New Plugin creates one from a template (component, Lua method, Blueprint node); Compile Game Code builds it with the project (docs/PLUGINS.html)
- Plugins built against the SDK load in the SDK editor and in games
- Plugins can register Lua functions through the plugin API; they show up in the Lua API reference and code completion

**Engine**
- Jolt Physics 5.7.0, with fixes for:
  - a race in the physics job system that could corrupt memory or hang
  - fast bodies tunneling through others
  - contacts with thin or degenerate triangles
- InstancedMeshComponent: one mesh drawn hundreds of thousands of times, with stable instance IDs, per-instance data, partial updates, LODs and motion vectors for moving instances
- Hakai destruction plugin: boxes and convex meshes break into pieces on damage or from Lua and Blueprints, with a debris budget
- Fixed a frame hitch on Direct3D 12 when creating hundreds of small meshes at once
- Refresh-paced present mode: syncs to the monitor the window is on (with two monitors it could sync to the wrong one)
- Refresh-paced present mode: no tearing, lower latency; on VRR displays the display sets the pace
- Faster startup: Vulkan pipeline cache, material variants compiled on demand, engine caches clean up old entries

**Templates and samples**
- First-person template: better lighting and sky in the arena
- New sample: HakaiDemo (destructible walls, a pillar and a block)
- Removed the Cinder sample from the download

**Known limitations**
- Ray tracing needs a GPU with hardware ray tracing. Without one, the engine falls back to shadow maps and probes.
- Hakai breaks convex meshes as they are and other meshes as their bounding box. Fragments are not replicated.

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
