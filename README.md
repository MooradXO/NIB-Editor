<p align="center"><img src="docs/media/nib-wordmark.svg" alt="NIB — build your next game" width="680"></p>

<p align="center"><strong>A visual editor for 2D and 3D browser games.</strong><br>Create levels, write gameplay, animate characters, add sound and publish your game.</p>

<p align="center"><a href="https://github.com/MooradXO/NIB-Editor/releases/latest"><strong>Download 1.2.2</strong></a> · <a href="GETTING_STARTED.md">Get started</a> · <a href="docs/README.md">Documentation</a> · <a href="docs/PRESETS.md">Preset gallery</a> · <a href="https://github.com/MooradXO/NIB-Editor/discussions">Questions</a></p>

![NIB Editor running Apex Alpine GT (Port Azure), one of the included games](docs/media/racing.webp)

**NIB 1.2.2 is stable.** Free personal and commercial game development under the [NIB license](LICENSE),
with no mandatory subscription or royalties. Created and owned by **Murad Mammadov**, CEO of **ProjectAI**, Azerbaijan.

## Download and launch

Choose the package that matches how you want to work from [Releases](https://github.com/MooradXO/NIB-Editor/releases/latest):

### Option 1 — Windows Desktop Installer (Recommended on Windows)
1. Download **[NIB-1.2.2-Windows-x64-Setup.exe](https://github.com/MooradXO/NIB-Editor/releases/download/v1.2.2/NIB-1.2.2-Windows-x64-Setup.exe)** (standalone Windows x64 app powered by Electron 44.6.0).
2. Run the installer and launch **NIB** from the Start Menu or Desktop shortcut — **no separate Node.js installation or terminal window is required**.
3. **Built-in updates:** Future releases can be installed directly inside the app via **Updates → Check for updates** (with Ed25519 signature verification, pre-update project backup, and one-click rollback).
   - *SmartScreen note:* The installer currently uses a self-signed certificate rather than a paid commercial EV certificate. If Windows SmartScreen displays *"Windows protected your PC"*, click **More info → Run anyway** (you can verify integrity against `NIB-1.2.2-Windows-x64-Setup.exe.sha256`).

### Option 2 — Browser Editor Archive (Windows, macOS, Linux)
1. Install [Node.js 24 LTS](https://nodejs.org/en/download), with **Add to PATH** enabled. Minimum: Node 22.12.
2. Download **[NIB-1.2.2.zip](https://github.com/MooradXO/NIB-Editor/releases/download/v1.2.2/NIB-1.2.2.zip)** and extract the whole archive into a writable folder.
3. On Windows double-click **start.bat**. On macOS/Linux run **sh start.sh**; see [platform qualification](docs/COMPATIBILITY.md).
4. Keep the terminal open and visit **[localhost:8670/editor/](http://localhost:8670/editor/)** in a desktop Chromium browser.

### Option 3 — 2D SDK Starter Kit (Code-First Vite + JS/TS)
- Prefer coding a 2D game directly in VS Code without the visual editor? Download **[NIB-1.2.2-2D-SDK-Starter.zip](https://github.com/MooradXO/NIB-Editor/releases/download/v1.2.2/NIB-1.2.2-2D-SDK-Starter.zip)**, extract it, and run `npm install && npm run dev`. It bundles the compiled `@mooradxo/nib` runtime tarball (`@mooradxo/nib/2d`) and TypeScript declarations.

The editor distributions need **no npm install or engine build**. GitHub's automatic **Source code** ZIP contains this
documentation repository, not the editor. [Setup and troubleshooting](GETTING_STARTED.md) · [Upgrade safely](docs/PUBLISHING.md#upgrade-the-editor)

## Start with a real game

Ten small games include controls, art, sound, goals and replay or continuation. Six additional showcases
demonstrate rendering and animation. Two empty templates let you start from scratch.

| Relay Foundry · FPS | Emberwatch · arcade |
| --- | --- |
| [![Relay Foundry](docs/media/fps.webp)](docs/PRESETS.md#relay-foundry) | [![Emberwatch](docs/media/arcade.webp)](docs/24-EMBERWATCH.md) |
| Signal Harbor · campaign | The Drowned Reliquary · action |
| [![Signal Harbor](docs/media/signalHarbor.webp)](docs/19-CAMPAIGN.md) | [![The Drowned Reliquary](docs/media/dungeon.webp)](docs/PRESETS.md#the-drowned-reliquary) |

Open **File → New Scene (Genres)** to choose one. **[Explore all 16 games and showcases →](docs/PRESETS.md)**

## Tools for your game

| Build | Included tools |
| --- | --- |
| Scenes and gameplay | Hierarchy, Inspector, gizmos, prefabs, **Tilemap2D Brush**, **UI Designer** (mobile/desktop preview frames), JavaScript scripts, controllers, navigation and Play/Stop |
| Code and IDE workflow | **Sync VS Code Types** (`nib.d.ts` + `jsconfig.json`), nested ES module hot-reload with **Auto-Reload Play**, clickable Console stack links, and **Live Play Script Inspector** |
| 2D and 3D graphics | WebGL2/WebGPU, sprites, bitmap fonts, **KTX2 compressed GPU textures**, PBR materials, shadows, terrain, foliage, effects and post-processing |
| Characters | GLB models, rigs/weights, clips, animation state graphs, explicit retargeting and two-bone IK |
| Physics and sound | Built-in simulation, bundled Rapier, spatial audio, music, mixer buses, ambient zones and iOS Safari touch audio unlock |
| Projects and delivery | Folder projects, backups/recovery, lightweight 2D/3D/full HTML & ZIP exports with mobile safe-area support, progressive level preloading, Windows Desktop installer + in-app updates, and 2D SDK Starter Kit |
| Optional AI authoring | A local MCP server with **66 MCP tools**; no AI account is required to use the editor |

See the [complete capabilities and limits](docs/13-CAPABILITIES.md) and [tested environments](docs/COMPATIBILITY.md).
Presets are starting points for your own game. Multiplayer/cloud services and native mobile app-store packaging are outside this release.

## Learn and publish

- **New to NIB?** [Meet the editor](docs/06-GETTING-STARTED.md), then [build Collect Three](docs/FIRST-GAME.md).
- **Writing gameplay?** Start with [game scripting](docs/SCRIPTING.md) and the [Signal Harbor tutorial](docs/19-CAMPAIGN.md).
- **Looking for a tool?** Use the [documentation index](docs/README.md).
- **Ready to share?** Follow [publishing and upgrades](docs/PUBLISHING.md).
- **Need help?** Ask in [Discussions](https://github.com/MooradXO/NIB-Editor/discussions), report bugs in [Issues](https://github.com/MooradXO/NIB-Editor/issues), or read [Support](SUPPORT.md).

## License and project status

NIB is proprietary; this public repository distributes documentation and compiled editor downloads.
Engine/editor source remains private. The [license](LICENSE) permits free game development and embedding
the runtime in your games; your original game code and content remain yours. No NIB splash screen is required.
Preserve required notices. Standalone engine/editor redistribution and rebranding need separate permission.

Read [release history](CHANGELOG.md), [security reporting](SECURITY.md), [third-party notices](THIRD-PARTY-LICENSES.txt)
and [screenshot credits](docs/MEDIA.md). Keep the editor and optional MCP services local to your machine.
