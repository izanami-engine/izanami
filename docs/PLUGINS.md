# Plugins

A plugin is C++ code that adds to the engine for a project: components, Lua functions, Blueprint nodes and more.
It lives in the project's `Plugins` folder, builds with the project's C++ module and loads when the project opens.
One plugin can go from project to project.

**Project Settings > Plugins > Add Plugin** lists the plugins that come with the engine or are in the project's
`Plugins` folder. Click **Apply** to load a plugin you added. The editor restarts for that.

## Make one

1. Open **Project Settings > Plugins**, type a name - say *Spin Tools* - and click **New Plugin**.
2. **Build > Compile Game Code** builds it.
3. Click **Apply** in Project Settings > Plugins. The editor restarts and loads the plugin.

From a terminal the first step is
`izanami.exe --project MyGame.izanamiproject --new-plugin "Spin Tools"`, and the second
`.\build.ps1 -Config release -Target game -Project <path>\MyGame.izanamiproject` in the SDK folder.

A plugin is C++, so the project needs C++: **File > Create C++ Class** adds it to a Blueprint & Lua project. The
build needs the same compiler as a C++ module: MSVC **v14.52 or newer** (this engine was built with
MSVC 19.52.37032 (the v14.52 toolset)).

## What you get

`Plugins/spin-tools/` holds:

- `spin-tools.izanamiplugin.in` - the plugin's manifest: its id, name, version, description, licence, the engine
  versions it supports and its modules. The build writes the manifest of each configuration from it,
  `spin-tools.release.izanamiplugin`, with what it was built with.
- `Source/Runtime/SpinToolsModule.cpp` - what the plugin adds.
- `Source/Runtime/SpinnerComponent.h` and `.cpp` - a component that turns its actor, with its speed, *Turns per
  Second*, in the editor's Details.

The module adds three things to start from: the Spinner component (*Add Component > Spin Tools*), the Lua method
`actor:spin_tools_set_spin(turns)` and the Blueprint node *SpinTools.SetSpin*. Names start with the plugin's, so
two plugins made from the template do not clash.

## What a module adds

```cpp
#include "engine/plugin/PluginModule.h"

IZANAMI_PLUGIN_MODULE(module)
{
    module.AddComponent<SpinTools::SpinnerComponent>("Spin Tools");
    module.AddLuaMethod("spin_tools_set_spin", &LuaSetSpin, "(turns: number)", "Sets the actor's spin.");
    module.AddBlueprintNode(SetSpinNode());
}
```

- **Components** are written as in a C++ module: `IZANAMI_CLASS` and an `IZANAMI_PROPERTY` row per property the
  editor shows.
- **Lua functions** are `actor:name(...)` methods (`AddLuaMethod`) or `Izanami.name(...)` functions
  (`AddLuaFunction`), written against `engine/scene/LuaExtensions.h`. The signature is what the Lua API reference
  and the code completion show.
- **Blueprint nodes** are `BlueprintNodeDef`s from `engine/blueprint/BlueprintNodeRegistry.h`.

The engine publishes all of this while the plugin runs and takes it back before it unloads. When you compile
again while the editor runs, the editor loads the new build of a plugin it already has.

The plugin API has more than that: editor commands, panels and documents, console commands, services, asset kinds,
data asset schemas, asset cookers, save data and settings sections. They are the registration kinds of
`engine/plugin/PluginSDK.h`, which a module stages from its own entry point (`engine/plugin/PluginApi.h`).

## Modules

A module is one DLL with a role: **Runtime** (the editor and the game), **Editor** (the editor only), **Server**
(the dedicated server) or **Cook** (when content is cooked for a package). The template has a runtime, a server
and a cook module, all built from `Source/Runtime/`; an Editor module also builds `Source/Editor/`. The manifest
lists the modules; the build makes `Binaries/Win64/<configuration>/<id>.<module>.dll` from each.

A plugin can carry content too: a `content` entry in its manifest mounts its `Content` folder, and the project
reaches it as `plugin://<id>/...`.

## After an SDK update

A plugin is built for one SDK: its public headers, a configuration (debug, release, shipping, server) and a
compiler the engine accepts. After an SDK update, build the project again (Compile Game Code, or `build.ps1`). A
plugin built for another SDK is refused when the project opens, and the log says which one and why.

## The plugin lock

`Config/Plugins.lock.json` records exactly which plugin builds the project uses. While you work, the editor
updates it for the project's own plugins - the ones whose code is in the project - and for the engine's. A new or
changed plugin without its code (someone else's build) and a change to the engine's plugins need **Apply** in Project
Settings > Plugins. A packaged game uses its lock as it is.

## Unusable plugins

A folder in `Plugins` whose name does not match its plugin, or whose manifest is missing for this configuration or
fails to load, is skipped and logged once. The project still opens unless it requires the plugin. Two folders with
the same plugin are refused, because it is ambiguous which one to load.

With **Required** off in Project Settings > Plugins, a project also opens when the plugin or one of its dependencies
is missing, not built or made for another engine version. The log reports the skipped plugin and the reason, and the
lock stays unchanged for the machines that have it. **Apply** keeps the lock entry too, but cannot turn another plugin
on or off on such a machine, and packaging fails: do both on a machine that can use the plugin, or turn the plugin off
first.

## Trust

A plugin is native code. It runs with the same rights as the editor and the game - there is no sandbox. Use
plugins whose code you have read, or whose author you trust.
