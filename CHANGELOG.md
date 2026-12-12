# Changelog

All notable public changes to NIB will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers
follow Semantic Versioning. The `0.y.z` line represents initial development.

## [Unreleased]

The separate Windows desktop application, project hub, draft recovery and signed
full-runtime update/rollback path remain development artifacts. They are not
included as a stable desktop installer in the browser-editor release. See
[desktop development](docs/DESKTOP-DEVELOPMENT.md) for qualification and limits.

## [1.3.1] - 2026-12-12

### Fixed

- **Windows Desktop (`nib://editor` Protocol Origin Check)**: replaced `.origin === 'nib://editor'` in `tools/desktop/main.mjs` with `isAllowedDesktopOrigin()` (`tools/desktop/paths.mjs`) comparing `protocol`, `hostname`, `port`, and empty credentials, fixing the Node.js WHATWG `new URL('nib://...').origin === 'null'` `403 Forbidden` failure during startup and `1.2.2 -> 1.3.1` in-app auto-updates.
- **Verification**: expanded `tests/integration/test-desktop-protocol-fetch.mjs` and verified live Electron startup + simulated trial update health check against the packaged Windows Desktop runtime.

## [1.3.0] - 2026-12-11

### Added

- **2D Studio Upgrade**: added `SpriteAnimator` grid clip helpers (`autoplay`, `start()`, `remove()`, `listClips()`, `setGridClip()`), the floating `SpriteAnimationEditor` UI panel, `Tilemap2D.animatedTiles` frame cycling, and `LightOccluder2D` shadow casting/occlusion for `Light2D` with per-frame occluder segment caching.
- **WebGPU Device-Lost Recovery**: added automatic WebGPU `device.lost` recovery (`autoRecoverDevice`, `WebGPUDevice.prototype.recreateDevice`), opt-in `autoRecoverWebGPU` across `CanvasGameRuntime` and `editor/export/runtimeController.js`, and editor recovery via `recoverEditorWebGPU`.
- **3D Worlds, Lighting & Water Authoring**: added `StaticBatcher`, `LightmapBaker`, and `Water3D` along with the dedicated `configure_water3d` MCP tool (bringing the registry to 91 MCP tools), plus AgX tonemapping (`tonemap: "agx"`) in 3D presets and `LightOccluder2D` shadows in 2D presets.
- **Visual Node Graphs & Prefab Variants**: added `ShaderGraph` + `ShaderGraphEditor`, `StateMachine` + `LogicGraphEditor`, and `Prefab` variant inheritance.
- **Procedural Audio, Data Tables & Camera Director**: added procedural `SfxSynth`, `DataTable` assets + editor, and `CameraDirector` camera sequencing.
- **AI-First Playtest, Visual Diff & Export Workflows**: added `simulate_input_playtest`, `ai_checkpoint_*`, `visualDiff` visual regression checks, and Static Web / PWA / Telegram Mini App export tooling (`395` headless regression tests + P0 checks).

### Fixed

- **Hardening & Protocol Stability**: switched Electron Desktop `nib://` routing to `isolated.protocol.handle`, guarded `autoRecoverWebGPU` against concurrent promise races, hardened `<dialog>` cleanup on close, and kept the `nib-runtime-2d.js` bundle under the `< 200,000 B` gzip budget.

## [1.2.2] - 2026-12-03

### Added

