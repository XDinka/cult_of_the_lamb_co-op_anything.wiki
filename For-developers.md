<p align="right"><b>🇬🇧 English</b> &nbsp;|&nbsp; <a href="Для-разработчиков">🇷🇺 Русский</a></p>

<p align="center"><img alt="For the devout" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/title-devout.png" width="760"></p>

# For developers

*Just want to play? You don't need this page: go to [Installing](Installation).*

The mod is C# on BepInEx 5 and Harmony, based on [COTLMP](https://github.com/GeoB99/COTLMP) by GeoB99,
Neco-Arc and contributors (MIT), which provides the player puppets, the UDP protocol and the integrated
server. Online play goes over Steam's `ISteamNetworkingMessages` (Valve relays, no ports).

## Build

```
dotnet build COTLMP/COTLMP.csproj -c Release "-p:CotlManagedDir=<game dir>\Cult Of The Lamb_Data\Managed"
```

- .NET SDK 10 (the code uses C# 14).
- `CotlManagedDir` points at the game's `Managed` folder: the game's own assemblies are not in the
  repository, so you need the game to build.
- `packaging/build-package.sh` builds the release zip, `packaging/build-installer.sh` the zip and then
  `CotlCoopInstaller.exe` (`installer/`, .NET Framework 4.7.2). Both read their paths from environment
  variables, see the top of each script.
- The installer also runs silently: `CotlCoopInstaller.exe --quiet [--dir "<game folder>"] [--auto uninstall]`.

## Test

`tools/run-pair.sh` builds the mod, deploys it to two copies of the game, and runs a host and a client
against each other on one PC over a loopback stand-in for Steam, then prints both sides' reports.
`COTLMP/Debug/TestHarness.cs` lists the switches (auto-host, auto-join, auto-dungeon, a simulated bad
connection, …). `dotnet run --project tests/ServerChecks` checks the server alone.

## How it works

The [README → For developers](https://github.com/XDinka/cult_of_the_lamb_co-op_anything#for-developers)
section explains each part: transport, shared runs, room owners, enemies and attacks, the host's save,
the map, the cult, tarot, broken things, bad connections. It names the source file for each.

## Contributing

Issues and pull requests are welcome. Follow [`CODING_STYLE.md`](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/blob/main/CODING_STYLE.md),
and don't commit game files or assets: the mod ships none.

<p align="center"><img alt="Credits" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/title-credits.png" width="760"></p>

<p align="center">MIT, see <a href="https://github.com/XDinka/cult_of_the_lamb_co-op_anything/blob/main/LICENSE">LICENSE</a>. Original COTLMP credits: <a href="https://github.com/XDinka/cult_of_the_lamb_co-op_anything/blob/main/CREDITS">CREDITS</a>.<br>
<sub>Cult of the Lamb is © Massive Monster / Devolver Digital. The pictures are drawn from the game's sprites and font.</sub></p>
