# Corner Shop

The shelf of **Corner Shop**, the program that brings games, applications and
new versions to [Ninefold](#what-is-ninefold). Open Corner Shop on Ninefold 1.2
or later, and press Get or Update: there is nothing to do here by hand.

| | |
|---|---|
| `catalogue.txt` | the list that Corner Shop reads |
| `files/` | the applications (`.nfapp`), new versions of Ninefold, and pictures |
| `shelf.toml` | what the list says about each thing |
| `doom-source/` | the source code of Ninefold Doom |
| `licences/` | the licences of the fonts and of the word list in Ninefold |

By hand: put an `.nfapp` file on a USB disk and open it on Ninefold, or
put the update there and choose Software Update in the Indigo Menu.

## What is Ninefold?

A small operating system for the Raspberry Pi 400, in the manner of the
desktops of the late 1990s, written from scratch. It is not connected with
Apple. Copyright (c) 2026 Indigo Computers.

## Ninefold Doom

The engine is id Software's, by way of Chocolate Doom and doomgeneric, and
the program is under the GNU General Public License, version 2: its source
is in `doom-source/`, and in the package too. The games in it are from the
Freedoom project. Neither id Software nor Freedoom made or approved it.
To build it: `make -f apps/doom/build.mk` in that folder.
