# Changes

## alpha-1

The first public alpha.

- The editor: levels, the Hierarchy and the Inspector, the Content Browser with imports, Play and Simulate in
  the editor, the Console, undo, autosave, and a Project Browser with templates.
- Game logic three ways: Blueprints (classes, components and graphs, compiled as you save), Lua scripts with
  completion in VS Code (Build > Open in VS Code), and C++ game modules the editor builds and reloads.
- Templates: Blank and First-person, each made with Blueprints & Lua or with C++. The Cinder sample.
- Editors for materials, visual effects, animation (controllers, blend spaces, retargeting), user interfaces,
  terrain, water and the ocean.
- Rendering on Vulkan and Direct3D 12, with temporal upscaling and frame generation.
- Physics, navigation and AI (behaviour trees), audio, and multiplayer (a server and its clients).
- Build > Package Project makes a game that runs on its own, without the editor.
- Help > Report a Problem packs what we need to find a problem.

Known limits:
- The editor of this alpha stops starting after its date; packaged games keep running.
- The documentation is the Getting Started guide and the generated Lua reference; guides for every editor follow.
- The Blank template is an empty plane: nothing shows that you move until you add something.
