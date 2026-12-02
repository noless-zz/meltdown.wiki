# Player Guide

> **Development build:** this is a guide to the current thumbstick layout and intended gameplay, not a promise that every described system is finished. Cockpit labels and the controls selected in your build take precedence. The debug build may change or fail.

## Before you fly

- Quest 3 is the primary target. The desktop build is for development and testing.
- Seated play is the default. Start with a comfort setting that feels manageable, and stop if you feel unwell.
- Use the cockpit control labels to confirm the active bindings. The thumbsticks scheme is the default. Left-handed mode swaps the flight/action bindings; pitch inversion is also available.
- The project plans remappable controls, but the current build may not expose remapping yet.

## Install a development build

Download `meltdown-quest-debug.apk` from the [main-latest release](https://github.com/noless-zz/meltdown/releases/tag/main-latest). Installing a debug APK requires a headset configured for developer mode, a computer with Android Debug Bridge (`adb`), and USB debugging approved in the headset. Connect the headset, confirm `adb devices` lists it as `device`, then run:

```sh
adb install -r meltdown-quest-debug.apk
```

An existing app signed with a different key may prevent an update. Uninstalling the old app removes its saved data, so back up anything important first. This build is for testing and may change or lose progress.

The same release contains a Linux desktop executable. On Linux, download it, make it executable with `chmod +x meltdown-desktop.x86_64`, and run `./meltdown-desktop.x86_64`.

## Home base

![Home base with the ship and the crew, logbook, workbench, fitting, resume, and launch stations](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/home-base-desktop.png)

*Development desktop capture: the six home-base stations surround the ship.*

Choose a station with the right stick or point at it, then confirm. The **Workbench** is for crafting upgrades with banked components; **Fitting** is where you equip available items. **Crew** shows rescued crew, **Logbook** shows run statistics, **Resume** continues a suspended run when available, and **Launch** starts a run.

![The workbench showing an upgrade and its component costs](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/workbench-desktop.png)

*Workbench: select an upgrade to see what it requires. A new profile may not yet have the components needed.*

![The fitting station showing ship slots and a selected primary weapon](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/fitting-desktop.png)

*Fitting: select a ship slot, then choose an available item for it.*

## Default thumbstick controls

| Control | Action |
| --- | --- |
| Left stick left/right | Strafe left/right |
| Left stick away/toward you | Fly forward/back |
| Right stick left/right | Yaw left/right |
| Right stick away/toward you | Pitch nose up/down |
| Left and right grip | Roll |
| Right upper/lower face button | Lift up/down |
| Left lower face button | Hold for afterburner |
| Right trigger | Fire primary weapons |
| Left trigger | Fire secondary weapon |
| Right stick click | Slot the held part |
| Left stick click | Show the map |
| Menu button tap | Open the menu |
| Left menu button hold for one second | Reset the ship to the level start (unavailable during the meltdown countdown) |

The default layout can differ if a development build has changed its bindings. The in-game labels are the reliable reference.

## Desktop development controls

In the flat build, use **W/S** to move forward/back, **A/D** to strafe, **R/F** to lift, arrow keys to turn, **Q/E** to roll, and **Shift** to boost. **Space** fires primaries, **C** fires secondaries, **G** slots a held part, and **Enter** confirms menu choices. Hold **Backspace** to reset to the level start when reset is allowed.

## Flight basics

![Cockpit view inside a generated mine with weapon slots and the hull, shield, and energy displays](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/mine-desktop.png)

*The cockpit display shows primary/secondary slots and hull, shield, and energy indicators. This is a desktop capture, not a headset view.*

The ship can move in six directions of rotation/translation. Push the left stick for forward or sideways thrust; use the right stick to point the nose. Grips control roll, and the lift buttons move the ship vertically. There is no gravity in the design, but the ship has light inertia, so ease off the controls when you want to settle.

Afterburner gives a burst of forward thrust while held and draws from a recharging energy pool. Energy also supports shield recharge and weapons. Hull damage is more serious: it lasts for the current run unless you find a repair.

## Run basics

1. Choose a shaft and enter the next mine level.
2. Explore, fight robots, and fly through salvage and component drops to collect them. A side route can improve your rewards but adds distance to the escape.
3. Rescue miners when you find them; they count only if you escape with them.
4. Destroy the reactor when you are ready. The meltdown timer starts, and the mine changes as you race back to the entrance.
5. Escape before the timer expires. Components from that level are then banked. If the ship is lost, unbanked salvage is lost, but previously banked components and permanent progression are kept.

## Comfort

The design provides four comfort presets, from snap/anchored movement with a strong vignette to fully unrestricted movement. The two middle presets progressively allow smoother, faster movement. Every setting is intended to be individually adjustable, and comfort settings should affect presentation rather than combat balance. Availability of individual settings may vary in a development build.

## About these screenshots

These are real captures from the Linux desktop build at commit `dbc5033a` (2 December 2026), using a software OpenGL renderer. Mine image: generated seed `12345`; station images: a new profile. They illustrate a work in progress, not the final Quest headset appearance, and interfaces may have changed since capture.
