# Aircraft Symbols

Aircraft as small circles, on the radar and on the ground radar.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest) · [Manual in PDF](manual/Aircraft-Symbols-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Aircraft-Symbols/total?label=downloads)

![Aircraft Symbols](images/aircraft-symbols-ground.png)

## Install and use, in short

1. Download [`Aircraft-Symbols-Quick.exe`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope.
3. There is nothing to switch on: the aircraft already appear as circles.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Aircraft Symbols** shows the aircraft as a small circle. On the radar it replaces the symbols of TopSky, and on the ground radar it takes away the shape of the aircraft and leaves only the circle with the label.

### What it is for

- See the map under the aircraft.
- Know exactly where each aircraft is: it is the centre of the circle.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Aircraft-Symbols-Quick.exe`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Aircraft-Symbols-Setup.exe`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Aircraft-Symbols.zip`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols.zip) | Everything in a folder, with this manual and the licences. |
| [`TopSkySymbols.txt`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/TopSkySymbols.txt) | The symbols of the radar. |
| [`GRpluginSymbols.txt`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/GRpluginSymbols.txt) | The symbols of the ground radar. |
| [`GRpluginSettingsLocal-lines.txt`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/GRpluginSettingsLocal-lines.txt) | The lines that take away the shape of the aircraft on the ground radar. |

### The quick way

1. Close EuroScope.
2. Double-click **Aircraft-Symbols-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope.

> [!TIP]
> To take it out, open **Aircraft-Symbols-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way and by hand

1. Close EuroScope.
2. Open **Aircraft-Symbols-Setup.exe** and choose the folder of the package of your vACC. It keeps a copy of the existing files, with `.before` at the end of the name.
3. By hand: make a copy yourself and put **TopSkySymbols.txt** in the folder of TopSky and **GRpluginSymbols.txt** in the folder of Ground Radar. Paste the lines of the third file in `GRpluginSettingsLocal.txt`, at the top and at the bottom, as it says.
4. Open EuroScope.

### Removing

Open **Aircraft-Symbols-Quick.exe** again and answer **Yes**: the files go back to what they were.

## On the radar

### On the radar

![On the radar](images/aircraft-symbols-numbered.png)

| No. | What it is |
|---|---|
| **1** | The aircraft: a small circle. The line joins it to the label. |
| **2** | The points where it has been. |
| **3** | Where it is going. |

### On the ground radar

![On the ground radar](images/aircraft-symbols-ground-numbered.png)

| No. | What it is |
|---|---|
| **1** | Identified aircraft: the circle, with the callsign and the type. Departures are blue. |
| **2** | Arrivals have the colour of the arrivals. |

### All the symbols

![All the symbols](images/aircraft-symbols-set-numbered.png)

### What each symbol means

| What you see | Meaning |
|---|---|
| **NODAPS, DAPS** | Aircraft on the radar. |
| **NODAPS_DIV, DAPS_DIV** | The circle around it: the aircraft is not following its route. |
| **NODAPS_SPI, DAPS_SPI** | The pilot pressed IDENT. |
| **UNCONTROLLED** | Flight that nobody controls. |
| **COASTED** | The radar lost it: this is the last position. |
| **GND_SSR** | On the ground, aircraft with the transponder on. |
| **GND_PRIMARY** | On the ground, aircraft with the transponder off. |
| **GND_HISTORY** | On the ground, a point of the trail. |

## Step by step

### Using it

1. There is nothing to switch on: the aircraft already appear as circles.
2. On the ground radar, click the label as before. The aircraft is the circle.

### Changing a symbol

1. Open **TopSkySymbols.txt** in Notepad.
2. In `ARC:0:0:5:0:360`, the `5` is the radius, in points of the screen. A larger number makes the circle larger.
3. Save and open EuroScope.

## If something goes wrong

| Problem | What to do |
|---|---|
| The shape of the aircraft is still visible on the ground radar. | In the menu of Ground Radar, switch off **RAW VIDEO**. |
| Windows does not let you open the file. | Right-click the file > **Properties** > tick **Unblock** > **OK**. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Aircraft-Symbols/issues).

## Source code

The symbols are in [`src`](src). `Aircraft-Symbols.recipe` tells the installer which files to replace and which lines to add.

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
