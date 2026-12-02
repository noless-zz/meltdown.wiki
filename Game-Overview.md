# Game Overview

## The premise

Meltdown is a roguelike flight game built around one dangerous decision: how much of a mine to explore before starting the escape. Each run is designed to last about 20–30 minutes and to end with either a successful escape or the loss of the ship.

## A run

1. **Descend.** Fly through a three-dimensional mine assembled from authored rooms and tunnels using a run seed. Between levels, choose a shaft with a different risk and reward.
2. **Explore and fight.** Search side tunnels, battle robots, collect salvage and components, and rescue trapped miners. Optional exploration can improve the rewards but makes the return route longer.
3. **Destroy the reactor.** This starts a visible meltdown timer. The mine changes as it fails: passages can be blocked or opened, while hazards such as fire and debris make the return trip more dangerous.
4. **Escape.** Find your way back to the level entrance before time runs out. The design requires a viable route to remain. Escaping banks that level's components; salvage not banked before losing the ship is lost.
5. **Go deeper.** A full run is planned as a chain of three to five levels. Salvage, rescued crew, and crafted upgrades feed into longer-term progression.

![The cockpit facing a passage inside a generated mine](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/mine-desktop.png)

*A generated mine viewed from the cockpit in the development desktop build.*

## Flight and combat

The ship moves freely in six degrees of freedom: forward/back, strafe, lift, pitch, yaw, and roll. Flight is intended to have light inertia and no gravity. An afterburner uses a recharging energy pool. Shields recharge from energy, while hull damage persists for the run unless repaired.

Ships have two primary and two secondary weapon slots, plus separate utility slots. The target release scope includes at least 12 robot types and 30 data-driven parts. Robots drop equipment and components; weapons, parts, robots, and mine modules are authored as data rather than hard-coded branches.

## Progression

Components bank when a level is escaped. At the hub, players can craft permanent upgrades for weapons, shields, hull, engines, and utility slots, then fit them before the next run. Rescued miners can join the crew and provide lasting benefits. Progression should broaden choices without making the early game trivial.

![Workbench upgrade tree and component requirements in the home base](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/workbench-desktop.png)

*The Workbench shows upgrade choices and their component requirements.*

## Comfort and accessibility

The design includes four individually adjustable comfort presets, from anchored and strongly comfort-filtered to unrestricted. Seated play is the default; standing play is also a target. Comfort settings affect how motion is shown, not the simulation's speed, damage, or timers. No challenge should require manual roll or fast rotation.

## Co-op and platforms

The first-release design targets solo play and online co-op for one to four players. A shared authoritative simulation is planned for a headset host or a headless Linux server. Co-op features are not represented as complete merely because development server builds are available.

Quest 3 is the primary target. Quest 3S support is a lower-resolution target; a desktop build supports development, bots, and tests. The project uses Godot 4, GDScript, and OpenXR.

## Technical direction

The architecture separates a deterministic simulation core, seeded mine generation, networking, visual/audio presentation, XR comfort, and profile/progression systems. The simulation is designed to run at a fixed 60 Hz without a display or headset and to produce the same result from the same seed and inputs.

Performance goals include 90 Hz by default, a 72 Hz fallback, and an optional 120 Hz mode for the unrestricted comfort preset. Quest 3 has an 11.1 ms frame budget at 90 Hz. These are project targets, not a claim that every current build already meets them.
