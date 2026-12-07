# Izanami Engine alpha-1

A lightweight 3D game engine for Windows. Make games with Blueprints, Lua and C++ in one editor, with Vulkan and
Direct3D 12 rendering and multiplayer built in - all in a 139 MB download.

![The editor with a scene open: a glowing portal between stone arches, with the hierarchy, the inspector and the content browser around it](docs/images/editor-scene.jpg)

<p align="center">
  <a href="https://github.com/izanami-engine/izanami/releases"><b>Download alpha-1</b></a> ·
  <a href="docs/GETTING_STARTED.md">Getting Started</a> ·
  <a href="https://izanami-engine.github.io/izanami/atlas/">Engine Atlas</a> ·
  <a href="#found-a-bug">Report a bug</a>
</p>

> **This is an alpha.** It's for trying things out and telling us what breaks. The editor stops working after
> **6 March 2027** - a new alpha will be out before then. Games you package keep working.

## Why Izanami?

- **Blueprints, Lua and C++ in the same project.** Pick what fits and mix them. Blueprints compile when you save, Lua
  gets autocomplete in VS Code, and the editor builds and hot-reloads your C++ game module.
- **One editor for all of it.** Levels, Blueprints, materials, VFX, animation (state machines, blend spaces,
  retargeting), UI, terrain, water and ocean.
- **Multiplayer from the start.** Replication and RPCs, and a listen server in the editor: press **MP** and a second
  player joins in its own window. There's a dedicated server build too - it comes into the download in a later alpha.
- **Vulkan and Direct3D 12,** with temporal upscaling and frame generation.
- **Games that run on their own.** Build > Package Project makes a standalone game.
- **Unzip and run.** No installer, no account.

## Download

Get **IzanamiSDK-alpha-1.zip** (139 MB) from the [Releases](https://github.com/izanami-engine/izanami/releases) page.

SHA-256: `e8f862395db7f1014957b830bc77132847f189b7e57432fa040ecca700e48098`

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
- `samples/Cinder` in the download - a small multiplayer shooter made with C++ and Blueprints

## Screenshots

The Blueprint editor with the first-person template's weapon, and the material editor with a live preview:

<p>
  <img src="docs/images/editor-blueprint.jpg" width="49%" alt="The Blueprint editor with the first-person template's weapon">
  <img src="docs/images/editor-material.jpg" width="49%" alt="The material editor: a lava rock material's node graph and its preview on a sphere">
</p>

Block & Bonk, a block-building game we're making with Izanami in C++. Its source code will come out as a sample:

<p>
  <img src="docs/images/blockandbonk-world.jpg" width="49%" alt="Block & Bonk: a river winds between terraced hills and a forest">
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
    subgraph programs["Three programs on one engine"]
        direction LR
        editor["Editor"]
        player["Player<br>your packaged game"]
        server["Dedicated server"]
    end
    subgraph game["Your game"]
        direction LR
        blueprints["Blueprints"]
        lua["Lua"]
        cpp["C++ module"]
        plugins["Plugins"]
    end
    programs -->|load| game
    game -->|actors and components| world["World"]
    world --> systems["Systems<br>physics, animation, audio, AI, networking,<br>VFX, UI, terrain, water"]
    world --> renderer["Renderer"]
    renderer --> vulkan["Vulkan"]
    renderer --> d3d12["Direct3D 12"]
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
