# Urumqi Metro

> [中文版](README_zh.md)

> A station-building and ticketing expansion for Minecraft Transit Railway. Modeled after the real-world Urumqi Metro Lines 1 & 2 and the Airport MRT, it strings together street-level wayfinding, concourse ticketing, card tapping, platform waiting, and boarding guidance into a complete in-game flow. Recreate real stations or fit the same facilities into your own network. Station names, line colors, termini, and arrival info follow the corresponding MTR data.

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-green)](https://www.minecraft.net/)
[![Loader](https://img.shields.io/badge/Loader-Forge%2047.4.1-blue)]()
[![Version](https://img.shields.io/badge/version-1.0.0--release-brightgreen)]()

[![CurseForge](https://img.shields.io/badge/CurseForge-Download-orange?logo=curseforge&logoColor=white)](https://www.curseforge.com/minecraft/mc-mods/umtr-urumqi-metro)
[![Modrinth](https://img.shields.io/badge/Modrinth-Download-1bd96a?logo=modrinth&logoColor=white)](https://modrinth.com/mod/umtr)

## Overview

Urumqi Metro is a station-building and ticketing expansion for Minecraft Transit Railway. Modeled after the real-world Urumqi Metro Lines 1 & 2 and the Airport MRT, it strings together street-level wayfinding, concourse ticketing, card tapping, platform waiting, and boarding guidance into a complete in-game flow. Recreate real stations or fit the same facilities into your own network.

## Features

- 🏷️ **Station Facilities & Wayfinding**: Double-sided street direction signs, entrance hanging signs, transfer wall/floor stickers, waiting benches, metal barricades, two platform screen door styles, wall-mounted station name signs, and route maps
- 📺 **PIDS & Information Boards**: Two PIDS models bind to MTR platforms to show the next two trains, terminal station, and the in-game clock; double-sided station information boards display exit surroundings, district maps, network maps, and evacuation diagrams
- 🎫 **Ticketing, Top-up & Gates**: Zoomable network map for station selection, Hongshan Card and Octopus independent stored value, gates with entry/exit/maintenance modes
- 🧩 **MTR Data Integration**: Station names, line colors, termini, and arrival info follow the corresponding MTR data
- 🌐 **Localization**: `zh_cn`, `zh_hk`, `lzh`, `en_us`, plus a Uyghur-compatible rendering mode

## Installation

1. Install Minecraft Java Edition 1.20.1 and Java 17+.
2. Install Forge 47.4.1.
3. Place MTR 4.0.5 and `Urumqi-Metro-1.0.0-release-forge-1.20.1.jar` into the `mods/` folder.
4. Install MTR 4.0.5 on both client and server, then launch the game.
5. Installing the Modern UI mod alongside is recommended for better text rendering quality and performance.

## Development Roadmap

### ✅ Completed
- [x] Metro Lines 1 & 2 platform screen doors and Passenger Information Display System (PIDS)
- [x] 2 Airport Express dedicated transfer wall stickers, 2 general transfer wall stickers
- [x] 2 styles of station entrance/exit hanging signs
- [x] New ticketing system, including single-trip ticket issuance and settlement
- [x] Station comprehensive information board system, including station neighborhood map editor
- [x] Text rendering, code structure, and performance optimization
- [x] Remodeled existing platform screen door models
- [x] Metro Line 2 station decoration content (Part 1)
- [x] BRT station wayfinding
- [x] Porting & compatibility
    - [x] 1.21.1 NeoForge
    - [x] 1.20.4 Forge
    - [x] 1.20.1 Forge (MTR3)

### 🚧 In Progress (Estimated H1 2027)
- [ ] Uyghur audio announcements support
- [ ] Diverse Metro PIDS advertisements
- [ ] Cloth Config settings page optimization
- [ ] PBR textures and shader support
- [ ] LOD optimization
- [ ] Metro Line 2 station decoration content (Part 2)
- [ ] Other Urumqi Metro easter eggs

### 🗓️ Planned
- [ ] Urumqi Metro Lines 1 & 2 train addon
- [ ] Third-round porting & compatibility
    - [ ] 1.19.2 Forge / Fabric
    - [ ] 1.18.2 Forge / Fabric
    - [ ] 1.20.4 Fabric
    - [ ] 1.20.1 Fabric
