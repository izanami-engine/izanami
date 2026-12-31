# Getting started with Izanami Engine

This page takes you from the SDK folder to a running game. It takes about five minutes to read. Izanami Engine is an
alpha: the last section says what is unfinished.

You can make a game without writing C++. Game logic is built from **Blueprints** (graphs of nodes) or **Lua**
scripts. C++ is optional.

## What you need

- Windows 10 or 11, 64-bit, and a graphics card with a current driver: Vulkan 1.3, or Direct3D 12 with Shader
  Model 6.6 (most cards from 2018 on).
- **Blueprint or Lua: nothing else.** No compiler, no downloads. For Lua, Visual Studio Code with the Lua
  extension (`sumneko.lua`) is optional: every new project carries the definitions it needs for completion. The
  editor's own Script Editor needs nothing.
- **C++:** Visual Studio 2026 (the free Community edition is enough) or the *Build Tools for Visual Studio 2026*
  (the compiler without the IDE), with the workload *Desktop development with C++*, including *C++ CMake tools for
  Windows*. CMake and Ninja come from inside it; nothing else is installed. The compiler, MSVC, must be
  **v14.52 or newer** - this engine was built with MSVC 19.52.37032 (the v14.52 toolset) - and not newer than the C++ runtime the
  editor runs with (14.52.37029.0). With several MSVC versions installed, the build takes the engine's own,
  else the newest one that fits. A module built with an MSVC outside that range is refused when it loads; the
  message names both versions and what helps.

## Start the editor

Run `out\release\izanami.exe` in the SDK folder. Without a project it opens the **Project Browser**.

## Create a project

1. In the Project Browser choose **Create project** on the left.
2. Give it a **Project name** and a **Location** anywhere on disk. The SDK folder stays as it is.
3. Pick a **Template**: **Blank** (an empty level with a sky, a floor and a player start) or **First-person** (a
   small arena with targets, a character and a weapon).
4. Pick the **Game code**: **Blueprint & Lua** (nothing is compiled) or **C++** (needs the tools above).
5. Press **Create and open**.

The first start takes about ten seconds longer: the renderer compiles its shaders, and the start screen says so.
Later starts reuse them. Shaders that compile after that show as a line in the viewport.

From a terminal, the same: `out\release\izanami.exe --new-project "D:\Games\MyGame" --project-template first-person
--project-code none` (templates `blank`, `first-person`; code `none`, `cpp`), then
`out\release\izanami.exe --project "D:\Games\MyGame\MyGame.izanamiproject"`.

## First steps without code: Blueprint

With a **First-person** project made as *Blueprint & Lua*:

1. Press **Play** (F5). Click into the viewport so the game takes the mouse. Walk with W A S D, sprint with Shift,
   look with the mouse, shoot with the left button and reload with R. A target needs three hits. **Shift+F1** gives
   the mouse back; F5 stops.
2. In the **Content Browser** open the folder `blueprints` and double-click `BP_FirstPersonWeapon`. The Blueprint
   editor opens: the graph in the middle, the class's **Variables** on the left.
3. Under Variables find **Damage** and change `10` to `30`.
4. Press Play again: one hit now takes a target down. Play takes the change along; **Compile** in the Blueprint
   editor's toolbar applies it without playing, and **Save** (Ctrl+S) writes it to the Blueprint's file.

The same editor is where you add nodes: right-click the graph and type what you look for. Drag a wire from a pin to
empty canvas, and the list shows only what fits it.

## First steps with Lua

With a **Blank** project made as *Blueprint & Lua*:

1. In the Content Browser choose **New > Lua Script**. `NewScript` appears in the open folder with its name ready
   to type; press Enter, and it opens in the Script Editor - a commented template.
2. In the **Hierarchy** choose **Add > Shapes > Cube**.
3. Give the script to the cube: drag the script from the Content Browser onto the cube's **Inspector**, or select
   the cube and right-click the script, **Assign to Selection**.
4. Press Play. The cube moves up and down, and the **Console** shows `Hello from Cube`.
5. Change a number in the script (`speed`, `height`) and save (Ctrl+S). The running game takes the new script at
   once. `BeginPlay` runs again only at the next Play. Typing `self:` or `Izanami.` in the Script Editor lists what
   you can call.

