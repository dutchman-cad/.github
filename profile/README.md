# Dutchman CAD

Open tools for people who design with CAD and don't want their work locked inside one program.

[![Discord](https://img.shields.io/badge/Discord-Dutchman%20CAD-5865F2?logo=discord&logoColor=white)](https://discord.gg/yTcseBEdeu)

<!-- glance:start -->
## At a glance

- **Dutchman Convert:** v0.5.1 · converts to SolidCraft .sc: Fusion .f3d/.f3z, Inventor .ipt/.iam, SolidWorks .sldprt/.sldasm, FreeCAD .FCStd, Onshape bundles, Creo .prt, NX .prt, Solid Edge .par/.psm/.asm, Alibre Design .AD_PRT/.AD_SMP, OpenSCAD .scad, CATIA .CATPart, Rhino .3dm, ACIS .sat/.sab, Creo View .pvz and STEP · IGES: import it in SolidCraft directly · experimental: FreeCAD rebuild macros (.FCMacro) · circuit boards from Altium, KiCad 9/10, tscircuit (.tsx needs the tscircuit CLI) and recognized Gerber ZIPs; Convert bundles Electronics 0.2.0-rc.3, and Electronics v0.3.1 (Settings › Updates, or <https://github.com/dutchman-cad/dutchman-electronics/releases/tag/v0.3.1>) adds Eagle and Fusion Electronics XML boards (.brd) and IPC-2581 rev C (.xml) · FreeCAD TechDraw to SolidCraft drawings or DXF · Fusion tool libraries to CamCraft .camtools · every format and its limits: <https://github.com/dutchman-cad/dutchman/blob/v0.5.1/docs/formats.md> · Onshape: CAD Lifeboat (no API keys) or your own API key; downloaded bundles convert offline · Fusion: Export from Fusion in the app, or public Fusion and Google Drive share links · targets SolidCraft 0.52 by default; 0.53, 0.54 and 0.55 supported · Dutchman Sync keeps converted designs up to date · whole projects from a folder or ZIP
- **Install:** Mac: `brew install --cask dutchman-cad/tap/dutchman-convert` (app), `brew install dutchman-cad/tap/dutchman` (command line), or the universal DMG and command-line archive · Windows: the installer (MSI), Scoop (dutchman-cad bucket) or the portable ZIP · Linux: x64 and ARM64 archives and AppImages, an Arch x64 package, or Homebrew · Nightly build: <https://github.com/dutchman-cad/dutchman/releases/tag/nightly> · From source (command line only): <https://github.com/dutchman-cad/dutchman/blob/main/docs/install.md#from-source> · SolidCraft plugin (needs SolidCraft 0.52+): from the SolidCraft Workshop or the latest plugin ZIP, <https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-plugin.zip> · FreeCAD add-on: <https://github.com/dutchman-cad/freecad-addon> (Addon Manager custom repository, branch main) · every download: <https://github.com/dutchman-cad/dutchman/releases/latest>
- **Send us a file:** a CAD file that won't convert, in any format? DM Dutchy on the Discord (plus its STEP export if you have one) and choose Send privately · bigger than 10 MB: /upload (your own permanent private link by DM; files up to 500 MB; /upload new replaces it) · or paste a OneDrive, Google Drive, Dropbox, or WeTransfer link in the DM · or, as a volunteer, Your own files on your private Fixtures portal page (Dutchy DMs you its link after /volunteer) · the desktop app's failure card has Copy and open DM (Dutchy replies with a one-time private upload link), Review and send report, and a GitHub issue option; the command line has `dutchman report` · every DM to Dutchy gets a reply and reaches a person
- **Try it in a browser:** <https://dutchman-cad.github.io/demo/> · converted designs in SolidCraft's web app, including two complete 3D printers: the RailCore opens in the browser; the Voron 2.4r2 is a desktop download
- **Self-host:** `docker pull ghcr.io/dutchman-cad/dutchman` · the browser converter and a watched folder on your own server or NAS (amd64 and arm64) · setup, with SolidCraft and Dutchman on one address: <https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md>
- **Pilot:** v0.1.0-beta.10 · helps small local AI models drive SolidCraft, and SolidCraft 98 in a minimal way (the Windows version, v1.2+, started with /REMOTE, or /REMOTE:ANY from another machine; the terminal and Delphi editions don't take remote control yet) · edits a named feature in your own words · type /report in the Assistant to report a problem · install: `dutchman pilot` (with Convert), `brew install dutchman-cad/tap/dutchman-pilot` (Apple silicon on Mac, or Linux), Scoop (`scoop bucket add dutchman-cad <https://github.com/dutchman-cad/scoop-bucket`,> then `scoop install dutchman-cad/dutchman-pilot`), or the v0.1.0-beta.10 archives with install.sh/install.ps1: <https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.10>
- **Fixtures:** small, known CAD test files made from short recipes, for Fusion, Inventor, SolidWorks, Creo, CATIA, NX, Solid Edge, Alibre Design and Onshape · we build the FreeCAD and Onshape sets ourselves; volunteers run the other programs with live builders (Fusion, Inventor, SolidWorks, Solid Edge, Alibre Design, SOLIDWORKS CAM; the NX 2412+ and CATIA V5 builders are published but not yet checked on real runs, and Creo has a published Creo.JS kit) · booklet v1.88 (PDF): <https://fixtures.dutchmancad.xyz/booklet.pdf> · portal: <https://fixtures.dutchmancad.xyz/> · volunteer builders: <https://fixtures.dutchmancad.xyz/builders/> · type /volunteer to help
- **SolidCraft 98:** v1.3.1 (2026-12-08; release <https://github.com/raykholo/solidcraft98/releases/tag/v1.3.1>) · Windows ZIP and floppy image (Four View since 1.3) · terminal edition (Embedded Edition in a terminal) installs with one line: `curl -fsSL <https://raykholo.github.io/solidcraft98/install.sh> | sh` (Linux x86_64/arm64, macOS Apple silicon/Intel) or `irm <https://raykholo.github.io/solidcraft98/install.ps1> | iex` (Windows; Windows on Arm runs the x86_64 one), no administrator rights, then `sc98` · Delphi Edition and Linux/Pi archive unchanged at 1.2 · Pilot's remote control needs the Windows version, v1.2+ · install page: <https://raykholo.github.io/solidcraft98/> · news in #solidcraft98-updates
- **Dutchman Link:** early Blender prototype for SolidCraft (source prototype v0.1.0; needs Blender 4.2+ and a SolidCraft with authenticated control-channel support); install from source: <https://github.com/dutchman-cad/link#install>
- **Dutchman Print:** a separate printing companion, <https://github.com/dutchman-cad/print> · not released yet, tested on simulated printers only, not in Convert's packages
- **Discord invite:** <https://discord.gg/yTcseBEdeu>
<!-- glance:end -->

Dutchman CAD is a home for open CAD tools: moving designs between programs, testing that they come through right, and helping more people and tools work with them. Much of it is built around [SolidCraft](https://github.com/tangency-labs/solidcraft), the open-source parametric CAD app, but not all of it, and none of it needs to live inside one app.

## Projects

| Project | What it does | Status |
|---|---|---|
| [**Dutchman Convert**](https://github.com/dutchman-cad/dutchman) | Converts Fusion, Inventor, SolidWorks parts and assemblies, FreeCAD, Onshape, Creo, NX, Solid Edge, Alibre Design, OpenSCAD, CATIA, Rhino, ACIS, Creo View, and STEP into SolidCraft designs, keeping editable history where it maps. Writes experimental FreeCAD rebuild macros and converts FreeCAD TechDraw to SolidCraft drawings or DXF, Fusion tool libraries (.tools/.json) to CamCraft, and board inputs from Altium, KiCad, tscircuit (.circuit.json, or .tsx with the tscircuit CLI), and recognized Gerber fabrication ZIPs. See the [v0.5.1 supported formats](https://github.com/dutchman-cad/dutchman/blob/v0.5.1/docs/formats.md). | v0.5.1; desktop app and command line for Windows, macOS, and Linux |
| [**Dutchman Electronics**](https://github.com/dutchman-cad/dutchman-electronics) | Converts Altium boards and projects, KiCad 9/10 boards, tscircuit boards (.circuit.json, or .tsx with the tscircuit CLI), and recognized Gerber fabrication ZIPs into SolidCraft assemblies with placed parts and board layers. | Electronics v0.2.0-rc.3 is bundled with Convert v0.5.1; [v0.3.0 is released](https://github.com/dutchman-cad/dutchman-electronics/releases) and available in Settings › Updates |
| [**Fixtures**](https://dutchman-cad.github.io/fixtures/) | Small, known test files made from short recipes in the real CAD programs; volunteers contribute fixtures, and we generate the standard FreeCAD and Onshape sets, so the readers behind Dutchman Convert can be checked against ground truth. | Collecting; volunteers welcome |
| [**Pilot**](https://github.com/dutchman-cad/pilot) | Helps small local language models drive SolidCraft and SolidCraft 98. Runs as `dutchman pilot`, or on its own. | [v0.1.0-beta.9 downloads](https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.9); Windows, Linux (x64, ARM64) and macOS (Apple silicon) |
| [**SolidCraft 98**](https://github.com/raykholo/solidcraft98) | Supports remote control with a tutor and can be driven by Pilot. | [v1.2 downloads](https://github.com/raykholo/solidcraft98/releases/tag/v1.2) |
| [**Dutchman Link**](https://github.com/dutchman-cad/link#install) | Blender add-on. | Early prototype |
| **Dutchman Print** | Tested on simulated printers only. | Unreleased |

## Install

- **Homebrew** (macOS, Linux): `brew install dutchman-cad/tap/dutchman` for Dutchman Convert (with `dutchman pilot`), `brew install dutchman-cad/tap/dutchman-pilot` for Pilot alone (Apple silicon only on macOS).
- **Scoop** (Windows): `scoop bucket add dutchman-cad https://github.com/dutchman-cad/scoop-bucket`, then `scoop install dutchman-cad/dutchman` or `scoop install dutchman-cad/dutchman-pilot`.
- **Docker** (self-host, amd64 and arm64): `docker pull ghcr.io/dutchman-cad/dutchman` runs Dutchman Convert's browser converter or a watched folder on your own server or NAS ([Docker guide](https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md)).
- **Convert**: [setup](https://github.com/dutchman-cad/dutchman) and [downloads](https://github.com/dutchman-cad/dutchman/releases/latest).
- **Pilot**: [setup](https://github.com/dutchman-cad/pilot) and [v0.1.0-beta.9 downloads](https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.9). Supports Windows, Linux (x64, ARM64) and macOS (Apple silicon), with SolidCraft and SolidCraft 98 support.
- **SolidCraft 98**: [v1.2 downloads](https://github.com/raykholo/solidcraft98/releases/tag/v1.2).
- **Dutchman Link**: [Blender source install](https://github.com/dutchman-cad/link#install).
- **Dutchman Print**: unreleased; tested on simulated printers only.

## Principles

- **Clean room.** Formats are worked out from files people are entitled to use and from public information, never from vendor SDKs, decompiled programs, or confidential material.
- **Your files stay yours.** Nothing is uploaded unless you choose to share it, and reports never need your file names or paths.
- **Honest output.** Every conversion lists what it could not carry across.

## Get involved

- Try [Dutchman Convert](https://github.com/dutchman-cad/dutchman#download) on your own designs, and [report anything that doesn't convert](https://github.com/dutchman-cad/dutchman/issues/new/choose).
- Make a few [fixture files](https://dutchman-cad.github.io/fixtures/) in the CAD program you use.
- Ask questions, share what you converted, and meet the people building these tools on the [Dutchman CAD Discord](https://discord.gg/yTcseBEdeu).
