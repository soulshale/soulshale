<p align="center">
  <img src="docs/assets/logo.svg" width="112" alt="Soulshale logo">
</p>

<h1 align="center">Soulshale</h1>

<p align="center">
  <b>Vanilla Minecraft. Written in Rust.</b><br>
  A Minecraft: Java Edition server that aims to play exactly like Vanilla, while being fast and light on memory.
</p>

> **Beta.** Soulshale `0.1.0-beta.34` is a beta. Back up your worlds.

> **Built with AI.** Soulshale is developed with AI.

## Why I'm building this

My goal with Soulshale has been, from the very beginning of development, to create a clean, high-performance, and customizable structure that can be easily expanded upon with AI models. I don’t want the project to end up as AI slop, which is why I place a great deal of importance on its architecture. I want to keep Soulshale up to date, fix bugs, and maintain a strong foundation. Major changes can be made easily in plugins or forks—the code is built for that.

— Hannes

## Try it

Join the public test server with Minecraft: Java Edition 26.4 (or any version from 1.20):

```
soulshale.org
```

The test server runs the newest development build, and its world is reset every Monday.

Or get your own free Soulshale test server at [megapanel.cloud](https://megapanel.cloud).

## What works

- **Minecraft 26.4**, with Vanilla world generation, mobs, redstone, commands and survival.
- **Older Java clients** from 1.20 to 26.2 can join.
- **Bedrock players** can join (built in).
- **Paper and Spigot plugins**: put the jars into `plugins/` (optional, still beta).
  The Open Bukkit Layer can also be used by other
  servers; its interface is still being reworked for that, so expect changes.
- **Native plugins** in Rust or C with a stable API.
- **Vanilla, Paper and Spigot worlds** open as they are.
- **Profiles**: `balanced` (default: faster than Vanilla without changes players notice) or `vanilla` for the most exact Vanilla behaviour.
- **Windows, Linux, macOS, Docker and Pterodactyl.** No Java needed.

## How light is it?

| | Soulshale | Paper 26.3 |
|---|---:|---:|
| RAM at idle | **47 MiB** | 1366 MiB |
| RAM with 100 players | **304 MiB** | 3003 MiB |
| Start (existing world) | **0.5 s** | 13.6 s |

### Even on a Raspberry Pi Zero 2 W

A test with Soulshale `0.1.0-beta.13` on a Raspberry Pi Zero 2 W (four 1 GHz cores, 512 MB RAM),
Raspberry Pi OS Lite 64-bit, a SanDisk Ultra microSD card and the built-in WiFi. Friends joined
from outside over the internet.

- Started in about **5 seconds** with a new world, limited to 3 of the 4 cores.
- About **155 MiB RAM** with one player.
- **8–11 ms per tick** while playing (50 ms is the limit for 20 ticks per second).

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Soulshale-x64.7z](../../releases) | Run installer → launch Soulshale |
| **Linux x64** | [Soulshale-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Soulshale-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

On the first start, accept the [Minecraft EULA](https://aka.ms/MinecraftEULA).

## License

Licensed under the Apache License, Version 2.0; see NOTICE.

Soulshale is not an official Minecraft product and is not approved by or associated with Mojang
or Microsoft. It contains no Minecraft code or assets.
