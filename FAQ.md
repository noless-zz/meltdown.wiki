# FAQ

## Is Meltdown released?

No. The project is in active development and has no public launch date or store release. The [main-latest release](https://github.com/noless-zz/meltdown/releases/tag/main-latest) contains debug/pre-release builds for evaluation; they are not supported consumer releases.

## What hardware is targeted?

Meta Quest 3 is the primary target. Quest 3S support is planned at reduced resolution. A desktop build is used for development, bots, and tests. Linux server builds are available for development, but that does not mean co-op is complete.

## Can I play co-op now?

Co-op for one to four players is part of the first-release design. The roadmap places co-op after the current look/sound/performance milestone. Check the issue tracker for current implementation status.

## Does it have a final title?

`meltdown` is the project codename. The public display title is not final; store use is subject to title and trademark checks.

## How can I follow progress or report an issue?

Follow the [GitHub issue tracker](https://github.com/noless-zz/meltdown/issues). Use a new issue for a clear, reproducible bug report; headset playtest feedback is especially useful when it includes the device, build, comfort preset, and steps to reproduce.

## The Quest install or update failed. What should I check?

Confirm that the headset is in developer mode, USB debugging is enabled and approved, and `adb devices` lists it as `device`. Try the installation steps in the [[Player Guide]]. An app signed with a different key cannot be updated in place; uninstalling it removes its saved data. Development builds are not store releases and may contain bugs.

## Can I redistribute or reuse the code and assets?

No open-source licence has been chosen. All rights are reserved by the author unless a file or release says otherwise. Do not assume that code, assets, builds, or designs may be redistributed or reused.
