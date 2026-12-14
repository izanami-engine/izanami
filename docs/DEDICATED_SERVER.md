# The dedicated server

A dedicated server runs your game without a window, a GPU or a player of its own. It keeps the game's rules, and the
players join it over the network. It is `izanami_server.exe` in this SDK's `out\server\` folder: the same engine as the
editor's, with everything that draws, plays sound or reads input left out.

## Try it

In the SDK folder, with your project's path in place of `D:\Games\MyGame\MyGame.izanamiproject`:

1. Start the server with a level of the project:

   ```powershell
   .\tools\run_server.ps1 -Project "D:\Games\MyGame\MyGame.izanamiproject" -Scene first_person
   ```

   It builds a C++ project's module for the server, writes the plugin lock the server checks into the project's
   `Intermediate\Server\` and starts `out\server\izanami_server.exe`. The server says
   `server: hosting 'first_person' on port 27015` and runs until you press Ctrl+C. The port is the project's,
   **Project Settings > Networking > Default port**; `-Port <port>` takes another one.

2. Join it from the player, once or a few times:

   ```powershell
   .\out\release\izanami_client.exe --project "D:\Games\MyGame\MyGame.izanamiproject" --connect 127.0.0.1:27015
   ```

The server and its players have to come from the same SDK: the server turns a player of another build away.

## Package it

```powershell
.\tools\package_server.ps1 -Project "D:\Games\MyGame\MyGame.izanamiproject"
```

makes `Packages\Server\` in the project's folder. It holds the server, the engine, the project's module built for
the server, the content the server needs (cooked, without textures, meshes or sounds), the server modules of the
project's plugins, the C++ runtime and `THIRD_PARTY_NOTICES.txt`. Copy the folder to the machine that hosts the
game and start the server there:

```powershell
.\izanami_server.exe --scene first_person
```

Players connect to that machine's address and the port. The server talks over UDP, so open the port in the
machine's firewall.

## Code on the server

The server runs your game module, Blueprints and Lua like the player does. A module built for the server has
`IZANAMI_SERVER` set to 1, so code that only makes sense with a screen can stay out:

```cpp
#if !IZANAMI_SERVER
    // a camera shake, a sound
#endif
```

A plugin brings its own code for the server in a module with the role **Server** (`docs\PLUGINS.html`, "Modules").
