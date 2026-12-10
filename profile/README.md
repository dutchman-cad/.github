# Dutchman CAD

Open tools for people who design with CAD and don't want their work locked inside one program.

[![Discord](https://img.shields.io/badge/Discord-Dutchman%20CAD-5865F2?logo=discord&logoColor=white)](https://discord.gg/yTcseBEdeu)

<!-- glance:start -->
## At a glance

- **Dutchman Convert:** v0.5.1 · to SolidCraft .sc: Fusion .f3d/.f3z, Inventor .ipt/.iam, SolidWorks .sldprt/.sldasm, FreeCAD .FCStd, Onshape .onshape-bundle (one offline Part Studio), Creo .prt/.prt.N, NX .prt, Solid Edge .par/.psm/.asm (stored bodies, no component placements), Alibre .AD_PRT/.AD_SMP, OpenSCAD .scad, CATIA .CATPart, Rhino .3dm, ACIS .sat/.sab/.smt/.smb, Creo View .pvz, STEP .step/.stp · IGES: import in SolidCraft · experimental FreeCAD .FCMacro · boards: Altium .PcbDoc/.PrjPcb, KiCad .kicad_pcb, tscircuit .circuit.json/.tsx (CLI needed without a saved export), recognized Gerber ZIPs · Convert v0.5.1 bundles Electronics v0.2.0-rc.3; Electronics v0.4.0 via Settings › Updates or <https://github.com/dutchman-cad/dutchman-electronics/releases/tag/v0.4.0> adds KiCad 6–10, Eagle/Fusion Electronics XML .brd, IPC-2581 revision C .xml, millimeter ODB++ folders/.zip/.tar/.tgz/.tar.gz and Gerber tar/gzip archives · TechDraw to SolidCraft drawings/DXF · Fusion .tools/.json to CamCraft .camtools · limits: <https://github.com/dutchman-cad/dutchman/blob/v0.5.1/docs/formats.md> · Onshape: CAD Lifeboat or own API key · Fusion: install the Fusion exporter through CAD Lifeboat, then Export from Fusion; public Fusion/Google Drive links also work · SolidCraft 0.52 default; 0.53/0.54/0.55 supported · Sync watches designs · projects from folder/ZIP
- **Install:** Mac: `brew install --cask dutchman-cad/tap/dutchman-convert` (app), `brew install dutchman-cad/tap/dutchman` (command line), or the universal DMG and command-line archive · Windows: per-user, self-updating MSI (no administrator rights), Scoop (dutchman-cad bucket) or the portable ZIP · Linux: x64 and ARM64 archives and AppImages, an Arch x64 package, or Homebrew · Nightly build: <https://github.com/dutchman-cad/dutchman/releases/tag/nightly> · From source (command line only): <https://github.com/dutchman-cad/dutchman/blob/main/docs/install.md#from-source> · SolidCraft plugin (needs SolidCraft 0.52+): from the SolidCraft Workshop or the latest plugin ZIP, <https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-plugin.zip> · FreeCAD add-on 0.1.7: <https://github.com/dutchman-cad/freecad-addon> (Addon Manager custom repository, branch main) · every download: <https://github.com/dutchman-cad/dutchman/releases/latest>
- **Send us a file:** DM Dutchy a CAD file and optional STEP on Discord; choose Send privately · /upload for a private link (up to 500 MB), or DM a cloud download link · volunteers can use their private Fixtures page · app failure cards offer private upload, report and GitHub issue options; CLI: `dutchman report` · every DM gets a reply and reaches a person
- **Try it in a browser:** <https://dutchman-cad.github.io/demo/> · converted designs in SolidCraft's web app, including two complete 3D printers: the RailCore opens in the browser; the Voron 2.4r2 is a desktop download
- **Self-host:** `docker pull ghcr.io/dutchman-cad/dutchman` · the browser converter and a watched folder on your own server or NAS (amd64 and arm64) · setup, with SolidCraft and Dutchman on one address: <https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md>
- **Pilot:** v0.1.0-beta.10 · helps small local AI models drive SolidCraft, and SolidCraft 98 in a minimal way (the Windows version, v1.2+, started with /REMOTE, or /REMOTE:ANY from another machine; the terminal and Delphi editions don't take remote control yet) · edits a named feature in your own words · type /report in the Assistant to report a problem · install: `dutchman pilot` (with Convert), `brew install dutchman-cad/tap/dutchman-pilot` (Apple silicon on Mac, or Linux), Scoop (`scoop bucket add dutchman-cad <https://github.com/dutchman-cad/scoop-bucket`,> then `scoop install dutchman-cad/dutchman-pilot`), or the v0.1.0-beta.10 archives with install.sh/install.ps1: <https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.10>
- **Fixtures:** small, known CAD test files made from short recipes, for Fusion, Inventor, SolidWorks, Creo, CATIA, NX, Solid Edge, Alibre Design, FreeCAD and Onshape · we build the FreeCAD and Onshape sets ourselves; volunteers run the other programs with live builders (Fusion, Inventor, SolidWorks, Solid Edge, Alibre Design, SOLIDWORKS CAM; the NX 2412+ and CATIA V5 builders are published but not yet checked on real runs, and Creo has a published Creo.JS kit) · booklet v1.90 (PDF): <https://fixtures.dutchmancad.xyz/booklet.pdf> · portal: <https://fixtures.dutchmancad.xyz/> · volunteer builders: <https://fixtures.dutchmancad.xyz/builders/> · type /volunteer to help
- **SolidCraft 98:** v1.3.2 (2026-12-10; release <https://github.com/raykholo/solidcraft98/releases/tag/v1.3.2>) · Windows ZIP and floppy image (Four View since 1.3) · terminal edition (Embedded Edition in a terminal) installs with one line: `curl -fsSL <https://raykholo.github.io/solidcraft98/install.sh> | sh` (Linux x86_64/arm64/armhf incl. 32-bit Raspberry Pi OS, macOS Apple silicon/Intel) or `irm <https://raykholo.github.io/solidcraft98/install.ps1> | iex` (Windows; Windows on Arm runs the x86_64 one), no administrator rights, then `sc98` · Delphi Edition and Linux/Pi archive unchanged at 1.2 · Pilot's remote control needs the Windows version, v1.2+ · install page: <https://raykholo.github.io/solidcraft98/> · news in #solidcraft98-updates
- **Dutchman Link:** early Blender prototype for SolidCraft (source prototype v0.1.0; needs Blender 4.2+ and a SolidCraft with authenticated control-channel support); install from source: <https://github.com/dutchman-cad/link#install>
- **Dutchman Print:** a separate printing companion, <https://github.com/dutchman-cad/print> · not released yet, tested on simulated printers only, not in Convert's packages
- **Discord invite:** <https://discord.gg/yTcseBEdeu>
<!-- glance:end -->

Dutchman CAD is a home for open CAD tools: moving designs between programs, testing that they come through right, and helping more people and tools work with them. Much of it is built around [SolidCraft](https://github.com/tangency-labs/solidcraft), the open-source parametric CAD app, but not all of it, and none of it needs to live inside one app.

## Projects

| Project | What it does | Status |
|---|---|---|
| [**Dutchman Convert**](https://github.com/dutchman-cad/dutchman) | Converts Fusion, Inventor, SolidWorks parts and assemblies, FreeCAD, Onshape, Creo, NX, Solid Edge, Alibre Design, OpenSCAD, CATIA, Rhino, ACIS, Creo View, and STEP into SolidCraft designs, keeping editable history where it maps. Writes experimental FreeCAD rebuild macros and converts FreeCAD TechDraw to SolidCraft drawings or DXF, Fusion tool libraries (.tools/.json) to CamCraft, and board inputs from Altium, KiCad, tscircuit (.circuit.json, or .tsx with the tscircuit CLI), and recognized Gerber fabrication ZIPs. See the [v0.5.1 supported formats](https://github.com/dutchman-cad/dutchman/blob/v0.5.1/docs/formats.md). | v0.5.1; desktop app and command line for Windows, macOS, and Linux |
| [**Dutchman Electronics**](https://github.com/dutchman-cad/dutchman-electronics) | Converts Altium boards and projects, KiCad 6–10 boards, tscircuit boards (.circuit.json, or .tsx with the tscircuit CLI), and recognized Gerber fabrication ZIPs into SolidCraft assemblies with placed parts and board layers. | Electronics v0.2.0-rc.3 is bundled with Convert v0.5.1; [v0.4.0 is released](https://github.com/dutchman-cad/dutchman-electronics/releases/tag/v0.4.0) and available in Settings › Updates; the separately updated module adds KiCad 6–10, Eagle/Fusion Electronics XML .brd, IPC-2581 revision C .xml, millimeter ODB++ folders or .zip/.tar/.tgz/.tar.gz, and Gerber fabrication sets in ZIP, tar or gzip archives |
| [**Fixtures**](https://dutchman-cad.github.io/fixtures/) | Small, known test files made from short recipes in the real CAD programs; volunteers contribute fixtures, and we generate the standard FreeCAD and Onshape sets, so the readers behind Dutchman Convert can be checked against ground truth. | Collecting; volunteers welcome |
| [**Pilot**](https://github.com/dutchman-cad/pilot) | Helps small local language models drive SolidCraft and SolidCraft 98. Runs as `dutchman pilot`, or on its own. | [v0.1.0-beta.9 downloads](https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.9); Windows, Linux (x64, ARM64) and macOS (Apple silicon) |
| [**SolidCraft 98**](https://github.com/raykholo/solidcraft98) | Supports remote control with a tutor and can be driven by Pilot. | [v1.2 downloads](https://github.com/raykholo/solidcraft98/releases/tag/v1.2) |
| [**Dutchman Link**](https://github.com/dutchman-cad/link#install) | Blender add-on. | Early prototype |
| [**Dutchman Print**](https://github.com/dutchman-cad/print) | Tested on simulated printers only. | Unreleased |

## Install

- **Homebrew** (macOS, Linux): `brew install dutchman-cad/tap/dutchman` for Dutchman Convert (with `dutchman pilot`), `brew install dutchman-cad/tap/dutchman-pilot` for Pilot alone (Apple silicon only on macOS).
- **Scoop** (Windows): `scoop bucket add dutchman-cad https://github.com/dutchman-cad/scoop-bucket`, then `scoop install dutchman-cad/dutchman` or `scoop install dutchman-cad/dutchman-pilot`.
- **Docker** (self-host, amd64 and arm64): `docker pull ghcr.io/dutchman-cad/dutchman` runs Dutchman Convert's browser converter or a watched folder on your own server or NAS ([Docker guide](https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md)).
- **Convert**: [setup](https://github.com/dutchman-cad/dutchman) and [downloads](https://github.com/dutchman-cad/dutchman/releases/latest).
- **Pilot**: [setup](https://github.com/dutchman-cad/pilot) and [v0.1.0-beta.9 downloads](https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.9). Supports Windows, Linux (x64, ARM64) and macOS (Apple silicon), with SolidCraft and SolidCraft 98 support.
- **SolidCraft 98**: [v1.2 downloads](https://github.com/raykholo/solidcraft98/releases/tag/v1.2).
- **Dutchman Link**: [Blender source install](https://github.com/dutchman-cad/link#install).
- [**Dutchman Print**](https://github.com/dutchman-cad/print): unreleased; tested on simulated printers only.

## Principles

- **Clean room.** Formats are worked out from files people are entitled to use and from public information, never from vendor SDKs, decompiled programs, or confidential material.
- **Your files stay yours.** Nothing is uploaded unless you choose to share it, and reports never need your file names or paths.
- **Honest output.** Every conversion lists what it could not carry across.

## Get involved

- Try [Dutchman Convert](https://github.com/dutchman-cad/dutchman#download) on your own designs, and [report anything that doesn't convert](https://github.com/dutchman-cad/dutchman/issues/new/choose).
- Make a few [fixture files](https://dutchman-cad.github.io/fixtures/) in the CAD program you use.
- Ask questions, share what you converted, and meet the people building these tools on the [Dutchman CAD Discord](https://discord.gg/yTcseBEdeu).
