[Português](README.md) | **English**

<p align="center"><img src="docs/banner.svg" alt="Cobalt Suite"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-game_server-CE422B" alt="Rust">
  <img src="https://img.shields.io/badge/Carbon-plugins-5AD51B" alt="Carbon">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/code-private-555" alt="Private code">
</p>

# Cobalt Suite

A set of C# plugins for **Rust** servers running **Carbon**, built for the Cobalt PVE server. Every plugin has a **full in-game editor** (screens and commands), texts in **Portuguese and English**, and a focus on performance: nothing is allowed to hurt server FPS.

> This page is the suite's showcase. The plugin code is private for now.

## Plugins

| Plugin | What it does | Stage |
|---|---|---|
| **Cobalt Kits** | Kits with cooldowns, usage limits, VIP access and its own in-game screen | In use (v0.32) |
| **Cobalt Image Library** | URL image library: download queue, cache that survives restarts and an ImageLibrary-compatible API | In development (v0.1) |
| **Cobalt Menu** | Server menu: rules, commands, VIP, wipe and links in a single window | In development (v0.2) |
| **Cobalt HUD** | Always-on information on the player's screen | Planned |
| **Cobalt Visualizer** | Tool that draws, outside the game, the UI a plugin sends to Rust, so screens can be reviewed with nobody connected | Internal tool |

## How the suite is built

- **Same interface everywhere:** shared visual base, grid, colors and buttons, reviewed against the Apple HIG before each screen reaches the game.
- **Mockup first:** every screen starts as an HTML mockup, goes through review and only then becomes code.
- **Visualizer:** screens are drawn and checked outside the game with test profiles (player, VIP, moderator, admin).
- **Every command in two languages:** Portuguese and English names.
- **Performance:** timers only while a screen is open, game hooks do minimal work and disk writes are batched.
- **Every release reviewed:** README, commands and screenshots updated together.

## Cobalt Kits in pictures

The screens below come from the HTML mockup, with the same measurements as the plugin's screen.

<p align="center"><img src="docs/screenshots/lista-kits.png" width="840" alt="Kits screen with the list on the left and the kit detail on the right"></p>
<p align="center"><img src="docs/screenshots/kit-em-espera.png" width="840" alt="Kits screen right after claiming a kit, with the cooldown countdown"></p>
<p align="center"><img src="docs/screenshots/categorias.png" width="840" alt="Kits screen with category tabs"></p>

## Roadmap

1. Cobalt Kits: final in-game test.
2. Cobalt Image Library and Cobalt Menu: finish screens and test.
3. Cobalt HUD: get off the ground.
4. Cobalt Statistics: per-player statistics for the suite.
5. Web editor for the whole suite (after the in-game editor).

## Author

[Kelvin Mandriaza](https://github.com/mandriaza) · Efeito Code