- **2D SDK Starter Packager (`npm run pack:sdk-starter`)**: builds a verified `NIB-<ver>-2D-SDK-Starter.zip` + `.sha256` pairing the compiled `@mooradxo/nib` tarball (`dist/` + `.d.ts` + licenses only, zero source/editor files) with `templates/starter-2d` and `jsconfig.json`.
- **External IDE Live-Reload & Live Play Script Inspector**: extended `editorProjectHotReload` to watch nested ES module paths (`Scripts/sub/mod.js`), added `Auto-Reload Play` debounced restart on disk save and `Sync VS Code Types` (`editorIdeSync.js` writing `nib.d.ts` and non-destructive `jsconfig.json`), upgraded `ConsolePanel` to auto-parse clickable `script.js:line` stack traces, and enabled live Play script field inspection & tweaking directly on running instances in `inspectorScript.js`.
- **Visual `Tilemap2D` Brush & Visual `GameUI` Designer**: added viewport `TilemapBrushTool` (`paint`, `erase`, `fill`, `pick`, brush size, 4-bit Auto-Tile, atomic Undo/Redo) and `UIDesignerTool` (click-select, drag, 8-handle resize with pivot preservation, grid snap, anchor presets, and responsive screen preview frames for Desktop 16:9, Mobile 9:16, Mobile 16:9, and Tablet 4:3).
- **Desktop Update Bundle Verifier & Mobile Runtime Hardening**: added `tools/desktop/verify-update-bundle.mjs` (`npm run check:desktop-update`) for Ed25519 full-update bundle qualification; added iOS Safari `touchstart`/`touchend` + 1-sample silent buffer `AudioManager` unlock, mobile `viewport-fit=cover` + `100dvh` + `overscroll-behavior: none` + `safe-area-inset-*` export hardening, and safe-area-aware responsive touch control placement in `InputOverlay`.
- **KTX2 Compressed GPU Textures (WebGL2 & WebGPU)**: added zero-dependency `KTX2Loader` (`parseKTX2`, `buildKTX2`, `queryCompressedTextureSupport`, `registerKTX2Transcoder`, `loadKTX2Texture`) and `Texture.setCompressedData()` supporting multi-mip BC1/BC3/BC7/ETC2/ASTC uploads across `WebGL2Device`, `WebGPUDevice`, and `WebGPUResourceLedger`, with safe RGBA8 fallback.
- **Background Level Preload & Progress Streaming**: added `levels.preload(id, { onProgress })`, `levels.isPreloaded(id)`, `levels.clearPreload(id?)`, and `levels.onProgress(listener)` to `LevelSession` (instant swap on `goto()` without rebuilding, full cancellation/disposal safety) and polished `levelLoadingUI`.

### Fixed

- **Documentation Accuracy**: updated outdated v1.1.0 capability limitations in `docs/COMPATIBILITY.md` and synchronized the MCP tool count in `tools/release/docs-README.md`.

## [1.2.1] - 2026-12-02

### Added

- **Modular lightweight runtime & export profiles**: split the export runtime into three attested minified profiles (`2d`, `3d`, and `full`) with automatic detection (`selectExportRuntimeProfile`) and explicit profile/module overrides (`runtimeProfile` / `modules`). Pure 2D exports exclude 3D rendering, WebGPU 3D pipelines, PostFX, Terrain/Foliage/Characters, and the 2.85 MB Rapier 3D WASM payload (~633 KB raw / ~192 KB gzip vs 5.64 MB raw / 1.83 MB gzip in 1.2.0). Added lightweight `Engine2D`, tree-shakeable `@mooradxo/nib/2d` subpath export (`sideEffects: false`), and `templates/starter-2d`.
- **Multi-file ES module scripting**: project scripts now support standard ES module `import` and `export` declarations (default, named, namespace, re-export, and side-effect imports across nested script paths, plus `'nib'` / `'@mooradxo/nib'` imports), per-scene singleton module caching, library-only helper modules, exact user-line runtime error attribution, and transitive export preflight validation — while keeping classic single-class scripts 100% backward compatible.
- **2D Pixel-Perfect rendering & fractional DPR support**: added `maxPixelRatio` configuration on WebGL2/WebGPU renderers, native DPR adoption in `Engine.applyQuality` when `scene.camera2d.pixelPerfect` is enabled, parity-safe integer physical-pixel projection (`computeCamera2DProjection`, `pixelPerfect`, `pixelSnap`, `integerScale`, `virtualWidth`, `virtualHeight`) eliminating sub-pixel shimmer on fractional DPR devices (e.g., Android 2.625), and matching `Renderer2D.screenToWorld` inversion.
- **Custom fonts, pixel-crisp text & `BitmapFont2D`**: wired `fontAsset` embedding and automatic `FontFace.load()` re-rasterization into `Text2D` and `Text3DSDF`, added `pixelCrisp` nearest-filtered rasterization to `Text2D`, and introduced GPU-batched `BitmapFont` / `BitmapFont2D` supporting fixed-grid sheets and AngelCode BMFont (`.fnt` text / JSON) with Unicode/CJK code-point maps and kerning.
- **CLDR pluralization**: upgraded `Localization.plural()` to use `Intl.PluralRules` (`zero`/`one`/`two`/`few`/`many`/`other`) with `pluralCategory()` helper and `LocalizedText` `count` support, covering Slavic 3-form locales (Russian, Ukrainian, Polish), Arabic, CJK, and English with zero external dependencies.
- **Tilemap2D & 2D texture filtering**: upgraded `Tilemap2D._draw` to O(visible) inverse-affine frustum culling with `margin`, `spacing`, and `uvInset` atlas metrics, and exposed `Texture Filter` (`linear`/`nearest`) and `Mipmaps` controls on `Sprite` and `Tilemap2D`.
- **Cross-browser verification**: added `npm run test:cross-browser` verifying real exported 2D HTML across Chromium desktop, Chromium Android mobile emulation (DPR 2.625), Firefox desktop, WebKit desktop (Safari engine), and WebKit iPhone mobile emulation (DPR 3.0).

