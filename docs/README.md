# NIB documentation

**NIB 1.3.1 · Stable release** · [Published downloads](https://github.com/MooradXO/NIB-Editor/releases/latest) · [Home](../README.md) · [Ask a question](https://github.com/MooradXO/NIB-Editor/discussions)

These guides accompany the 1.3.1 browser-editor build.

## Development and release channels

| Channel | Identity and documentation scope |
| --- | --- |
| Browser editor 1.3.1 | The compiled ZIP and matching guides distributed through [NIB-Editor](https://github.com/MooradXO/NIB-Editor/releases/tag/v1.3.1). See the [1.3.1 changelog](../CHANGELOG.md#131---2026-12-12). |
| Private main | The accepted source commit and CI identify the source build. Source/package instructions do not imply a public SDK. |
| Local desktop development | [NIB Desktop Development](DESKTOP-DEVELOPMENT.md), Windows x64, separate profile and signed development artifacts; no stable desktop installer is included in the browser ZIP. |

Record the source commit and artifact SHA-256 when qualifying a build. Building a
publication candidate does not upload it or change GitHub Latest. Historical 1.2.2, 1.2.1, 1.2.0, 1.1.0
and 1.0.1 downloads retain their original bytes. Measured coverage and remaining limits
are listed in [Compatibility](COMPATIBILITY.md#private-development-coverage).

## Build your first game

Build your first game, explore the examples, then use the reference for a particular tool.
These guides describe the downloadable Editor. No source checkout or public npm SDK is needed.

## Start here

1. [Install and launch](../GETTING_STARTED.md) — Node, the editor ZIP and common startup problems.
2. [Meet the editor](06-GETTING-STARTED.md) — panels, create/save/reopen, Play and exports.
3. [Your first game](FIRST-GAME.md) — build Collect Three from Empty 3D, add rules, win/lose/retry and a local best.
4. [Write game scripts](SCRIPTING.md) — lifecycle, parameters, input, entities, UI and cleanup.
5. [Explore the preset gallery](PRESETS.md) — ten games, seven showcases and two empty templates.

![NIB editor running Port Azure](https://raw.githubusercontent.com/MooradXO/NIB-Editor/main/docs/media/racing.webp)

## Build a game

| Task | Guide |
| --- | --- |
| Check whether NIB fits a project | [Capabilities and limits](13-CAPABILITIES.md) |
| Organize projects, assets, backups and levels | [Editor reference](04-EDITOR.md) |
| Import models and materials | [GLB and glTF](15-MODELS.md) |
| Build reusable effects | [Effect editor](09-EFFECTS.md) |
| Rig and animate characters | [Characters, graphs, retargeting and IK](10-CHARACTERS.md) |
| Add menus and buttons | [Game UI](14-GAME-UI.md) |
| Configure player controls | [Input, remapping, touch and gamepads](18-INPUT.md) |
| Make enemies navigate | [Navigation](16-NAVIGATION.md) |
| Add physical collision and movement | [Physics](17-PHYSICS.md) |
| Mix sound and ambience | [Audio](22-AUDIO.md) |
| Investigate slow frames | [Profiler](20-PROFILER.md) |
| Inspect asset sizes and loading | [Content loading](21-CONTENT-LOADING.md) |
| Learn from a complete campaign | [Signal Harbor](19-CAMPAIGN.md) |
| Adapt an arcade game | [Emberwatch](24-EMBERWATCH.md) |
| Package a Windows game | [Windows export](23-NATIVE-WINDOWS.md) |
| Connect an AI authoring client | [MCP setup](05-MCP-AI.md) and [all 91 MCP tools](../mcp/README.md) |

## Shipping and support

- [Compatibility and known limitations](COMPATIBILITY.md)
- [Publishing and upgrading](PUBLISHING.md)
- [Release history](../CHANGELOG.md)
- [License explained](12-LICENSING.md), [license text](../LICENSE), [third-party notices](../THIRD-PARTY-LICENSES.txt)
- [Questions and bug reports](../SUPPORT.md), [private security reports](../SECURITY.md)

Screenshots show real NIB scenes; [image provenance and attribution](MEDIA.md) explains their origin.
Guides are maintained after releases. The version shipped inside an older ZIP may have earlier wording.
