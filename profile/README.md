# Dutchman CAD

Open tools for people who design with CAD and don't want their work locked inside one program.

[![Discord](https://img.shields.io/badge/Discord-Dutchman%20CAD-5865F2?logo=discord&logoColor=white)](https://discord.gg/yTcseBEdeu)

<!-- glance:start -->
## At a glance

- **Dutchman Convert:** v0.5.0 · converts Fusion, Inventor, FreeCAD, SolidWorks, Onshape, Creo, NX, Solid Edge, Alibre Design, OpenSCAD, CATIA, Rhino, ACIS, Creo View, and STEP to SolidCraft · circuit boards from Altium and KiCad 9/10 · Dutchman Sync keeps converted designs up to date · whole projects from a folder or ZIP · `dutchman doctor` checks a folder for problems · Windows installer that updates itself, no terminal windows · ask your AI about a converted file · DM Dutchy a file that fails
- **Install:** Mac: `brew install --cask dutchman-cad/tap/dutchman-convert` (app), `brew install dutchman-cad/tap/dutchman` (command line), or the universal DMG and command-line archive · Windows: the installer (MSI), Scoop (dutchman-cad bucket) or the portable ZIP · Linux: x64 and ARM64 archives and AppImages; Arch x64 package (newest: v0.5.0) · SolidCraft plugin: from the SolidCraft Workshop or the plugin ZIP · FreeCAD add-on: <https://github.com/dutchman-cad/freecad-addon> · every download: <https://github.com/dutchman-cad/dutchman/releases/latest>
- **Send us a file:** a CAD file that won't convert, in any format? DM Dutchy on the Discord (drag it in, plus its STEP export if you have one) and choose Send privately · bigger than 10 MB: /upload (your own permanent private link by DM; files up to 500 MB; /upload new replaces it) · or paste a OneDrive, Google Drive, Dropbox, or WeTransfer link in the DM · the desktop app's failure card opens this DM for you and gets you a one-time private link if the file is too big · every DM to Dutchy gets a reply and reaches a person
- **Try it in a browser:** <https://dutchman-cad.github.io/demo/> · converted designs in SolidCraft's web app, including two complete 3D printers
- **Self-host:** `docker pull ghcr.io/dutchman-cad/dutchman` · the browser converter and a watched folder on your own server or NAS (amd64 and arm64) · SolidCraft and Dutchman on one address: <https://github.com/dutchman-cad/dutchman/tree/main/examples/compose> · <https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md>
- **Pilot:** v0.1.0-beta.9 · helps small local AI models drive SolidCraft and SolidCraft 98 · better on everyday requests that were not written with its recipes in mind · type /report in the Assistant to report a problem
- **Fixtures:** small, known CAD test files made from short recipes, for Fusion, Inventor, SolidWorks, Creo, CATIA, NX, Solid Edge, Alibre Design and Onshape · we build the FreeCAD and Onshape sets ourselves; volunteers run the other programs with live builders (Fusion, Inventor, SolidWorks, Solid Edge, Alibre Design; Creo, NX and CATIA builders still growing) · type /volunteer to help
- **SolidCraft 98:** v1.2 · news in #solidcraft98-updates
- **Discord invite:** <https://discord.gg/yTcseBEdeu>
<!-- glance:end -->

Dutchman CAD is a home for open CAD tools: moving designs between programs, testing that they come through right, and helping more people and tools work with them. Much of it is built around [SolidCraft](https://github.com/tangency-labs/solidcraft), the open-source parametric CAD app, but not all of it, and none of it needs to live inside one app.

## Projects

| Project | What it does | Status |
|---|---|---|
| [**Dutchman Convert**](https://github.com/dutchman-cad/dutchman) | Converts native CAD designs (Fusion, Inventor, SolidWorks parts, FreeCAD, CATIA, Rhino, ACIS, Creo View, and STEP) into SolidCraft designs, keeping feature history, sketches, assemblies, and joints where it can. Also writes FreeCAD documents. | Early development; desktop app and command line for Windows, macOS, and Linux |
| [**Dutchman Electronics**](https://github.com/dutchman-cad/dutchman-electronics) | Brings PCB designs from electronics CAD into SolidCraft: the board, every component's 3D model, and the copper and silkscreen, placed as an assembly. Altium first, then tscircuit, then KiCad; Fusion Electronics is TBD. | Early development; the Altium reader is in progress |
| [**Fixtures**](https://dutchman-cad.github.io/fixtures/) | Small, known test files made by volunteers in the real CAD programs, from short recipes, so the readers behind Dutchman Convert can be checked against ground truth. | Collecting; volunteers welcome |
| [**Pilot**](https://github.com/dutchman-cad/pilot) | Helps small local language models drive SolidCraft from outside the app, through SolidCraft's Assistant or any MCP client. Runs as `dutchman pilot`, or on its own. | Early beta; command line for Windows, macOS, and Linux |

## Install

- **Homebrew** (macOS, Linux): `brew install dutchman-cad/tap/dutchman` for Dutchman Convert (with `dutchman pilot`), `brew install dutchman-cad/tap/dutchman-pilot` for Pilot alone.
- **Scoop** (Windows): `scoop bucket add dutchman-cad https://github.com/dutchman-cad/scoop-bucket`, then `scoop install dutchman-cad/dutchman` or `dutchman-cad/dutchman-pilot`.
- **Docker** (self-host, amd64 and arm64): `docker pull ghcr.io/dutchman-cad/dutchman` runs Dutchman Convert's browser converter or a watched folder on your own server or NAS ([Docker guide](https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md)).
- **Download**: each project's releases page has the desktop app and command-line archives.

## Principles

- **Clean room.** Formats are worked out from files people are entitled to use and from public information, never from vendor SDKs, decompiled programs, or confidential material.
- **Your files stay yours.** Nothing is uploaded unless you choose to share it, and reports never need your file names or paths.
- **Honest output.** Every conversion lists what it could not carry across.

## Get involved

- Try [Dutchman Convert](https://github.com/dutchman-cad/dutchman#download) on your own designs, and [report anything that doesn't convert](https://github.com/dutchman-cad/dutchman/issues/new/choose).
- Make a few [fixture files](https://dutchman-cad.github.io/fixtures/) in the CAD program you use.
- Ask questions, share what you converted, and meet the people building these tools on the [Dutchman CAD Discord](https://discord.gg/yTcseBEdeu).