### Fixed

- **Library bundle Rapier WASM decoupling**: removed accidental Vite inlining of Rapier 3D WASM base64 from `@mooradxo/nib` (`dist/nib.js`) via configurable `setRapierLoader` and clean external dynamic import.

## [1.2.0] - 2026-12-02

### Added

- **Rendering & WebGPU**: Cascaded Shadow Maps (CSM) for `DirectionalLight` and multi-shadow support for `SpotLight`; cross-backend `ShaderMaterial` (WebGL2 GLSL + WebGPU WGSL, 58/58 component support); box-projected local `EnvironmentProbe`; and per-object velocity buffers with Object Motion Blur.
- **AI, 2D & Physics**: 3D multi-floor `NavMesh` and `OffMeshLink`; 2D OBB/convex polygon colliders, `Joint2D`, layer masks, CCD, `Tilemap2D` with Autotile, and `Light2D`; plus 4-wheel Raycast `VehicleController`.
- **Animation & Characters**: multi-layer `AnimationGraph` with `BoneMask` and additive blending, `BlendTree1D` and `BlendTree2D`, automatic `CharacterRetarget` presets, and articulated `Ragdoll`.
- **UI, Assets, Save & Audio**: `.ttf`/`.woff2` font assets, 9-Slice scaling, Rich Text, `ProgressBar`/`Slider`/`Toggle`, World-Space 3D `UICanvas`, automatic `.gltf` to `.glb` packing and `Meshopt`/`Draco` decoding, `SaveManager`, and 3D raycast audio occlusion.
- **Prefabs, DX & MCP**: granular `prefabOverrides` with scene synchronization, `tools/generate-dts.mjs` (`nib.d.ts` generator with `static params` inference), Multi-Entity Inspector, smart Hierarchy search (`tag:`, `comp:`, `prefab:`), and 4 new MCP tools (`bake_navmesh`, `paint_tilemap`, `manage_prefab_overrides`, `generate_typescript_defs`, 66 MCP tools total).

### Fixed

- **Authoring, prefabs & history**: protect serialized component discriminators when overriding `data.type` fields, resolve multi-entity Inspector commands by stable entity ID across snapshot boundaries, handle all functional component descriptors without pausing the editor, prevent startup Project Hub timer races after manual dismissal, and coordinate explicit Save with background autosave while retaining external-drift `ERECOVERYCHANGED` protection.
- **Rendering, UI, audio & physics**: harden WebGL2/WebGPU CSM and SpotLight shadow atlases, local probe parallax, TAA cut reset, motion-blur offscreen/static isolation, HDRI async clear, per-axis texture wrap/sampler keys, Game UI font lifetime and Dropdown keyboard/gamepad activation, 3D audio occlusion with sensor bypass, retargeting finger aliases, and module step boundaries.
- **Adapters, packaging & tooling**: format numeric React/Vue/Svelte canvas length styles with `px` while preserving unitless CSS properties, include third-party `licenses/` in package freshness manifests, seal Block 4 compatibility fixtures, derive shader-permutation state bounds directly from the live RHI contract, and harden golden provenance/cleanup without relaxing strict thresholds.

### Compatibility and limits

