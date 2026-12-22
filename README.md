# GTA X Pokemon

**An open-world action game built in Unreal Engine 5.9 with C++.**

> **Showcase repository.** This repo describes the project for recruiters and reviewers. The full source code, Blueprints, and 3D assets are private and are not included here.

## Overview

GTA X Pokemon is an in-development open-world game that pairs open-world driving and flying (cars, helicopters, jets, and spaceships) with creature collecting and real-time combat. The player explores an open-world map, picks a hero in a character locker, captures creatures by throwing capture orbs, rides flying mounts, and drives or flies a range of vehicles.

The game is developed as an Unreal Engine 5.9 C++ project (internal project name: *GameStarter*) with assets built in Blender and generated with Tripo3D.

## Tech stack

| Area | Technology |
|---|---|
| Engine | Unreal Engine 5.9 |
| Gameplay code | C++ (Unreal modules), Unreal Python for editor automation |
| Input | Enhanced Input |
| Abilities / combat | Gameplay Ability System (GAS) |
| UI | CommonUI, UMG |
| VFX | Niagara |
| Destruction | Chaos Geometry Collections |
| Vehicles | Chaos Vehicles module, custom C++ vehicle physics |
| Rendering (Mac) | Lumen (software), Virtual Shadow Maps, Nanite, TSR, Metal |
| Asset pipeline | Blender 5.3, FBX/GLB export, Tripo3D model generation |

## Architecture and pipeline

The project uses a staged, mostly headless pipeline so assets and code are verified before the interactive editor is opened:

```
Blender 5.3 / Tripo3D          Unreal Engine 5.9 (headless)        C++ gameplay            Verification
mesh, rig, animation     ->    batch import + material/rig   ->   gameplay systems   ->   headless PIE +
export + re-import check       verification                       + UI in C++             screenshot review
```

Content is organized by category under `Content/GameStarter/` (Creatures, HeroSkins, CaptureOrbs, Vehicles, Environment, Maps), mirroring the Blender source folders.

## Key engineering highlights

- **Character locker UI (CommonUI):** A tabbed locker (Outfit, Styles, Upgrades, Capture Orbs, Mounts, Emotes) with a 6-column tile view, rarity-coded cards, search and sort/filter, favorites saved to a save game, and an always-animated hero preview that can be rotated.
- **Creature capture system:** Throwable capture orbs in six tiers, a ballistic arc preview, catch chance based on creature health, status, orb tier, and approach angle, a three-shake capture sequence, and a roster of caught creatures stored in the save game.
- **Creatures and AI:** Data-asset driven creatures (name, element, base stats, abilities, mesh and animations) with StateTree-based AI and world-partition-friendly spawners.
- **Real-time combat (GAS):** Health, stamina, poise, and power attributes, input-tag-bound abilities, dodge rolls, stagger, and hit reactions.
- **Flying mounts:** Mount and dismount on a rider seat, a banking flight model (glide, wing flap, dive, land) with stamina, and rider animation layers.
- **Vehicle framework:** A shared vehicle base with enter/exit interaction and loadouts, then:
  - **Cars:** four-wheel line-trace suspension, tire friction, and Ackermann steering.
  - **Helicopters:** collective, cyclic, and pedal controls with rotors that only rotate about their local axis.
  - **Jets:** thrust and afterburner, control surfaces, stall, and lift/drag.
  - **Spaceships:** 6-DOF thrusters with a flight-assist toggle.
  - **Cockpit gauges:** UMG instrument clusters rendered to a texture and shown on dashboard materials.
- **Rigged vehicles:** Ground vehicles rigged in Blender with spinning wheels and steering, imported as skeletal meshes with Physics Assets.
- **Hero animation:** Six hero rigs with motion-capture locomotion, spine weight fixes, and phase-aligned upper-body arm swing on run cycles.
- **3D inventory:** A spatial inventory hub with a 3D capture-orb preview and a 3D holographic map diorama.
- **Open world:** A landscape open-world map with volumetric clouds, real-time sky lighting, a weather manager, and destructible props.
- **Distribution plan (blueprint only):** A written plan for macOS and Windows downloads plus optional browser Play Live via Pixel Streaming. It has not been provisioned.

## Current status

In active development. As of December 21, 2026, the open-world map, hero locomotion, starter creature spawns, the stealth jet on the runway, and the inventory menu were verified in headless play-in-editor screenshot passes.

## Source code

The full source code, Blueprints, maps, and assets are kept private. A walkthrough or technical deep dive can be shared on request.

---
*GTA and Pokemon are trademarks of their respective owners. GTA X Pokemon is an independent personal project and is not affiliated with or endorsed by Rockstar Games, Nintendo, Game Freak, or The Pokemon Company.*
