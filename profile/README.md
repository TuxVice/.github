<h1 align="center">TuxVice</h1>

<p align="center"><b>GTA VI mods, native on Linux.</b></p>

<p align="center">
  <img alt="Platform: Linux x86-64" src="https://img.shields.io/badge/platform-Linux%20x86--64-FCC624?logo=linux&logoColor=black">
  <img alt="Game: GTA VI" src="https://img.shields.io/badge/game-GTA%20VI-E4007C">
  <img alt="Runs under PengVIn" src="https://img.shields.io/badge/runs%20under-PengVIn-1793D1">
  <img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-2EA44F">
  <img alt="Language: C++" src="https://img.shields.io/badge/language-C%2B%2B-00599C?logo=cplusplus&logoColor=white">
  <a href="https://www.conventionalcommits.org"><img alt="Conventional Commits" src="https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white"></a>
</p>

TuxVice ports GTA VI's Windows mod ecosystem to Linux. Everything here is a native Linux build that runs under
[PengVIn](#credits), the native Linux runtime for GTA VI, with no Wine in between. The ports keep their upstream's
C ABI and behaviour, so mods and plugins written for Windows carry over with few or no changes.

## Projects

| Project | What it is | |
| --- | --- | --- |
| [**ViceHook**](https://github.com/TuxVice/ViceHook) | The GTA VI plugin API, as a PengVIn mod (`libViceHook.so`). Scripts, natives, overlay drawing, input, events, menu pages and hooks for `.so` plugins. | <img alt="Last commit" src="https://img.shields.io/github/last-commit/TuxVice/ViceHook?label=updated"> <img alt="Top language" src="https://img.shields.io/github/languages/top/TuxVice/ViceHook"> |
| [**ViceLua**](https://github.com/TuxVice/ViceLua) | ViceHook's Lua 5.4 and Luau script hosts. Mods written for ViceHook on Windows run unchanged. | <img alt="Last commit" src="https://img.shields.io/github/last-commit/TuxVice/ViceLua?label=updated"> <img alt="Top language" src="https://img.shields.io/github/languages/top/TuxVice/ViceLua"> |
| [**ViceMenu**](https://github.com/TuxVice/ViceMenu) | The mod menu that comes with ViceHook: player, weapons, vehicles, spawning, the garage, teleports, world and 13 languages. | <img alt="Last commit" src="https://img.shields.io/github/last-commit/TuxVice/ViceMenu?label=updated"> <img alt="Top language" src="https://img.shields.io/github/languages/top/TuxVice/ViceMenu"> |
| [**Kerosene**](https://github.com/TuxVice/Kerosene) | ACDevkit's story-mode menu, built on ViceHook. Kerosene's own sources over a small Windows layer. | <img alt="Last commit" src="https://img.shields.io/github/last-commit/TuxVice/Kerosene?label=updated"> <img alt="Top language" src="https://img.shields.io/github/languages/top/TuxVice/Kerosene"> |

## How it fits together

```mermaid
flowchart TD
    game["GTA VI"] --> pengvin["PengVIn"]
    pengvin -- "mod ABI" --> vicehook["ViceHook<br/>libViceHook.so"]
    vicehook -- "plugins/" --> vicelua["ViceLua<br/>Lua and Luau mods"]
    vicehook -- "plugins/" --> vicemenu["ViceMenu"]
    vicehook -- "plugins/" --> kerosene["Kerosene"]
    vicemenu -. "shares the Lua host" .-> vicelua
```

## Getting started

1. Build and install [ViceHook](https://github.com/TuxVice/ViceHook#building): copy `dist/vicehook` into
   PengVIn's mods folder and enable **ViceHook** in the launcher's Mods tab.
2. Build the plugins you want and put their `.so` files in ViceHook's `plugins/` folder.
3. Start the game. **Insert** reloads every plugin, and `ViceHook.log` says what loaded and why anything didn't.

| Key | What it does |
| --- | --- |
| **Insert** | Reload the plugins (ViceHook) |
| **F4**, or d-pad down + Y | Open ViceMenu |
| **F5**, or d-pad down + X | Open Kerosene |

To switch a plugin off without removing it, list it in `ViceHook.ini` under `[plugins] off`.

## Contributing

Every change goes through a pull request to `main`, with one approving review. Commits and PR titles follow
[Conventional Commits](https://www.conventionalcommits.org) with a lowercase subject, and each commit covers one
concern. A check lints every PR's title and body.

## Credits

- [ViceHook](https://github.com/0x000NULL/vicehook), ViceLua and ViceMenu by Ethan Aldrich
- [Kerosene](https://github.com/ACDevkit/Kerosene) by ACDevkit and the Kerosene contributors ([kerosene.gg](https://kerosene.gg))
- PengVIn, shared over [Radicle](https://radicle.dev) as `rad:z2K8fticzSEZb5PF9YDFk2GHY3V3b`
- [Lua](https://www.lua.org), [Luau](https://luau.org), [stb](https://github.com/nothings/stb) and the
  [Noto fonts](https://fonts.google.com/noto)

Each project keeps its upstream licence and notices.

<sub>TuxVice is a fan project, not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft
Auto and GTA are their trademarks. The mods are meant for story mode.</sub>