- Back up projects and extract 1.2.0 into a separate folder before copying them.
  Test save/reopen and an independent game export before retiring the old installation.
  Corrected behavior and stricter validation can affect projects relying on defects
  or invalid data. See [upgrades](docs/PUBLISHING.md#upgrade-the-editor).
- The download remains a browser-editor ZIP requiring Node.js 22.12 or newer and
  desktop Chromium. A stable desktop installer is not part of this release.
- Hardware/browser coverage is scoped (Windows x64 / NVIDIA RTX 5060 Ti / Chrome & Edge);
  Linux/macOS desktop acceptance, physical touch/gamepad hardware, clean Windows VM,
  trusted Authenticode publisher signing, power-loss and physical VRAM checks are not
  implied. See [compatibility](docs/COMPATIBILITY.md).
- No multiplayer, cloud accounts, mobile/store services or public npm SDK are introduced.
  Previous 1.1.0 and 1.0.1 release archives, licenses and third-party notices remain available.

## [1.1.0] - 2026-10-17

### Changed

- Improve scene authoring, selection/history, Play/Stop, panel layouts, asset refresh,
  project transfers, external script conflicts, backup and recovery workflows.
- Extend the documented authoring workflows for materials, terrain and foliage,
  effects, rigs, animation graphs, retargeting, Timeline, game UI and localization.
- Improve runtime contracts for entities/components, scene transitions, cameras,
  input/actions, physics, navigation, animation, audio and resource ownership.
- Improve WebGL2/WebGPU rendering, HDRI refresh, shader boundaries, visibility,
  batching and effect lifecycle handling. Camera-only motion blur supports
  perspective views of depth-writing surfaces; independent object velocity is not computed.
- Improve model/asset import, standalone HTML and Web Project exports, native game
  packaging and optional MCP authoring. Preserve clear import/export failure reports.
- Refresh the built-in preset workflows and expand reference documentation with
  concrete supported scenarios, validation behavior and remaining limitations.
- Update qualified build dependencies and retain the free proprietary distribution
  model: compiled editor and embedded game runtime, with private source history.

### Compatibility and limits

- Back up projects and extract 1.1.0 into a separate folder before copying them.
  Test save/reopen and an independent game export before retiring the old installation.
  Corrected behavior and stricter validation can affect projects relying on defects
  or invalid data. See [upgrades](docs/PUBLISHING.md#upgrade-the-editor).
- The download remains a browser-editor ZIP requiring Node.js 22.12 or newer and
  desktop Chromium. A stable desktop installer is not part of this release.
- Hardware/browser coverage is scoped; Linux/macOS desktop acceptance, physical
  touch/gamepad coverage, clean Windows VM, power-loss and physical VRAM checks
  are not implied. See [compatibility](docs/COMPATIBILITY.md).
- No multiplayer, cloud accounts, mobile/store services or public npm SDK are introduced.
  Previous release archives, licenses and third-party notices remain available.

## [1.0.1] - 2026-10-06

### Fixed

- Protect project writes after ownership changes; keep scenes safe when deleting the active scene fails.
  Save authored Timeline poses, and preserve each surface in a brush stroke across multiple surfaces.
- Preserve unrelated settings in partial MCP edits, retain Redo after a no-op save, and leave history
  unchanged when replay fails. Legacy script APIs no longer require rewriting user strings or regular expressions.
- Apply Surface Paint changes to the material, bound console rows, and ignore stale texture/surface loads.
- Correct parented look-at and follow/chase cameras, reentrant once listeners, component destruction
  during startup, coincident-circle separation and raycasts from inside colliders. Collision callbacks
  may remove bodies without skipping unrelated live pairs.
- Deliver animation events across loop boundaries, pause Verlet ragdolls at zero game time, transform
  auto-rig normals correctly under nonuniform scale, honor disabled particle modules, and preserve edited
  Jungle Strike target positions. Orthographic picking now produces orthographic rays.
- Release owned skin textures and old instancing buffers, roll back failed WebGL allocations, restore
  2D drawing after depth-only materials, and set WebGPU blend constants. Correct HDR flame color,
  fixed-surface footprints and rare-color retention in retro palettes.
- Parse three/four/six/eight-digit hex colors, preserve arbitrary script/text strings in standalone HTML,
  reject oversized ZIP32 inputs, and validate HDR input before allocating decoded pixels. Exported scripts
  can resolve HDR assets through the runtime asset facade.
- Repair live MCP model fixtures, reject non-finite graphics verification results, and distinguish
  blocking backend incompatibility from custom-script advisories in regression tests.
- Update the development-only image tool dependency to sharp 0.35.5 to resolve its reported advisory.
- Qualify meshoptimizer 1.3.0, root build tooling Vite 8.3.2 and the Svelte starter plugin 7.3.1.
  Portable game exports and starters retain their separately qualified Vite 8.0.16 lock.

### Compatibility and limits

- Project and asset formats are unchanged. Back up projects and extract this release into a separate
  folder before copying them, as described in [the upgrade guide](docs/PUBLISHING.md).
- Corrected rendering, physics, animation and camera behavior can change the appearance or behavior
  of projects that relied on a defect. HDR flames now use the intended linear-light path; retune authored
  brightness if necessary. An animation update processes at most 32 loop intervals and 1,024 events.
- HDR input is limited to 8,192 pixels per side and 16,777,216 pixels total, further restricted by the
  GPU texture limit. Retained RGB32F panoramas count toward runtime texture budgets. Malformed,
  oversized or over-budget input fails explicitly. Static content reports exclude decoded HDR memory.
- ZIP32 supports at most 65,535 files and 65,535 UTF-8 bytes per filename; ZIP64 is not provided.
- RGB-only hex colors preserve existing alpha; RGBA forms set it. Invalid hex strings become black
  while preserving alpha. See [the engine reference](docs/03-ENGINE.md) for the color contract.
- No new multiplayer, cloud or platform services are introduced. License and private-source policy remain unchanged.

### Documentation

- Include the illustrated editor tour, first-game tutorial, scripting reference, full preset gallery,
  compatibility matrix, publishing/upgrade guide and complete MCP command catalog.
- Document HDR limits, memory accounting and the corrected color/graphics behavior.

## [1.0.0] - 2026-10-01

### Added

- Ten complete small game presets with authored art, sound, objectives and replay: Port Azure,
  Relay Foundry, Emberwatch, The Velvet Table, Tinker Yard, Emerald Reach, The Drowned Reliquary,
  Courier's Wake, The Last Shift and Signal Harbor. Six rendering/animation showcases accompany them.
- Multi-level game exports, cancellable content loading, authored Game UI, input remapping,
  gamepad/touch actions, verified project backups and recovery.
- Animation state graphs, explicit character retargeting and manual two-bone IK; expanded glTF
  import diagnostics, morph targets, cubic animation, navigation and character physics.
- Separate CPU/GPU profiling, content budgets, streamed audio through the mixer and ambient-zone
  authoring. Optional Windows x64 packaging for exported games with a pinned Electron runtime.
- The reviewed Blade Showcase models in the compiled editor, with confirmed provenance and notices.

### Fixed

- Project-file failure recovery, resource rollback, literal imported UI text, trail sampling,
  partial fog updates, stale LOD/GPU work and scene/project-watch lifetime ownership.
- Preset FPS controls, skeletal animation, material loading and procedural texture cleanup.
- Signal Harbor now creates an ordinary undoable scene without new project folders or editor
  reloads. Its five bundled levels survive project save/reopen and both web exports.
- Cross-platform watcher regression coverage counts server-owned recursive watchers consistently
  on Windows and Linux.

### Changed

- Publish the stable compiled editor as version 1.0.0. Runtime and MCP report the same version.
- Refresh packaged and public setup/capability documentation to match the current editor.
  The source remains private, the npm package remains private and license terms are unchanged.
- Existing project formats and the two empty starting templates are retained. WebGPU remains
  device-dependent; qualify exported games on target hardware. Mobile/store packaging, built-in
  multiplayer/cloud services and automatic anatomical retargeting are outside this release.

## [1.0.0-rc.2] - 2026-09-25

### Fixed

- Missing/old Node now produces a readable first-launch error. Windows preserves the error and
  exit status; startup works from an installation path containing spaces without source dependencies.
- Surface Paint retains custom normal-map references through save/reload and includes them in exports.
- MCP project-file writes reject Windows aliases of the managed manifest and active scene.

### Documentation

- Explain complete 2D/3D game workflows across gameplay, graphics, physics, audio, worlds,
  animation and export, with a capability guide and explicit limits.
- Add Node installation/PATH troubleshooting and distinguish editor setup from exported-project builds.
- Correct source SDK availability and Blade Showcase provenance. License terms are unchanged.

## [1.0.0-rc.1] - 2026-09-24

### Added

- Native reusable effect resources, prepared effect-package imports, texture/audio dependencies,
  layered editing with sliders and curves, and shared editor/MCP authoring commands.
- Persistent character rigs and weights, editable animation clips, timed effect/audio events,
  and resource Undo/Redo across save/reopen, Play and standalone exports.
- A separately compiled editor candidate with a local server, optional MCP, a playable 2D sample,
  guided setup and both game export targets. It runs without an engine checkout or npm install.
- Full-history, current-file and release-archive Gitleaks scans, with a generated detection canary,
  pinned scanner checksums, distribution boundary checks and isolated browser acceptance.

### Changed

- The source npm package is private to prevent accidental publication. Source remains private.
- Murad Mammadov is the identified rights holder. The NIB Free Use and Game Distribution License
  permits free game development and embedded-runtime distribution while reserving the engine/editor.
  Earlier grants and third-party licenses remain unaffected.
- The editor archive excludes source maps, paid Epic assets and Blade Showcase models whose
  generation-plan provenance still needs confirmation. Existing user project formats are retained.

### Fixed

- Animation-cue cleanup when changing clips while paused and framing of small character previews.
- Missing documentation targets in the compiled editor archive and unnecessary favicon requests
  from exported games.

## Internal RC preparation - 2026-08-17

### Added

- Restored the English Blade Showcase preset with three optimized, provenance-recorded katana models.
- Added WebGPU Renderer2D parity for world sprites, pure 2D scenes, particles, text, and screen-space HUD.
- Added exact WebGPU sprite blend mappings, dynamic texture updates, and generated mip chains.
- Added native WGSL selection outlines for static and skinned meshes.
- Added native equirectangular HDRI sky and IBL publication for WebGPU editor and export paths.
- Added serialized cross-backend material state, SurfacePaint layers, normal and roughness maps,
  generated mip chains, textured trails, soft particles/flame, and per-instance tint on WebGPU.
- Added camera-scoped frustum culling, durable LOD recipes with hysteresis, conservative animated
  bounds, and shadow-pass retention for off-camera casters across WebGL2 and WebGPU.
- Added fail-closed project compatibility contracts for component schemas, saved properties, and
  required assets before WebGPU editor Play and exported runtime startup.

### Changed

- Promoted the locally verified engine to a release-candidate version without publishing it.
- Blade Showcase exports now package their models in both Single HTML and Standalone project output,
  avoiding machine-local model requests and `file:` origin failures.
- Renderer2D now uses a backend-neutral batching facade while preserving the existing WebGL2 driver.
- Editor, export, starter, and runtime compatibility policy no longer reject supported 2D/HUD content.
- WebGPU HDRI failures now rebuild editor/export/runtime owners on a fresh WebGL2 canvas with an explicit reason.
- Material render state now preserves blend, depth-test, depth-write, color-write, vertex-color,
  texture-sampling, and physical-lobe fields through editor save/reload, Play, and export.
- WebGPU draw planning now applies the same visibility and LOD contract as WebGL2 while keeping
  camera culling independent from shadow visibility.

## [0.1.0] - 2026-07-19

### Added

- Browser-based 2D and 3D engine runtime.
- Visual editor with scene hierarchy, inspector, asset browser, script editing, play mode, and
  export workflows.
- WebGL2 production backend and explicitly gated WebGPU pilot.
- React, Vue, and Svelte adapters.
- MCP server and authenticated loopback editor bridge.
- Headless regression, P0 integration, syntax, documentation, export, and package checks.
- Fail-closed public-repository boundary validation.
- GitHub issue templates, pull-request template, and continuous integration workflow.

### Changed

- Public-facing product name normalized to NIB while historical package and API identifiers remain
  available for backward compatibility.
- Public documentation and repository text converted to English.
- Documentation tests made self-contained.

### Removed

- Unverified binary demo asset packs and generated verification artifacts from the initial
  repository candidate. Optional packs may return only with complete provenance and license data.

### Security

- Added checks for private paths, local absolute paths, literal Cyrillic, generated artifacts,
  sensitive filenames, symlinks, unclassified examples, and oversized files.
