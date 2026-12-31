# Adventure Land — 3D World Explorer

**Live Demo:** [https://alenael.github.io/](https://alenael.github.io/)

An unofficial, browser-based 3D world, weather, audio, spawn, wiki, and cosmetics explorer for [Adventure Land](https://adventure.land).

![Adventure Land 3D World Explorer — Mainland Town Square](./og_preview.jpg)

## Screenshots

| Worlds & Biomes | Weather & Lighting |
| :---: | :---: |
| ![Winterland Snowy Sunset](./screenshots/winterland_sunset.jpg)<br><sub>Winterland Snowy Sunset</sub> | ![Desertland Sunset Oasis](./screenshots/desert_oasis.jpg)<br><sub>Desertland Sunset Oasis</sub> |
| ![Spooky Town Graveyard](./screenshots/spookytown_graveyard.jpg)<br><sub>Spooky Town Graveyard</sub> | ![Spooky Forest Storm](./screenshots/halloween_storm.jpg)<br><sub>Spooky Forest Storm</sub> |
| ![Interactive Wiki & Spawn Inspector](./screenshots/hud_inspector.jpg)<br><sub>Interactive Wiki & Monster Spawn Inspector</sub> | ![3D Cosmetics Studio](./screenshots/cosmetics_studio.jpg)<br><sub>3D Cosmetics Gallery & Animation Studio</sub> |

## Features
- **Interactive 3D World Maps:** Full 3D reconstruction of Adventure Land's overworlds, interiors, caves, and dungeons — including an interactive procedural **Cave of Many Dreams** floor generator (with seed & randomize controls) — with dynamic lighting (`Auto` / `Day` / `Sunset` / `Night`), skybox, weather presets, and auto-tuned graphics settings (`Fast` / `Perf` / `Balanced` / `Ultra`, Bloom, SSAO, God Rays, Water Reflections, Ground Mist, Depth of Field, Render Scale, and FPS cap).
- **3D Spatial Audio & Zone Music:** Adventure Land zone music loops, stereo-panned 3D sound effects with distance rolloff, UI & emote audio, and dynamic weather/biome ambience with per-channel volume controls in Settings.
- **Living World Preview & Monster Spawns:** Ambient wandering monsters, optional visual-only **Demo Combat** adventurer parties (`Layers → Demo Combat`), on-demand World Boss simulations from Boss cards, and 3D spawn boundary/rage-box overlays with game-data-backed respawn stats.
- **Global Search & Interactive Game Wiki:** Search maps, monsters, NPCs, items, sets, cosmetics, skills, buffs, classes, and titles with drop tables, crafting recipes, exchanges, map connections, inspector Back/Forward history, and instant 3D navigation.
- **Interactive Map Layers:** Clickable doors & portals to travel between maps, plus toggleable Monster Spawns, Wandering Monsters, Demo Combat, Labels, Doors & Portals, Zones (Fishing / Mining / Traps / Quirks), Collision Walls, and NPC Roam Bounds overlays.
- **Seasonal Map Snapshots:** Switch between live and captured seasonal map variants in Settings.
- **3D Cosmetics Gallery & Animation Studio (`cgallery`):** Visual pixel-art Wardrobe across Body & Armor, Head & Hair, Hats, Face & Flair, and class-filtered Weapons with per-class outfit persistence, official class base looks on Reset, adjustable animation speed, Auto Showcase, Outfit JSON export, and shareable outfit links.
- **Auto-Updating Shareable URLs:** Opening maps, monsters, NPCs, items, sets, skills, buffs, classes, titles, or Cave of Many Dreams seeds updates the URL automatically for easy sharing — or press `C` to copy `{ map, x, y }` coordinates and `L` to copy a shareable location link.

## Controls
- **Left-Drag / `WASD` / Arrow Keys:** Pan camera
- **Right-Drag / `Q` & `E`:** Orbit camera
- **Mouse Wheel / `+` & `-`:** Zoom
- **Click a Door, NPC, or Monster:** Travel or inspect
- **`/` or `Ctrl+K` (`Cmd+K`):** Open global search
- **`M`:** Mute / unmute audio
- **`C`:** Copy `{ map, x, y }` coordinates
- **`L`:** Copy shareable link
- **`H`:** Toggle HUD
- **`Esc`:** Close search or open popovers

## Attribution
This is an unofficial, fan-made community visualization tool. All game data, map layouts, sprites, tilesets, animations, music, and sound effects under `data/` are sourced from [Adventure Land](https://adventure.land) and remain the property of Adventure Land and/or their respective original artists and licensors (including any third-party or open-source asset packs used by the game). No ownership is claimed over these assets.
