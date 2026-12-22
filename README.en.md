[Português](README.md) | **English**

<p align="center"><img src="docs/banner.svg" alt="Cobalt Suite"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-game_server-CE422B" alt="Rust">
  <img src="https://img.shields.io/badge/Carbon-plugins-5AD51B" alt="Carbon">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/code-private-555" alt="Private code">
</p>

# Cobalt Suite

C# plugins for **Rust** servers running **Carbon**. Each one works on its own, and together they complete each other: the shop uses the Economia money, screens become Menu tabs, notices go to the HUD. All of them have a **full in-game editor** and texts in **Portuguese and English**.

> This page is the suite showcase. The plugin code is private for now.

## Plugins

| Plugin | What it does | Version |
|---|---|---|
| **Cobalt Kits** | Kits with cooldown, use limits, levels and VIP access | 0.45.7 |
| **Cobalt Menu** | Server menu: rules, commands, VIP, wipe, links and the other plugins in one window | 0.15.6 |
| **Cobalt HUD** | On-screen information for the player: events, clock, balance and notices | 1.8.2 |
| **Cobalt Loja** | Server shop with buying, selling and a player market | 0.4.3 |
| **Cobalt Economia** | Server money: accounts, transfers and statements | 0.6.2 |
| **Cobalt Skills** | Skill trees with XP, levels, missions and bonuses | 0.2.18 |
| **Cobalt Mochila** | Backpack that opens as a native game container | 0.4.2 |
| **Cobalt Skins** | Skin changer, sets, lock center, requests and building | 0.3.0 |
| **Cobalt Stacks** | Stack size by item, category, group and place | 0.2.4 |
| **Cobalt Statistics** | Per-player statistics and ranking | 1.2.2 |
| **Cobalt Image Library** | Image library by URL, with a cache that survives restarts | 0.3.2 |
| **Cobalt Teleporte** | Homes, friends and server warps | 0.1.1 |
| **Cobalt PVE** | Damage and loot rules, zones and PVP schedule | 0.1.0 |
| **Cobalt NPC** | Enemies with templates, posts, patrols and bosses | 0.1.1 |
| **Cobalt Construção** | Upgrade, remove and self-closing doors | 0.1.1 |
| **Cobalt Veículos** | Garage: buy, call, store and lock | 0.1.1 |
| **Cobalt Fornalha** | Faster furnaces, automatic splitting and pocket recycler | 0.1.0 |
| **Cobalt Clãs** | Clans, roles, alliances and shared access | 0.1.1 |
| **Cobalt Admin** | Players, reports, punishments and roles | 0.1.0 |
| **Cobalt Chat** | Titles, filter, announcements and private messages | 0.1.2 |
| **Cobalt Passe** | Season pass, missions and daily reward | 0.1.0 |
| **Cobalt Eventos** | Cargo satellite, boss and armored convoy on the map | 0.1.0 |
| **Cobalt Bases** | Enemy bases to raid, with built-in blueprint generator, CopyPaste importer, boss and waves | 0.1.0 |

**Status:** every version passes its self-test on a Rust server with Carbon. It has not been tested with players yet.

## How the suite is made

- **Same interface everywhere:** same visual base, grid, colors and buttons.
- **Screens checked** at 1366x768, 1920x1080 and 2560x1440 before each version.
- **Every command in two languages:** a Portuguese and an English name.
- **Performance:** timers only while a screen is open, minimal work in game hooks and batched disk writes.
- **No required dependencies:** third-party plugins are optional.
- **Full manual** for each plugin, in Portuguese and English.

## Screenshots

Drawn from what each plugin sends to the game, with sample data. Screens shown in Portuguese.

<p align="center"><img src="docs/screenshots/kits.png" width="840" alt="Kits: list, items and kit level"><br><sub>Kits: list, items and kit level</sub></p>
<p align="center"><img src="docs/screenshots/skills.png" width="840" alt="Skills: skill tree"><br><sub>Skills: skill tree</sub></p>
<p align="center"><img src="docs/screenshots/veiculos.png" width="840" alt="Vehicles: the player garage"><br><sub>Vehicles: the player garage</sub></p>
<p align="center"><img src="docs/screenshots/clas.png" width="840" alt="Clans: members and roles"><br><sub>Clans: members and roles</sub></p>
<p align="center"><img src="docs/screenshots/pve.png" width="840" alt="PVE: server zones"><br><sub>PVE: server zones</sub></p>
<p align="center"><img src="docs/screenshots/teleporte.png" width="840" alt="Teleport: saved homes"><br><sub>Teleport: saved homes</sub></p>
<p align="center"><img src="docs/screenshots/bases.png" width="840" alt="Bases: enemy bases on the map"><br><sub>Bases: enemy bases on the map</sub></p>

## Roadmap

1. In-game test with the complete suite.

## Author

[Kelvin Mandriaza](https://github.com/mandriaza) · Efeito Code