A mistake in a script shows as a red line in the Console with the script's name and line; click it to open the
script there. A script that does not compile stops Play with a button that opens the script at its error.

## First steps with C++

With a **First-person** project made as *C++*:

1. **Create and open** compiles the project's module (under a minute) and then opens the project. If
   a project is opened before its module is built, the editor asks: **Build now** builds it, **Open without**
   opens the project without its C++ classes. Blueprints and Lua work either way.
2. **File > Create C++ Class...**: choose *Component*, name it, then **Create and Compile**. The module is compiled
   and reloaded while the editor stays open.
3. Select an actor. In the Inspector press **Add** beside *Components*: your class is in the list under the
   project's name.
4. Press Play.

After editing C++ files, **Build > Compile Game Code** (Ctrl+Alt+B) compiles and reloads. Compiler errors appear
in the Build Output; click one to open the file. The project folder opens in Visual Studio (*Open a local
folder*) or VS Code (`<Name>.code-workspace`). From a terminal, in the SDK folder:
`.\build.ps1 -Config release -Target game -Project "D:\Games\MyGame\MyGame.izanamiproject"`. Code that several
projects share goes into a plugin: `docs\PLUGINS.html`.

## Where things are

- **Viewport** (centre): the level. W, E and R move, rotate and scale the selection; right-click to add something
  where you point.
- **Hierarchy** (left): every actor of the level; **Add** places a new one.
- **Inspector** (right): the selected actor's name, position and components.
- **Content Browser** (bottom): the project's files - levels, Blueprints, scripts, materials; **New** and
  **Import** are here. Ctrl + mouse wheel resizes thumbnails.
- **Console** (bottom, beside the Content Browser): messages, warnings and errors; the status bar counts them.
- **Menu bar**: File (levels, project settings, Create C++ Class), Build, Window (every other editor: materials,
  animation, effects, the Script Editor), Help (this page, the keyboard shortcuts).

**File > Save** (Ctrl+S) saves the level or the open document; Ctrl+Z undoes any step.

## Package your game

A package is a folder you can hand to a player: the game's player, the engine and the cooked content - without
your sources and without the editor.

1. Save the level and choose **Build > Package Project**. The status bar shows the job; a toast says when it is
   done.
2. The package is the project's folder `Packages\Windows`. The game in it has your game's name - `MyGame.exe`,
   in a window titled MyGame (Project Settings, *Product name*) - and opens on the project's startup level.
3. Hand out the whole folder. It needs no installation: Microsoft's C++ runtime files are beside the player, and
   `THIRD_PARTY_NOTICES.txt` names the third-party software inside.

- A project made as **Blueprint & Lua** packages with nothing else installed - no compiler, no Visual Studio.
  Nothing is compiled.
- A **C++** project's module is compiled for the player first, so packaging needs the tools of *What you need*.
- Lua scripts go into the package compiled, without their text; an error still names its line. To ship the text
  (for modding), turn on **Project Settings > Packaging > Ship Lua scripts as text**.
- **Project Settings > Packaging > Icon**: an `.ico` or square `.png` of the project becomes the game's icon; its
  file properties show the product name, company and version.
- A package is one build: to change a file in it, package the game again.

From a terminal, in the SDK folder, the same:
`.\tools\package_shipping.ps1 -Config release -Project "D:\Games\MyGame\MyGame.izanamiproject"`.

Packaging uses the SDK's *shipping* configuration (`EngineSDK.json` lists the configurations this SDK has).

## The Lua API and the logs

- Every function a script can call: [lua_api.html](lua_api.html) (with a search box), or `lua_api.md`. In the
  editor: **Help > Getting Started > Lua API reference** - that list includes your project's plugins.
- The editor's log is `izanami.log` in the SDK folder; the run before it is `izanami.log.old`. A game started from the
  editor logs into the project's `Saved\Logs`.
- A crash writes where it happened into the log. Please send the log with a bug report.

## Known limits of this alpha

- Windows only. Formats and APIs can change between alpha releases; a project may need changes after an update.
- C++ modules need an MSVC from v14.52 up to the editor's C++ runtime: a newer MSVC needs
  v14.52 installed beside it, or a newer runtime beside the editor.
- **Experimental:** the UI designer (game menus and HUDs).
- **Missing:** ray tracing and DLSS; players for Linux and consoles; tutorials beyond this page.

Questions and bugs: send `izanami.log`.
