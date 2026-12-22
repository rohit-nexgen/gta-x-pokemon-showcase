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

## Development progress

Since December 21, 2026, development has followed a six-layer production workflow. Each layer moves through four gated stages: offline Blender asset work, headless Unreal import and setup, C++ gameplay wiring, and headless Metal play-in-editor (PIE) verification. A layer is only locked after its telemetry checks pass **and** a hard visual gate confirms the screenshots look right.

| Layer | Scope | Status |
|---|---|---|
| **1. Core character feel and camera** | Locomotion for all 6 heroes (idle, walk, run, sprint, jump, land), controller feel, and third-person, over-shoulder, and first-person camera transitions | **Locked**, December 21, 2026, 9:45 PM ET |
| **2. Combat and fighting animations** | Melee combos, dodge/dash cancels, hit reactions, hit-stop and VFX, and GAS superpower abilities with montage blending | **Locked**, December 22, 2026, 2:00 AM ET |
| **3. Creature capture, companions, and wild AI** | Capture-orb throws and notifies, wild creature patrol/flee/aggro AI, proximity-only 3D stat popups, and companion assist | **Locked**, December 22, 2026, 3:13 AM ET |
| **4. Vehicles, flying mounts, and Falcon 9 polish** | Stealth Jet landing gear, wheels, flaps, and thruster flames; grounded cars and helicopters; bird mounts with rider animations; Falcon 9 launch loop | **Locked**, December 22, 2026, 5:05 AM ET |
| **5. Locker Room, per-character saves, and 3D spatial UI** | Boot-to-Locker-Room flow with visible hero stats, isolated per-character save files, 5-slot corner HUD inventory, slow-motion tactical menus, and 3D hub and map diorama polish | **In progress**, one visual fix remaining |
| **6. World density, weather, destructibles, and performance** | Forest points of interest and biomes, dynamic weather, destructible props, audio/SFX, and macOS frame-rate polish | Planned |

### Layer highlights

- **Layer 1:** All 6 heroes load their own mesh and animation setup with all locomotion clips resolved. Sprint runs with a forward lean and full arm swing, jumps and landings are clean, footstep, takeoff, and land animation notifies fire in PIE, and the full camera cycle works, including a first-person view with the head hidden and no clipping.
- **Layer 2:** A 3-hit combo, dodge dash cancel with invulnerability frames, automatic hit-stop, hit reactions, and an upper-body power cast while sprinting. After Rohit spotted hip-to-hand mesh tearing on combat poses, all 6 hero skins were re-skinned in Blender and re-imported with zero tearing. Placeholder sphere effects were replaced with real Niagara elemental hand-burst VFX, one per hero.
- **Layer 3:** The full capture chain (throw, impact, pull, wobble, captured) across all capture-orb tiers, with real Niagara capture VFX and no placeholder orbs. Wild creatures show proximity tags only when nearby, and companions can be released, follow, and be recalled.
- **Layer 4:** Stealth Jet takeoff with twin Niagara afterburner plumes, a ground car driving with Niagara exhaust boost flames, a helicopter hover with Niagara rotor-wash dust, a GlowOwl bird mount flying with the hero seated cleanly on its back and a wing trail, and a Falcon 9 liftoff with a Niagara launch plume and pad smoke instead of placeholder cones.

## Current status

In active development. As of December 22, 2026, Layers 1 through 4 are locked.

**Layer 5 is in progress.** Per-character save isolation is fixed, so each hero's creature roster is stored in its own save slot and no longer leaks between heroes. Three new Spatial UI Niagara accents are wired in: a locker pedestal aura, a hologram scan ring, and diorama beacon pulses. The final Layer 5 Metal PIE run passed all 26 of 26 telemetry checks with no engine log errors, and two UI fixes landed: a stray "CAPTURE CONFIRMED" toast from the save-isolation test was removed, and the compact HP bar was moved below the 5-slot hotbar. Five of the six visual-gate panels pass. The lock is on hold for one VFX issue: the diorama beacon pulse currently drips downward below the holographic map table instead of pulsing upward above the diorama. Once that is fixed and Panel 6 is re-verified, Layer 5 can be locked, followed by Layer 6.

## Source code

The full source code, Blueprints, maps, and assets are kept private. A walkthrough or technical deep dive can be shared on request.

---
*GTA and Pokemon are trademarks of their respective owners. GTA X Pokemon is an independent personal project and is not affiliated with or endorsed by Rockstar Games, Nintendo, Game Freak, or The Pokemon Company.*
