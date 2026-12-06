# Changelog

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
