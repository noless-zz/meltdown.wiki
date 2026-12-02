# Developer Guide

## Project structure

The project is written in statically typed GDScript for Godot 4; `game/` is the Godot project root.

| Directory | Responsibility |
| --- | --- |
| `game/core/` | Deterministic simulation: ships, weapons, robots, damage, alarm, and meltdown |
| `game/gen/` | Seeded mine generation and validation |
| `game/net/` | Networking, host/server, and replication |
| `game/view/` | Rendering, lighting, effects, and audio |
| `game/xr/` | Headset rig, controls, cockpit, and comfort |
| `game/meta/` | Profiles, progression, hub, and saves |
| `game/tests/` | Unit tests |
| `game/acceptance/` | Scripted acceptance suites and checks |

Core and generation are designed as headless, deterministic `RefCounted` code at a fixed 60 Hz. They must not depend on rendering, input devices, audio, wall-clock time, or unseeded randomness. Comfort is applied in the XR layer rather than changing simulation state. Clients provide input; the authoritative simulation decides state. Content such as weapons, robots, parts, and room modules is data-driven.

## Run and test locally

Install Godot 4.7 and open the `game/` project in the editor, or run the same headless unit-test commands used by CI:

```sh
godot --headless --path game --import
godot --headless --path game -s res://tests/run_tests.gd
```

The tests are `game/tests/test_*.gd` files; test methods return an empty string on success or a failure message. Changes to core, generation, networking, or meta code require unit tests. Acceptance suites exercise scripted sequences in addition to unit tests; device and simulator checks require their respective hardware or runtime.

## Build targets

`tools/build.sh` exports the same three debug targets used by CI:

```sh
tools/build.sh desktop
tools/build.sh server
tools/build.sh quest
```

Godot and matching export templates must be installed. Quest export additionally requires the Android SDK, JDK 17, a configured debug keystore, and the OpenXR Vendors plugin installed by `tools/fetch_vendors_plugin.sh`. Build outputs are placed under `build/`. Published artifacts are available on the [main-latest release](https://github.com/noless-zz/meltdown/releases/tag/main-latest).

## Development process

The [requirements](https://github.com/noless-zz/meltdown/blob/main/docs/requirements.md) are the specification and define the requirement IDs attached to development issues. Decisions are recorded in [docs/decisions](https://github.com/noless-zz/meltdown/tree/main/docs/decisions), and [devlogs](https://github.com/noless-zz/meltdown/tree/main/docs/devlog) record runs. The [issue tracker](https://github.com/noless-zz/meltdown/issues) is the backlog; playtest feedback is prioritised.

Changes go through issue branches and pull requests with CI and review rather than direct pushes to `main`. Milestone gates require both automated evidence and an owner headset session. The [project rules](https://github.com/noless-zz/meltdown/blob/main/CLAUDE.md) and [role routines](https://github.com/noless-zz/meltdown/tree/main/docs/routines) describe the full workflow.

New dependencies and assets must be recorded with source and licence in [docs/licences.md](https://github.com/noless-zz/meltdown/blob/main/docs/licences.md). No open-source licence has been selected for the repository itself; all rights are reserved unless otherwise stated.
