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

## The rules of the game

The level's GameMode runs on the server as it does when a player hosts. A player who joins gets its controller and its
pawn at a PlayerStart of the level, or beside it while another player stands there, its respawn rules apply, and its
Blueprint events run. **Open Level** and **Restart Level** load the level on the server and take every player along. The
server has no player of its own, so a pawn set to Auto Possess stays without one.

The level needs its World Settings. The server does not start on a level it cannot play; its log says what is missing.

The weather and a running time of day (the sky's `animateInPlay`) go on with the server's ticks. The server sends its
weather and its hour to the players: a player who joins later takes both after the level loads. Beams and decals that a
script creates with a lifetime end on the server as well.

The server draws no frames, so what runs once a frame does not run there: a Lua script's or a C++ actor's `Tick` and a
Blueprint's **Frame Update** event. The rules of the game belong into what runs at the fixed rate on both sides:
`FixedTick` in Lua and C++, the **Tick** event in a Blueprint.

A project with schema version 1 has no GameMode on the server: each player gets the project's multiplayer pawn body
instead, and the level stays the one the server started with.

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
