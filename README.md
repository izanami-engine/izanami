# Izanami Engine alpha-3

A lightweight 3D game engine for Windows. Make games with Blueprints, Lua and C++ in one editor, with Vulkan and
Direct3D 12 rendering and multiplayer built in - all in a 180 MB download.

![The editor with a scene open: a glowing portal between stone arches, with the hierarchy, the inspector and the content browser around it](docs/images/editor-scene.jpg)

<p align="center">
  <a href="https://github.com/izanami-engine/izanami/releases"><b>Download alpha-3</b></a> ·
  <a href="docs/GETTING_STARTED.md">Getting Started</a> ·
  <a href="https://izanami-engine.github.io/izanami/atlas/">Engine Atlas</a> ·
  <a href="#found-a-bug">Report a bug</a>
</p>

> **This is an alpha.** It's for trying things out and telling us what breaks. The editor stops working after
> **30 June 2027** - a new alpha will be out before then. Games you package keep working.

## Why Izanami?

- **Blueprints, Lua and C++ in the same project.** Pick what fits and mix them. Blueprints compile when you save, Lua
  gets autocomplete in VS Code, and the editor builds and hot-reloads your C++ game module.
- **One editor for all of it.** Levels, Blueprints, materials, VFX, animation (state machines, blend spaces,
  retargeting), UI, terrain, water and ocean.
- **Multiplayer from the start.** Replication and RPCs, and a listen server in the editor: press **MP** and a second
  player joins in its own window. Your game gets a dedicated server as well, without a window or a GPU, ready to
  package for the machine that hosts it.
- **Vulkan and Direct3D 12,** with temporal upscaling and frame generation.
- **Games that run on their own.** Build > Package Project makes a standalone game.
- **Unzip and run.** No installer, no account.

## Download

Get **IzanamiSDK-alpha-3.zip** (180 MB) from the [Releases](https://github.com/izanami-engine/izanami/releases) page.

SHA-256: `65cc123c5c412cea7b119354b7f908b1c47b7e84575ac86e2d9ae69196ba0d53`

Unzip it anywhere and run `out\release\izanami.exe`.

## Requirements

- Windows 10 or 11 (64-bit)
- A GPU with Vulkan 1.3 or Direct3D 12
- Only for C++: Visual Studio 2026 (Community is free) or the Build Tools, with "Desktop development with C++".
  The editor finds it and compiles your code for you. Blueprints and Lua need nothing extra.

## Getting started

The editor opens with the Project Browser. Pick a template - Blank or First-person, each as a Blueprints & Lua or a
C++ version - and hit Play. **Help > Getting Started** walks you through the rest.

- [Getting Started](docs/GETTING_STARTED.md) - setup, templates, Blueprints, Lua, C++ and packaging
- [Lua API reference](docs/lua_api.md)
- [Plugins](docs/PLUGINS.md) - your own C++ plugins
- [Dedicated server](docs/DEDICATED_SERVER.md) - host your game, package its server
- [Game UI](docs/UI.md) - menus, lists, bindings and animations
- [Abilities](docs/ABILITIES.md) - abilities, effects and attributes in data files

The download has three samples in `samples`: `UiShowcase` (start menu, settings, inventory and HUD), `AbilitiesDemo`
(three abilities in the first-person arena) and `HakaiDemo` (a wall, a pillar and a block that break apart when shot).

## Screenshots

The Blueprint editor with the first-person template's weapon, and the material editor with a live preview:

<p>
  <img src="docs/images/editor-blueprint.jpg" width="49%" alt="The Blueprint editor with the first-person template's weapon">
  <img src="docs/images/editor-material.jpg" width="49%" alt="The material editor: a lava rock material's node graph and its preview on a sphere">
</p>

Isekai (working title), a first-person roguelike we're making with Izanami. It's in development and planned for Steam:

<p>
  <img src="docs/images/isekai-ruins.jpg" width="49%" alt="Isekai: a knife swing at stone golems in front of an overgrown aqueduct">
  <img src="docs/images/isekai-portal.jpg" width="49%" alt="Isekai: a mage with a flame in one hand in front of a glowing portal">
  <img src="docs/images/isekai-boss.jpg" width="49%" alt="Isekai: a stone guardian with floating hands, the boss of the ruins">
  <img src="docs/images/isekai-golems.jpg" width="49%" alt="Isekai: a shotgun aimed at two jumping stone golems">
</p>

Block & Bonk, a block-building game we're making with Izanami in C++. Its source code will come out as a sample:

<p>
  <img src="docs/images/blockandbonk-castle.jpg" width="49%" alt="Block & Bonk: a castle with flags above a village, a river and a bridge, built in the game">
  <img src="docs/images/blockandbonk-mountains.jpg" width="49%" alt="Block & Bonk: a player in front of snowy mountains and a lake">
</p>

Effects made with the engine, from a test level (it isn't part of the download):

<p>
  <img src="docs/images/vfx-hologram.jpg" width="49%" alt="A hologram of a planet">
  <img src="docs/images/vfx-fire-tornado.jpg" width="49%" alt="A fire tornado">
  <img src="docs/images/vfx-explosion.jpg" width="49%" alt="A volumetric explosion">
  <img src="docs/images/vfx-magic.jpg" width="49%" alt="A magic circle fires a bolt at a stone">
</p>

## How it's built

```mermaid
flowchart TB
    editor["Editor"] --> engine
    player["Player<br>packaged games"] --> engine
    server["Dedicated server"] --> engine
    engine["Engine<br>one DLL"] -->|loads| game["Your game"]
    game --> blueprints["Blueprints"] & lua["Lua"] & cpp["C++ module"] & plugins["Plugins"]
    blueprints & lua & cpp & plugins --> world["World<br>actors and components"]
    world --> systems["Systems<br>physics, AI, UI<br>animation, audio<br>networking, VFX<br>terrain, water"]
    world --> renderer["Renderer"]
    renderer --> vulkan["Vulkan"] & d3d12["Direct3D 12"]
```

Want the details? The [Engine Atlas](https://izanami-engine.github.io/izanami/atlas/) walks through the engine's layers, game code, a single frame,
multiplayer, and how a project becomes a packaged game.

## Found a bug?

In the editor, use **Help > Report a Problem**. It saves a zip with your system info and the editor log, including
crash reports. Your username, user folder and PC name are removed, and nothing gets uploaded. Then
[open an issue](https://github.com/izanami-engine/izanami/issues), tell us what happened and attach the zip. If the editor crashes, it offers
this the next time you start it.

Ideas and feature requests are welcome too.

## License

See [LICENSE-ALPHA.txt](LICENSE-ALPHA.txt). The download contains the engine's headers and prebuilt binaries, plus
the templates and the sample as source - the engine's source code isn't included. Third-party components and their
licenses are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
