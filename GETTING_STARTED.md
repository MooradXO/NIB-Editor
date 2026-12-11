# Getting started with NIB Editor

NIB is distributed in four ways on [Releases](https://github.com/MooradXO/NIB-Editor/releases):

1. **Windows Desktop Installer (`NIB-<version>-Windows-x64-Setup.exe`)** — recommended on Windows (no Node.js required, includes built-in updates).
2. **Browser Editor Archive (`NIB-<version>.zip`)** — runs in desktop Chromium on Windows, macOS, and Linux with Node.js 22.12+.
3. **2D SDK Starter Kit (`NIB-<version>-2D-SDK-Starter.zip`)** — standalone Vite + JS/TS starter for code-first 2D games without the visual editor.
4. **3D SDK Starter Kit (`NIB-<version>-3D-SDK-Starter.zip`)** — standalone Vite + JS/TS starter for code-first 3D games without the visual editor.

Do not choose GitHub's automatic **Source code** ZIP — it only contains this documentation repository, not the editor.

## Option 1 — Windows Desktop Installer (Recommended on Windows)

1. Download **`NIB-<version>-Windows-x64-Setup.exe`** from [Releases](https://github.com/MooradXO/NIB-Editor/releases/latest) (compare with its `.sha256` file if desired).
2. Run the installer. **No separate Node.js, npm, Python, or terminal window is required.**
   - *SmartScreen note:* The installer currently uses a self-signed certificate rather than a commercial EV certificate. If Windows SmartScreen shows *"Windows protected your PC"*, click **More info → Run anyway**.
3. Launch **NIB** from the Start Menu or Desktop shortcut.
4. **Updating later:** Open **Updates → Check for updates** in the top menu bar (or keep **Check automatically** enabled). Updates are verified with the pinned Ed25519 key, back up your projects automatically, and support returning to the previous version via **Updates → Return to previous version…**.

## Option 2 — Browser Editor Archive (Windows, macOS, Linux)

### Install the one prerequisite

Install **[Node.js 24 LTS](https://nodejs.org/en/download)** with its operating-system installer.
On Windows, leave **Add to PATH** enabled. NIB Editor requires **Node.js 22.12 or newer**; Node 20
does not meet the editor-distribution requirement. npm is supplied by the normal Node installer.

Close and reopen PowerShell or Command Prompt after installation, then run:

```text
node --version
npm --version
```

If either command is not recognized, Node/npm is absent from that terminal's PATH. Reopen it after
repairing the Node installation. If necessary, sign out and back in so File Explorer also receives
the new PATH. Changing NIB files or running `npm install` inside NIB will not fix a missing Node command.

### Extract and start the editor

1. Download the **NIB-<version>.zip** asset from [Releases](https://github.com/MooradXO/NIB-Editor/releases).
   Compare the archive with its published SHA-256 if needed.
2. Extract the entire archive to a writable folder. Do not launch files from inside the ZIP.
3. On Windows, double-click `start.bat`. The launcher explains missing/old Node and keeps an error
   visible. On macOS/Linux, run `sh start.sh` from the extracted folder.
4. Alternatively, open a terminal in the folder containing `package.json` and run `npm start`.
   If PowerShell blocks `npm.ps1`, use `npm.cmd start`; no system execution-policy change is needed.
   You can also run `node tools/start-editor.cjs` directly.
5. Keep that terminal open and visit [the editor](http://localhost:8670/editor/).
   The [local guide](http://localhost:8670/help.html) and [2D sample](http://localhost:8670/examples/demo2d/)
   become available after the server starts.

**Do not run `npm install` or build the engine to use this archive.** Its runtime dependencies are
already bundled. Node runs the local development server; it is not an installation requirement for
players opening a hosted exported game.

## Option 3 — 2D SDK Starter Kit (Code-First Vite + JS/TS)

1. Download **`NIB-<version>-2D-SDK-Starter.zip`** from [Releases](https://github.com/MooradXO/NIB-Editor/releases/latest) and extract it.
2. Run `npm install` followed by `npm run dev` (or `npm run build` for production).
3. Import the lightweight 2D runtime directly from `@mooradxo/nib/2d` with full TypeScript / VS Code IntelliSense support.

## Option 4 — 3D SDK Starter Kit (Code-First Vite + JS/TS)

1. Download **`NIB-<version>-3D-SDK-Starter.zip`** from [Releases](https://github.com/MooradXO/NIB-Editor/releases/latest) and extract it.
2. Run `npm install` followed by `npm run dev` (or `npm run build` for production).
3. Import the compiled 3D runtime directly from `@mooradxo/nib` with full TypeScript / VS Code IntelliSense support.

## Make, save and test a game

Follow [Meet the editor](docs/06-GETTING-STARTED.md) for a panel tour, then
[build your first complete game](docs/FIRST-GAME.md). Browse [all presets](docs/PRESETS.md) for examples.

1. Choose **Project → Create Project…** and enter a game name. Folder projects are saved under your
   projects directory (inside the application-data folder on Desktop, or `projects/` in the browser archive).
2. Choose **+ Add → Box**. Select **Cube** in Hierarchy and change its position in Inspector.
3. Choose **File → Save Project**, wait for **Project saved**, close and reopen the project, and
   confirm the change survived.
4. For a playable starting point choose **File → New Scene (Genres)…**. Try **Racing**,
   **FPS Shooter**, **Top-Down Arcade**, **Signal Harbor**, **Storm Labyrinth**, or **Neon Frontier**.
   Save existing work before replacing a scene. See [capabilities](docs/13-CAPABILITIES.md) for the wider set of tools.
5. Press **Play** to test and **Stop** to return to editing. While Play is running, you can inspect and tweak
   live script fields in the Inspector without mutating your saved scene.
6. Use the **Tilemap2D Brush** (`🧱`) and **UI Designer** (`📐`) toolbar tools for visual 2D level painting and
   responsive HUD layout, and click **Sync VS Code Types** in Script Editor for full IntelliSense in external IDEs.

[Effects](docs/09-EFFECTS.md) explains reusable effects; [characters](docs/10-CHARACTERS.md) covers
rigs, weights and animation. The [MCP guide](docs/05-MCP-AI.md) is optional: you can use the editor
without an AI account or MCP client.

## Export your game

Stop Play and choose **File → Export Game (Single HTML)**. Test the downloaded HTML independently.
Pure 2D projects automatically use the lightweight 2D runtime profile (~193 KB gzip) with
mobile safe-area layout and iOS touch audio unlock. Browser audio may need a click or tap before it starts.

For **Export Game (Web Project .zip)**, extract the exported game into its own folder. This build
workflow, unlike editor installation, needs npm dependencies:

```text
npm install --global npm@11.12.1
npm ci
npm run build
```

Use `npm.cmd` in PowerShell if required. Deploy the resulting `dist/` folder to a static web host,
and test it there. Preserve generated legal notices and check rights to your imported assets.
Exports include all folder-project levels and any scene-bundled supporting levels. Folder-project
exports start at the configured start scene; Play starts the scene currently open in the editor.
Signal Harbor includes its menu, three relays and ending even in a browser-storage project.

For an optional Windows x64 desktop game, package the Single HTML export with the included
command-line tool. See [Windows game packaging](docs/23-NATIVE-WINDOWS.md) for the pinned runtime,
offline build option, local saves and distribution limits.

## Troubleshooting and upgrades

| Symptom | Action |
|---|---|
| Windows SmartScreen warns on Setup `.exe` | Click **More info → Run anyway** (self-signed preview build; verify with `.sha256`). |
| `ERR_NETWORK_ACCESS_DENIED` on `127.0.0.1` | A local firewall, VPN, or security filter blocked loopback traffic; allow NIB / Chromium loopback access and restart. |
| `node` / `npm` is not recognized | Install/repair Node with PATH enabled, reopen the terminal, and verify the two version commands above. |
| Unsupported Node version | Install Node 24 LTS. Verify the new terminal finds that version. |
| `package.json` or `tools/dev-server.mjs` is missing | Extract the complete named editor archive; run from its installation folder. |
| PowerShell refuses `npm.ps1` | Use `npm.cmd start` or `start.bat`. |
| Port 8670 is occupied | Use another local port, for example PowerShell: `$env:NIB_PORT='8671'` then `npm.cmd start`. Open that port in the browser; MCP allowed origins must match it. |
| Blank viewport / GPU error | Use desktop Chromium, check the console and graphics driver, and try WebGL2. |
| Saving fails / project is read-only | Keep the server running, check folder write access, and check whether another tab owns the project lock. |
| Export reports missing resources | Restore or replace the listed assets/scripts before retrying. |

On **Windows Desktop**, upgrade via **Updates → Check for updates** — projects are stored outside the installation
folder and backed up automatically before applying updates. For the **Browser Editor ZIP**, close the project
cleanly, back up **projects/** outside the installation, extract the new version into a separate folder, copy your
projects into it, and verify save/reopen before discarding the old installation.

Keep the editor and MCP on your own machine; do not expose their ports to the internet. Share the
exported game with players. Report problems with the NIB version, browser, backend and reproduction
steps through [Support](SUPPORT.md).
