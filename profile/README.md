# Dutchman CAD

**Dutchman converts your Fusion, Inventor, SolidWorks, and Onshape designs to [SolidCraft](https://github.com/tangency-labs/solidcraft), with the history, constraints, and design intent kept.** You get a design you can go on editing, not just a dead solid.

Test it on your own designs, and tell us when it doesn't work!

## Install Dutchman Convert

This is the one to get. It's free and open source.

| Your computer | Download |
|---|---|
| **Windows** | [Installer (.msi)](https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-x86_64-pc-windows-msvc.msi) |
| **Mac** | [Disk image (.dmg)](https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-macos-universal.dmg), for Apple silicon and Intel |
| **Linux** | [AppImage](https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-x86_64.AppImage), or [for ARM64](https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-aarch64.AppImage) |

Open the app, drop in your design file, and open the result in SolidCraft. The report lists what didn't come across.

**Onshape:** paste the document's link into Dutchman, no API key needed. It fetches the design through [CAD Lifeboat](https://github.com/cad-lifeboat/lifeboat), a separate open-source app. If you don't have that yet, Dutchman gives you its download link.

**Website:** <https://dutchmancad.xyz/> · **Questions, or a design that fails:** [our Discord](https://discord.gg/yTcseBEdeu) or [a GitHub issue](https://github.com/dutchman-cad/dutchman/issues/new/choose)

## More details

<details>
<summary><b>All file formats, exporters, and versions</b></summary>

<!-- glance:start -->
## At a glance

- **Dutchman Convert:** v0.6.6 · to SolidCraft .sc: Fusion .f3d/.f3z, Inventor .ipt/.iam, SolidWorks .sldprt/.sldasm, FreeCAD .FCStd, Onshape .onshape-bundle (a Part Studio and its Derived studios, offline), Creo .prt/.prt.N, NX .prt, Solid Edge .par/.psm/.asm (stored bodies, no component placements), Alibre .AD_PRT/.AD_SMP, OpenSCAD .scad, CATIA .CATPart, Rhino .3dm, ACIS .sat/.sab/.smt/.smb, Creo View .pvz, STEP .step/.stp · IGES: import in SolidCraft · experimental FreeCAD .FCMacro · boards: Altium .PcbDoc/.PrjPcb, KiCad 4–10 .kicad_pcb, Eagle/Fusion Electronics XML .brd, IPC-2581 revision C .xml and ODB++ ZIPs (both in millimeters), tscircuit .circuit.json/.tsx (CLI needed without a saved export), recognized Gerber ZIPs · Convert v0.6.6 bundles Electronics v0.5.0 · on its own, the Electronics command line also reads ODB++ folders and Gerber folders and tar/gzip archives: <https://github.com/dutchman-cad/dutchman-electronics/releases/tag/v0.6.1> · TechDraw to SolidCraft drawings/DXF · Fusion .tools/.json to CamCraft .camtools · limits: <https://github.com/dutchman-cad/dutchman/blob/v0.6.6/docs/formats.md> · Onshape: CAD Lifeboat or own API key · Fusion/Inventor: export from inside them, both in preview: Fusion to SolidCraft 0.62+, Inventor to 0.61+ (Convert Settings › Export installs them, or the ZIPs at <https://github.com/dutchman-cad/dutchman-export-fusion/releases> and <https://github.com/dutchman-cad/dutchman-export-inventor/releases>); public Fusion/Drive links work · SolidCraft 0.60 default, up to 0.67 supported · Sync watches designs · projects from folder/ZIP
- **Install:** Mac: `brew install --cask dutchman-cad/tap/dutchman-convert` (app), `brew install dutchman-cad/tap/dutchman` (command line), or the universal DMG and command-line archive (or Apple silicon/Intel archives) · Windows: per-user, self-updating MSI (no administrator rights), Scoop (`scoop bucket add dutchman-cad <https://github.com/dutchman-cad/scoop-bucket`,> then `scoop install dutchman-cad/dutchman`) or the portable ZIP · Linux: x64 and ARM64 archives and AppImages, an Arch x64 package, or Homebrew · Nightly build: <https://github.com/dutchman-cad/dutchman/releases/tag/nightly> · From source (`dutchman`, `dutchman-mcp`; Electronics separately): <https://github.com/dutchman-cad/dutchman/blob/main/docs/install.md#from-source> · SolidCraft plugin: the Workshop picks a compatible build, or the ZIP for 0.55+: <https://github.com/dutchman-cad/dutchman/releases/latest/download/dutchman-plugin.zip> (0.52–0.54: its own ZIP on the release) · FreeCAD add-on 0.1.9: <https://github.com/dutchman-cad/freecad-addon> (Addon Manager custom repository, branch main) · every download: <https://github.com/dutchman-cad/dutchman/releases/latest>
- **Send us a file:** DM Dutchy a CAD file and optional STEP on Discord; choose Send privately · /upload for a private link (up to 500 MB), or DM a cloud download link · volunteers can use their private Fixtures page · app failure cards offer private upload, report and GitHub issue options; CLI: `dutchman report` · every DM gets a reply and reaches a person
- **Try it in a browser:** <https://dutchman-cad.github.io/demo/> · converted designs in SolidCraft's web app, including two complete 3D printers: the RailCore opens in the browser; the Voron 2.4r2 is a desktop download
- **Self-host:** `docker pull ghcr.io/dutchman-cad/dutchman` · the browser converter and a watched folder on your own server or NAS (amd64 and arm64) · setup, with SolidCraft and Dutchman on one address: <https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md>
- **Pilot:** v0.1.0-beta.10 · helps small local AI models drive SolidCraft, and SolidCraft 98 in a minimal way (the Windows version, v1.2+, started with /REMOTE, or /REMOTE:ANY from another machine; the terminal and Delphi editions don't take remote control yet) · edits a named feature in your own words · type /report in the Assistant to report a problem · install: `dutchman pilot` (with Convert), `brew install dutchman-cad/tap/dutchman-pilot` (Apple silicon on Mac, or Linux), Scoop (`scoop bucket add dutchman-cad <https://github.com/dutchman-cad/scoop-bucket`,> then `scoop install dutchman-cad/dutchman-pilot`), or the v0.1.0-beta.10 archives with install.sh/install.ps1: <https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.10>
- **Fixtures:** small, known CAD test files made from short recipes, for Fusion, Inventor, SolidWorks, Creo, CATIA, NX, Solid Edge, Alibre Design, FreeCAD and Onshape · we build the FreeCAD and Onshape sets ourselves; volunteers run the other programs with live builders (Fusion, Inventor, SolidWorks, Solid Edge, Alibre Design, SOLIDWORKS CAM; the NX 2412+ and CATIA V5 builders are published but not yet checked on real runs, and Creo has a published Creo.JS kit) · booklet v1.98 (PDF): <https://fixtures.dutchmancad.xyz/booklet.pdf> · portal: <https://fixtures.dutchmancad.xyz/> · volunteer builders: <https://fixtures.dutchmancad.xyz/builders/> · type /volunteer to help
- **SolidCraft 98:** v1.3.2 (2026-12-10; release <https://github.com/raykholo/solidcraft98/releases/tag/v1.3.2>) · Windows ZIP and floppy image (Four View since 1.3) · terminal edition (Embedded Edition in a terminal) installs with one line: `curl -fsSL <https://raykholo.github.io/solidcraft98/install.sh> | sh` (Linux, Raspberry Pi, macOS) or `irm <https://raykholo.github.io/solidcraft98/install.ps1> | iex` (Windows), no administrator rights, then `sc98` · Pilot's remote control needs the Windows version, v1.2+ · install page: <https://raykholo.github.io/solidcraft98/> · news in #solidcraft98-updates
- **Dutchman Link:** early Blender prototype for SolidCraft (source prototype v0.1.0; needs Blender 4.2+ and a SolidCraft with authenticated control-channel support); install from source: <https://github.com/dutchman-cad/link#install>
- **Dutchman Print:** a separate printing companion, <https://github.com/dutchman-cad/print> · not released yet, tested on simulated printers only, not in Convert's packages
- **Discord invite:** <https://discord.gg/yTcseBEdeu>
<!-- glance:end -->

</details>

<details>
<summary><b>Other installs: Homebrew, Scoop, Docker, and our other tools</b></summary>

- **Homebrew** (macOS, Linux): `brew install dutchman-cad/tap/dutchman` for Dutchman Convert (installs `dutchman`, `dutchman-mcp` and `dutchman-gui`, with `dutchman pilot`); on macOS, `brew install --cask dutchman-cad/tap/dutchman-convert` installs the Launchpad app; `brew install dutchman-cad/tap/dutchman-pilot` for Pilot alone (Apple silicon only on macOS).
- **Scoop** (Windows): `scoop bucket add dutchman-cad https://github.com/dutchman-cad/scoop-bucket`, then `scoop install dutchman-cad/dutchman` or `scoop install dutchman-cad/dutchman-pilot`.
- **Docker** (self-host, amd64 and arm64): `docker pull ghcr.io/dutchman-cad/dutchman` runs Dutchman Convert's browser converter or a watched folder on your own server or NAS ([Docker guide](https://github.com/dutchman-cad/dutchman/blob/main/docs/docker.md)).
- **Convert**: [setup](https://github.com/dutchman-cad/dutchman) and [downloads](https://github.com/dutchman-cad/dutchman/releases/latest).
- **Pilot**: [setup](https://github.com/dutchman-cad/pilot) and [v0.1.0-beta.10 downloads](https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.10). Supports Windows, Linux (x64, ARM64) and macOS (Apple silicon), with SolidCraft support and minimal SolidCraft 98 support (the Windows version of SolidCraft 98, v1.2 or newer, started with `/REMOTE` or `/REMOTE:ANY`; see the [setup guide](https://github.com/dutchman-cad/pilot/blob/main/docs/solidcraft98.md)).
- **SolidCraft 98**: [v1.3.2 downloads](https://github.com/raykholo/solidcraft98/releases/tag/v1.3.2). The terminal edition installs with one line, shown in the release notes.
- **Dutchman Link**: [Blender source install](https://github.com/dutchman-cad/link#install).
- **Dutchman Print**: [separate repository](https://github.com/dutchman-cad/print); unreleased, tested on simulated printers only.

</details>

<details>
<summary><b>Our other projects</b></summary>

| Project | What it does | Status |
|---|---|---|
| [**Dutchman Convert**](https://github.com/dutchman-cad/dutchman) | Converts Fusion, Inventor, SolidWorks parts and assemblies, FreeCAD, Onshape, Creo, NX, Solid Edge, Alibre Design, OpenSCAD, CATIA, Rhino, ACIS, Creo View, and STEP into SolidCraft designs, keeping editable history where it maps. Writes experimental FreeCAD rebuild macros and converts FreeCAD TechDraw to SolidCraft drawings or DXF, Fusion tool libraries (.tools/.json) to CamCraft, and board inputs from Altium, KiCad, Eagle and Fusion Electronics (.brd), IPC-2581 revision C (.xml) and ODB++ ZIPs in millimeters, tscircuit (.circuit.json, or .tsx with the tscircuit CLI), and recognized Gerber fabrication ZIPs. See the [supported formats](https://github.com/dutchman-cad/dutchman/blob/v0.6.6/docs/formats.md). | v0.6.6; desktop app and command line for Windows, macOS, and Linux |
| [**Dutchman Electronics**](https://github.com/dutchman-cad/dutchman-electronics) | Converts Altium boards and projects, KiCad 4 to 10 boards, Eagle and Fusion Electronics XML .brd, IPC-2581 XML and ODB++ jobs in millimeters, tscircuit boards (.circuit.json, or .tsx with the tscircuit CLI), and recognized Gerber fabrication sets into SolidCraft assemblies with placed parts and board layers. | Electronics v0.5.0 is bundled with Convert v0.6.6; [v0.6.1 is released](https://github.com/dutchman-cad/dutchman-electronics/releases/tag/v0.6.1); its own command line also reads ODB++ and Gerber folders and Gerber tar and gzip archives |
| [**Fixtures**](https://dutchman-cad.github.io/fixtures/) | Small, known test files made from short recipes in the real CAD programs; volunteers contribute fixtures, and we generate the standard FreeCAD and Onshape sets, so the readers behind Dutchman Convert can be checked against ground truth. | Collecting; volunteers welcome |
| [**Pilot**](https://github.com/dutchman-cad/pilot) | Helps small local language models drive SolidCraft, and SolidCraft 98 in a minimal way (the Windows version of SolidCraft 98, v1.2 or newer, started with `/REMOTE`, or `/REMOTE:ANY` when Pilot runs on another machine; [setup guide](https://github.com/dutchman-cad/pilot/blob/main/docs/solidcraft98.md)). Runs as `dutchman pilot`, or on its own. | [v0.1.0-beta.10 downloads](https://github.com/dutchman-cad/pilot/releases/tag/v0.1.0-beta.10); Windows, Linux (x64, ARM64) and macOS (Apple silicon) |
| [**SolidCraft 98**](https://github.com/raykholo/solidcraft98) | A parody CAD program with a terminal edition (one-line install, then `sc98`) for Linux, macOS and Windows, plus the Windows ZIP, floppy image and other editions. Pilot can drive the Windows version through remote control; v1.2 is the minimum for that. | [v1.3.2 downloads and terminal install](https://github.com/raykholo/solidcraft98/releases/tag/v1.3.2) |
| [**Dutchman Link**](https://github.com/dutchman-cad/link#install) | Blender add-on. | Early prototype |
| [**Dutchman Print**](https://github.com/dutchman-cad/print) | A separate companion to Convert, tested on simulated printers only. | Unreleased |

</details>

## Principles

- **Clean room.** Formats are worked out from files people are entitled to use and from public information, never from vendor SDKs, decompiled programs, or confidential material.
- **Your files stay yours.** Nothing is uploaded unless you choose to share it, and reports never need your file names or paths.
- **Honest output.** Every conversion lists what it could not carry across.
