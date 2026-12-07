# Izanami Engine alpha-1

A game engine and editor for Windows. Build levels in the editor, write game logic with Blueprints, Lua or C++,
render with Vulkan or Direct3D 12, and package standalone games.

![A gate to a dusk world opens in a stone arch - an effect made with Izanami](docs/images/vfx-telekinesis-gate.jpg)

> **This is an alpha.** It's for trying things out and telling us what breaks. The editor stops working after
> **6 March 2027** - a new alpha will be out before then. Games you package keep working.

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

The editor with a scene open, and the Blueprint editor with the first-person template's weapon:

<p>
  <img src="docs/images/editor-scene.jpg" width="49%" alt="The editor with a scene open: the hierarchy, the viewport, the inspector and the content browser">
  <img src="docs/images/editor-blueprint.jpg" width="49%" alt="The Blueprint editor with the first-person template's weapon">
</p>

Effects made with the engine, from a test level - a hall with one effect per bay (it isn't part of the download):

![The test level: a long hall with an effect in every bay](docs/images/vfx-hall.jpg)

<p>
  <img src="docs/images/vfx-explosion.jpg" width="49%" alt="A volumetric explosion">
  <img src="docs/images/vfx-fire-tornado.jpg" width="49%" alt="A fire tornado">
  <img src="docs/images/vfx-magic.jpg" width="49%" alt="A magic circle fires a bolt at a stone">
  <img src="docs/images/vfx-chain-lightning.jpg" width="49%" alt="Chain lightning jumps between metal targets">
  <img src="docs/images/vfx-hologram.jpg" width="49%" alt="A hologram of a planet">
  <img src="docs/images/vfx-healing.jpg" width="49%" alt="Vines and flowers grow over a wounded figure and heal it">
  <img src="docs/images/vfx-rain.jpg" width="49%" alt="Rain on a fountain and a stone floor">
  <img src="docs/images/vfx-rift.jpg" width="49%" alt="A glowing rift tears open in the air">
</p>

## How it's built

```mermaid
flowchart TD
    Editor["Editor"] --> Programs["Programs: editor, player, dedicated server"]
    Programs --> Game["Your game: Blueprints, Lua, C++ module, plugins"]
    Game --> World["World: actors and components"]
    World --> Systems["Systems: physics, animation, audio, AI, networking, VFX, UI, terrain, water"]
    Systems --> Renderer["Renderer: Vulkan and Direct3D 12"]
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
