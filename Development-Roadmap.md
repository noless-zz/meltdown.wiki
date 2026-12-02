# Development Roadmap

**Status snapshot: 2 December 2026.** Milestones describe intended scope, not delivery dates. The project does not have a public launch date. Human headset gates are closed only by the owner after a headset session.

## Current status

Work is focused on **M6: Look, sound, speed**. Its gate, [G6 issue #1304](https://github.com/noless-zz/meltdown/issues/1304), remains open. M6 is revisiting the whole presentation of the game—ship, cockpit, robots, weapons, pickups, miners, mine, menus, audio, performance—and turning the hub into a 3D room with task stations.

The current status issue is [#1](https://github.com/noless-zz/meltdown/issues/1). As of its latest update, gates G0–G4 are closed; M1 has one remaining triage follow-up, and M5 (co-op) waits until G6 is closed.

## Milestones

| Milestone | Scope | Status |
| --- | --- | --- |
| **M0 — Pipeline** | Repository, CI for target builds, scheduled development roles, first APK | Closed |
| **M1 — Flight and comfort** | Flight model, control schemes, cockpit, four comfort presets, test tunnel, device benchmark | Gate G1 closed; one triage follow-up remains |
| **M2 — Combat** | Weapons, shields, damage, robots, salvage, network smoke test | Closed |
| **M3 — Mine and escape** | Mine modules and generator, validators, reactor, meltdown, map | Closed |
| **M4 — Roguelike layer** | Multi-level runs, shafts, parts, components, crafting, miners, crew, hub, profiles, save/resume | Closed |
| **M6 — Look, sound, speed** | Whole-game visual and audio pass, optimisation, developer skins, 3D hub room | **Active; G6 open** |
| **M5 — Co-op** | Room codes, headset host/server modes, prediction, voice, pods, rejoin | Planned after M6/G6 |
| **M7 — Content and balance** | Remaining mine themes, robot variety, bosses, onboarding, alarm tuning | Later |
| **M8 — Release candidate** | Stability, settings, accessibility, and household installation/play checks | Later |
| **M9 — Publishing** | Store checks and optional hosted-server/platform features | Later; beyond the first-release scope |

M6 is deliberately worked before M5 so that game feel and comfort can be tested before networking work. Milestone numbers are retained even though work order is M0–M4, M6, M5, M7, M8, M9.

## First-release goals and later possibilities

The first-release target is a solo and one-to-four-player co-op game on Quest 3, with a roguelike progression loop and four comfort presets. The planned content target includes at least four mine themes, 12 robot types, and 30 parts. These are goals, not a statement that all content is currently present.

The M9 wishlist includes hosted servers in multiple regions, larger eight-player runs, platform invites, and public matchmaking. Those are optional later possibilities, not first-release promises.

## How progress is checked

Development uses automated unit tests, deterministic replay checks, mine-generation validators, bots, multiplayer soak tests, performance checks, and headset playtests. Milestone gates combine automated evidence with human evaluation; passing automated checks alone does not close a gate.

For task-level progress, see the [issue tracker](https://github.com/noless-zz/meltdown/issues), the [requirements and milestone gates](https://github.com/noless-zz/meltdown/blob/main/docs/requirements.md), and the [main-latest development builds](https://github.com/noless-zz/meltdown/releases/tag/main-latest).
