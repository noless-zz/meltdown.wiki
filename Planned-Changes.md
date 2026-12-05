# Planned changes: world and loot

This page describes changes to the game's world, the shape of a run, and what robots drop that are **planned or under discussion**. None of it is a promise: items marked *open* have not been decided, and anything here can change. For what the build does today, see [[Game Overview]] and [[Player Guide]].

*Status snapshot: 5 December 2026, from the issue tracker.*

## At a glance

| Change | State | Tracking |
| --- | --- | --- |
| The home base is a carrier ship that digs through the asteroid | Decided; being built in parts | [#1883](https://github.com/noless-zz/meltdown/issues/1883) |
| The mine's exit is the carrier's pressure iris | Decided; ready to build | [#1887](https://github.com/noless-zz/meltdown/issues/1887) |
| Runs grow longer from run to run | Decided; ready to build; curve and cap still being tested | [#1889](https://github.com/noless-zz/meltdown/issues/1889) |
| The home base as a lived-in room | In progress | [#1757](https://github.com/noless-zz/meltdown/issues/1757) |
| What ends a dig, and drill upgrades | Open | [#1883](https://github.com/noless-zz/meltdown/issues/1883) |
| What the core at the end of a mine is | Open | [#1883](https://github.com/noless-zz/meltdown/issues/1883) |
| Random loot: elements, makers and traits | Proposed; timing and scope not decided; nothing built | [#1886](https://github.com/noless-zz/meltdown/issues/1886) |

## The world: one carrier, digging down

Until now the game had a home base, a mine, and a green exit marker, with nothing tying them together. The planned story closes that gap.

### The carrier

The home base is a **carrier**: a boring ship that sits in an asteroid's mineshaft and digs its way down. The room you stand in between flights, with its stations and your ship on its cradle, is inside that carrier.

A run is **one dig**. The carrier stops at a section of the mine, you fly out, and when you are back aboard it grinds down to the next section you chose. That is why you leave and return through the same door, yet end up deeper each time.

### The pressure iris

The carrier's hangar door is a **pressure iris**, a ring of overlapping blades. It opens for launch. You fly out into the mine section, rescue miners, fight the robots, destroy the core, and race back. The iris closes behind your ship and holds the meltdown out.

In the mine, the iris stands where the green exit ring is today, and the ring stays as its rim, so the exit still reads as the green circle on the wall and on the map. This part changes only what you see: where the exit is and how escaping works stay the same.

### Runs that grow

Today a run is three to five mine sections, chosen at random. The plan:

- **Your first dig is three sections.**
- **Each dig you finish lets the next one go deeper.** How fast is set by a growth curve with a cap, both kept in a data file so they can be tuned.
- **Losing your ship does not shorten the next dig.**
- **Long digs can be split.** The existing suspend between sections stays, so a deep dig can be spread over several sittings.

Three curves are prepared for testing: one more section every dig, one more every second dig, and doubling. Building starts with "one more every dig" and a cap of eight. *Which curve and cap the game keeps is open.*

### The home base as a room

Work already under way turns the base from a set of screens into a place:

- **Rescued miners are people in the room**, with a tavern for larger crews, instead of a number on a screen.
- **The Logbook is a large billboard on the wall.**
- **The Workbench is a bench**, and fitting is done on the ship itself.
- **Launch, Resume and the choice of first mine are on the hangar exit door.**
- **You can move around the floor** on comfort presets 2 to 4; preset 1 keeps anchored hops between stations.

With the carrier decided, that hangar door is the iris, and the room is the carrier's deck.

### Still open in the world

These have been raised and are not decided. Nothing is built for them yet.

- **What ends a dig.** One idea: the carrier reaches a limit (a dead end, the far side of the asteroid, or its centre) and needs drill upgrades to go further, which would also unlock new kinds of mine section.
- **What the core is.** Today the target at the end of a section is a reactor. Ideas under discussion: a compute core defended by a robot intelligence, and end rooms that vary between power, compute and cooling. Until that is decided, "reactor" stays.

## Loot: what robots drop

### Today

Weapons and ship parts are fixed: every copy of a weapon behaves the same. Robots drop salvage (weapons to slot during the run) and components (materials banked when you escape a section). Crafting and fitting happen at the base from banked components. Salvaged weapons are lost when the run ends.

### Proposed: random loot

The proposal adds the randomness of a looter game on top of the weapons and parts that exist today. **It is a proposal: when it would be built, and how much of it, has not been decided.**

What was asked for:

1. **Elements on materials.** Four to six elements, carried by the components a weapon or part is built from, each with its own effect.
2. **Makers on parts.** Three to five manufacturers; a dropped part's maker gives it its own kind of random effect.
3. **Random modifiers on weapons.** The same weapons as today, made individual by rolled numbers such as fire rate, shot size and damage.
4. **Traits on ship parts**, rolled the same way.
5. **Whole guns dropped by enemy ships** carry these traits too.
6. **A pop-up in the cockpit** when you fly close to a drop: it shows the drop's extra attributes and compares it with what you have fitted.
7. **A hold you can manage in the mine:** look at what you carry, compare, and drop items.
8. **Crafting at the base only**, combining materials and parts into weapons with their modifiers.
9. **Rolled items survive only if you escape the section**, the same rule components follow today.

Points 7, 8 and 9 were confirmed as the intended rules if the system is built.

Not decided:

- **When.** Options on the table: alongside the current look-and-sound milestone, after it and before co-op, or in the later content-and-balance milestone.
- **The first slice.** One suggestion is to start small: rolled modifiers on dropped primary weapons plus the cockpit pop-up, with nothing kept after the run.
- **The lists.** Which elements and makers exist, and what each does. All names will be original.
- **The numbers.** Which values a trait may change, and by how much.
- **The hold.** How big it is, and what happens to it when the ship is lost.
- **How rolled items sit beside permanent upgrades** and the tech tree.

Keeping rolled drops after an escape, a hold in the mine, and elements on components all go beyond the current requirements, so they need a requirements change before they can be built.

## Where to follow this

- World and run shape: [#1883](https://github.com/noless-zz/meltdown/issues/1883), with parts [#1887](https://github.com/noless-zz/meltdown/issues/1887) (iris) and [#1889](https://github.com/noless-zz/meltdown/issues/1889) (growing runs).
- Home base room: [#1757](https://github.com/noless-zz/meltdown/issues/1757).
- Random loot: [#1886](https://github.com/noless-zz/meltdown/issues/1886).
- The specification these must agree with: [requirements](https://github.com/noless-zz/meltdown/blob/main/docs/requirements.md).
