# Dutchman CAD

Open tools for people who design with CAD and don't want their work locked inside one program.

[![Discord](https://img.shields.io/badge/Discord-Dutchman%20CAD-5865F2?logo=discord&logoColor=white)](https://discord.gg/yTcseBEdeu)

<!-- glance:start -->
## At a glance

- **Dutchman Convert:** v0.5.1 · converts Fusion, Inventor, FreeCAD .FCStd, SolidWorks, Onshape .onshape-bundle, Creo .prt/.prt.N, NX .prt, Solid Edge, Alibre Design, OpenSCAD, CATIA, Rhino .3dm, ACIS .sat/.sab/.smt/.smb, Creo View .pvz, and STEP .step/.stp to SolidCraft .sc · circuit boards from Altium .PcbDoc/.PrjPcb, KiCad 9/10 .kicad_pcb, tscircuit .circuit.json/.tsx (the tscircuit CLI builds a .tsx that has no saved export) and recognized Gerber ZIPs (v0.5.1 comes with Electronics 0.2.0-rc.3; Settings › Updates installs v0.3.0) · FreeCAD TechDraw .FCStd to SolidCraft drawings or DXF · Fusion .tools/.json to CamCraft .camtools · limits: Fusion .f3z carries its referenced designs; Inventor .ipt/.iam and SolidWorks .sldprt/.sldasm assemblies need their referenced project files; Onshape .onshape-bundle converts one offline Part Studio (assemblies are not supported yet); CATIA .CATPart and Creo/NX parts convert as geometry; Solid Edge .par/.psm/.asm as geometry without assembly placements; Alibre .AD_PRT/.AD_SMP; OpenSCAD .scad with mapped editable features; FreeCAD .FCMacro output is experimental; IGES: open it in SolidCraft directly · all formats: <https://github.com/dutchman-cad/dutchman/blob/main/docs/formats.md> · From a link: Onshape via CAD Lifeboat or saved offline bundles, public Fusion and Google Drive share links, Export from Fusion through CAD Lifeboat · v0.5.1 targets SolidCraft 0.52 by default and also supports 0.54 and 0.55 · Dutchman Sync keeps converted designs up to date · whole projects from a folder or ZIP · `dutchman doctor` checks a folder for problems · Windows installer that updates itself, no terminal windows · ask your AI about a converted file · DM Dutchy a file that fails
- **Install:** Mac: `brew install --cask dutchman-cad/tap/dutchman-convert` (app), `brew install dutchman-cad/tap/dutchman` (command line), or the universal DMG and command-line archive · Windows: the installer (MSI), Scoop (dutchman-cad bucket) or the portable ZIP · Linux: x64 and ARM64 archives and AppImages; Arch x64 package (v0.5.1): <https://github.com/dutchman-cad/dutchman/releases/download/v0.5.1/dutchman-bin-0.5.1-x86_64.pkg.tar.zst> · Linux also has Homebrew; Mac also has Intel and Apple silicon command-line archives · Nightly build: <https://github.com/dutchman-cad/dutchman/releases/tag/nightly> · From source (command line only): `cargo install --git <https://github.com/dutchman-cad/dutchman> dutchman`, see <https://github.com/dutchman-cad/dutchman/blob/main/docs/install.md#from-source> · SolidCraft plugin (needs SolidCraft 0.52+): from the SolidCraft Workshop or the latest plugin ZIP, <https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-plugin.zip> · FreeCAD add-on: <https://github.com/dutchman-cad/freecad-addon> (in FreeCAD's Addon Manager, add it as a custom repository, branch main) · every download: <https://github.com/dutchman-cad/dutchman/releases/latest>
- **Send us a file:** a CAD file that won't convert, in any format? DM Dutchy on the Discord (drag it in, plus its STEP export if you have one) and choose Send privately · bigger than 10 MB: /upload (your own permanent private link by DM; files up to 500 MB; /upload new replaces it) · or paste a OneDrive, Google Drive, Dropbox, or WeTransfer link in the DM · in the desktop app's failure card, Copy and open DM prepares the message and opens Dutchy's DM, and Dutchy replies with a one-time private upload link after you send it · the app also has Review and send report and a GitHub issue option, and the command line has `dutchman report` · every DM to Dutchy gets a reply and reaches a person
- **Try it in a browser:** <https://dutchman-cad.github.io/demo/> · converted designs in SolidCraft's web app, including two complete 3D printers: the RailCore opens in the browser, and the Voron 2.4r2 card offers a desktop download because its assembly is too large for the viewer
- **Self-host:** `docker pull ghcr.io/dutchman-cad/dutchman` · the browser converter and a watched folder on your own server or NAS (amd64 and arm64) · SolidCraft and Dutchman on one address: <https://github.com/dutchman-cad/dutchman/tree/main/examples/compose> · <https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md>
- **Pilot:** v0.1.0-beta.9 · helps small local AI models drive SolidCraft, and SolidCraft 98 in a minimal way (needs SolidCraft 98 v1.2+, started with /REMOTE, or /REMOTE:ANY from another machine) · better on everyday requests that were not written with its recipes in mind · type /report in the Assistant to report a problem · install: `dutchman pilot` (with Convert), `brew install dutchman-cad/tap/dutchman-pilot` (Apple silicon on Mac, or Linux), Scoop (`scoop bucket add dutchman-cad <https://github.com/dutchman-cad/scoop-bucket`,> then `scoop install dutchman-cad/dutchman-pilot`), or the v0.1.0-beta.9 archives with install.sh/install.ps1: <https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.9>
- **Fixtures:** small, known CAD test files made from short recipes, for Fusion, Inventor, SolidWorks, Creo, CATIA, NX, Solid Edge, Alibre Design and Onshape · we build the FreeCAD and Onshape sets ourselves; volunteers run the other programs with live builders (Fusion, Inventor, SolidWorks, Solid Edge, Alibre Design, SOLIDWORKS CAM; the NX 2412+ and CATIA V5 (<https://fixtures.dutchmancad.xyz/builders/catia/>) builders are published but not yet checked on real runs, and Creo has a Creo.JS kit) · booklet v1.88 (PDF): <https://fixtures.dutchmancad.xyz/booklet.pdf> · portal: <https://fixtures.dutchmancad.xyz/> · volunteer builders: <https://fixtures.dutchmancad.xyz/builders/> · type /volunteer to help
- **SolidCraft 98:** v1.2 · Windows ZIP and floppy image, Delphi Edition ZIP, Linux/Pi archive: <https://github.com/raykholo/solidcraft98/releases/tag/v1.2> · news in #solidcraft98-updates
- **Dutchman Link:** early Blender prototype for SolidCraft (source prototype v0.1.0; needs Blender 4.2+ and a SolidCraft with authenticated control-channel support); install from source: <https://github.com/dutchman-cad/link#install>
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
