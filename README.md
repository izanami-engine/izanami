# Izanami Engine - alpha-1

An object-oriented game engine and editor for Windows: a level editor with Play in the editor, Blueprints and Lua for
game logic without compiling, C++ game modules for everything else, Vulkan and Direct3D 12, and packaged games that
run on their own.

This is an **alpha**. It is for trying the engine out and telling us what breaks or is missing - not yet for
shipping a game you depend on. Its editor stops starting after **6 March 2027**; a newer alpha replaces it before then.
Games you package with it keep running.

## Download

**IzanamiSDK-alpha-1.zip** from the release page of this repository (139 MB).

SHA-256: `e8f862395db7f1014957b830bc77132847f189b7e57432fa040ecca700e48098`

Unpack it anywhere (a path with spaces is fine) and start `out\release\izanami.exe`.

## What you need

- Windows 10 or 11, 64-bit
- A graphics card with Vulkan 1.3 or Direct3D 12
- For C++ game code only: Visual Studio 2026 (the Community edition is free) or its Build Tools, with the
  "Desktop development with C++" workload - the editor finds them and builds your code itself. Blueprints and Lua
  need nothing else.

## First steps

The editor opens the Project Browser: make a project from a template - Blank or First-person, each made with
Blueprints & Lua or with C++ - and press Play. **Help > Getting Started** walks through the first steps with each.

- [Getting Started](docs/GETTING_STARTED.md): installing, a project from a template, Blueprints, Lua, C++,
  packaging a game, the limits of this alpha
- [Lua API reference](docs/lua_api.md): every function a script can call
- The SDK carries the Cinder sample (`samples/Cinder`), a small multiplayer shooter made with C++ and Blueprints

## Telling us what went wrong

In the editor: **Help > Report a Problem** writes one zip with your computer's system details and the editor's log,
crash and freeze reports included - your user folder, user name and computer name replaced. Nothing is sent
anywhere. Open an issue here (https://github.com/izanami-engine/izanami/issues) with what you did, what happened and what you expected, and
attach that zip. After a crash the editor offers it by itself the next time it starts.

Ideas and missing features are welcome as issues too.

## Licence

The terms of Izanami Engine alpha-1 are in [LICENSE-ALPHA.txt](LICENSE-ALPHA.txt). The engine's sources are not
part of this release: it holds the engine's headers, its prebuilt programs and libraries, the templates and the
sample as source. The components of others it contains, and their licences, are listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
