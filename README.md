# PSI-5 Trading Company DX

* Human intro *

I've always had a facination for old DOS games, probably since i grew up with them. This game though is something I found out about just a couple of years ago. The only official avalible version is the PC version from Gog or steam, and its far inferior to the c64 version, both in graphics and sound, but also gameplay, with a lot of bugs indroduced when ported to PC. SO i wanted to make a refreshed version for the PC, inspired by the original. So this is that, apply the patch to your copy of PSI5 and it will create the enhanced version.

* All graphics are colorised, redrawn or modified by hand.
* Rest is done by Claude

* Here comes some AI summary *

An unofficial fan rebuild of **PSI-5 Trading Company**, the classic DOS space trading and combat game. You captain a cargo ship through pirate-infested space, pick one crew member for each of five departments (weapons, scanning, navigation, engineering, repair) and run the ship from their stations.

DX is meant to be a **better** game than the original, not a museum copy. It is built from the original game files, so it still plays like PSI-5, and it adds:

- **EGA graphics**, 16 colours, with redrawn colour art for the screens, flight window, instruments and crew portraits.
- **PCjr / Tandy 1000 graphics**, also 16 colours, with the same art.
- **Sound-chip music and effects** for the Tandy 1000 and PCjr, arranged from the Commodore 64 version. The PC speaker still works.
- **A fifth course, "Markus-3"**, taken from the Commodore 64 version.
- **Speed**: faster loading, snappier menus and command bars, and a flight window that keeps moving while you use a command bar.
- **Fixes and quality of life**: several combat bugs of the PC port fixed (reversed hit roll, evasion that helped the enemy, a second shot that could never hit and more), a screen flash when you are hit, messages that no longer stop the game, command bars that remember your last command, an "Exit to DOS" choice in the Quit menu, a Stats page in the personnel files and more.

This is **pre-release 1.0**. The full list of changes is in the release notes, and the combat details are in [docs/COMBAT-SYSTEMS.md](docs/COMBAT-SYSTEMS.md).

Info site (crew, enemies, ship, dashboard, maps): <https://obrem.github.io/psi5-dx/>

## You need your own copy of the game

This repository and its releases contain **no original game files**. You need PSI-5 Trading Company from **GOG** or **Steam**. The installers read your copy and build the game from it on your PC.

Status: tested with the GOG version. The **Steam version has not been tested yet**.

## Download

Get the installers from the [Releases](../../releases) page.

| File | For |
| --- | --- |
| `PSI5DX-Windows-Setup.exe` | Windows. Ready to play: the EGA version plus DOSBox Staging, already set up (sound-chip music on). Start it from the Start menu. |
| `PSI5DX-Hardware-Setup.exe` | Real hardware or your own emulator. Writes an `EGA\` folder, a `PCJR\` folder (PCjr and Tandy 1000) and `BOOTDISK\PSI5JR.IMG`, a boot floppy for the PCjr. |

## How installing works

1. The installer looks for your GOG or Steam copy of PSI-5 (you can browse to the folder if it is not found).
2. It checks your files and rebuilds the game from them into its own install folder.
3. Your original game folder is only read and **never changed**.

Both installers are **unsigned**, so Windows SmartScreen may warn about an unknown publisher. Choose "More info", then "Run anyway", if you want to go on. SHA-256 checksums are in `SHA256SUMS.txt` with each release.

## Credits and notice

- This is an **unofficial fan project**, not affiliated with or endorsed by the rights holders. *PSI-5 Trading Company* is (c) its rights holder.
- The sound-chip music and effects, and the **Markus-3** course, come from the **Commodore 64 version** of PSI-5 Trading Company.

## Third-party software

The Windows installer bundles **DOSBox Staging 0.83.0** (GPL-2.0-or-later, <https://www.dosbox-staging.org/>) unchanged, together with the libraries it ships with, some of them under the LGPL (GLib, libiconv, libintl, FluidSynth, libmt32emu), and the Microsoft Visual C++ runtime DLLs. The licence files are installed in the `dosbox` folder. The source code of DOSBox Staging and of the LGPL libraries is attached to each release; see `THIRD-PARTY-SOURCES.txt` there.
