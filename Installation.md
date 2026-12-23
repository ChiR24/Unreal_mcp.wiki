<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/installation-night.webp"><source type="video/mp4" srcset="assets/pages/installation-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/installation-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/installation-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/installation-day.avif"><source type="image/avif" srcset="assets/pages/installation-day.avif"><img src="assets/pages/installation-day.webp" alt="DROP IT IN. The O, the plugin, is red and comes down on two ropes into the place marked for it between the other letters." width="100%"></picture></p>

At the end of this page the **EngineWire** plugin is loaded in your editor, and the status bar at the bottom right reads **`MCP :3000`**. There are four ways to get it there. Connecting an AI comes next, in [Connecting Clients](Connecting-Clients).

<p><a href="#option-a-fab"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/installation-1-night.avif"><img src="assets/streets/installation-1-day.avif" alt="Fab: prebuilt, no compiler" width="25%" align="top"></picture></a><a href="#option-b-release-archive"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/installation-2-night.avif"><img src="assets/streets/installation-2-day.avif" alt="Zip: a release archive" width="25%" align="top"></picture></a><a href="#option-c-prebuilt-binaries"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/installation-3-night.avif"><img src="assets/streets/installation-3-day.avif" alt="Binaries: build once, share" width="25%" align="top"></picture></a><a href="#option-d-from-a-clone-of-the-repository"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/installation-4-night.avif"><img src="assets/streets/installation-4-day.avif" alt="Clone: the newest code" width="25%" align="top"></picture></a></p>

**On this page** · [Requirements](#requirements) · [Get the plugin](#get-the-plugin) · [First build](#first-build) · [Engine plugins](#engine-plugins-it-uses) · [Bridge plugins](#bridge-plugins) · [Versions](#server-and-plugin-versions) · [Updating](#updating) · [Removing](#removing)

## Requirements

| You need | Details |
| --- | --- |
| **Unreal Engine** | 5.0 to 5.9 |
| **A platform** | Windows (Win64), macOS or Linux. The plugin is editor-only and never ships in your game. |
| **A project** | Any project with [Fab](#option-a-fab), Blueprint-only included. Building from source needs one with C++ code; Blueprint-only projects can also use [prebuilt binaries](#option-c-prebuilt-binaries). |
| **A compiler** | Only to build from source: the toolchain your engine version expects, Visual Studio or Rider on Windows, Xcode on macOS, clang on Linux. Unreal 5.9 refuses MSVC 14.51 and the first builds of 14.50 and 14.44: use 14.50.35723 or 14.44.35211, or a later build of either. |
| **Node.js** | 20.19 or later, **only** for the stdio route. The native HTTP route needs no Node.js. |

> [!NOTE]
> The plugin guards version-specific engine APIs for every minor from 5.0 to 5.9, and day-to-day testing happens on the newest engines. If it fails to compile on your version, [open an issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) with the build log; that's treated as a bug.

## Get the plugin

| Take | When | You need a compiler |
| --- | --- | :---: |
| [**Fab**](#option-a-fab) | You want it to work with the fewest steps. Prebuilt for UE 5.0 to 5.9, Blueprint-only projects included. | no |
| [**The release archive**](#option-b-release-archive) | You want the newest beta, or the bridge plugins. Unreal builds it once. | yes |
| [**Prebuilt binaries**](#option-c-prebuilt-binaries) | A team shares one build, and only one of you has a compiler. | once |
| [**A clone**](#option-d-from-a-clone-of-the-repository) | You contribute, or want the latest `dev` code with a `git pull`. | yes |

### Option A: Fab

[EngineWire on Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc) carries the plugin prebuilt, for Windows and macOS: 0.6.0 for engines 5.0 to 5.8, and 0.6.1 for 5.0 to 5.9 once the listing shows it. It leaves out the [bridge plugins](#bridge-plugins); everything else is in it.

1. Get EngineWire on Fab, then open the Epic Games Launcher.
2. In **Unreal Engine › Library › Fab Library**, find **EngineWire** and click **Install to Engine** for your engine version.
3. Open your project, enable **EngineWire** in **Edit › Plugins**, and restart the editor. Fab installs it as an engine plugin, so nothing is copied into the project and nothing is compiled.
4. The status bar at the bottom right should read **`MCP :3000`**. If it reads **`MCP off`** (the 0.6.0 Fab build came that way), tick **Enable Native MCP Server** in **Edit › Project Settings › Plugins › EngineWire › Native MCP**, and restart the editor once more.

> [!NOTE]
> Fab updates follow Epic's review, so the Fab build can trail the newest [release](https://github.com/ChiR24/Unreal_mcp/releases).

### Option B: release archive

Each [release](https://github.com/ChiR24/Unreal_mcp/releases) ships `EngineWire-plugin-<version>.zip` (and `.tar.gz`). The archive holds the plugin's source, with no `Binaries/` or `Intermediate/`, and the OR-Tools solver libraries its layout engine loads, for every platform.

1. Open the newest **0.6.1 beta** (marked Pre-release), the one this wiki describes, or the stable **0.6.0** (marked Latest), and download the plugin zip.
2. Inside is a `plugins/` folder with `EngineWire` and, in the betas, its 16 [bridge plugins](#bridge-plugins). Copy those folders to `<YourProject>/Plugins/`.
3. Open the project and let Unreal build it: [First build](#first-build).

`EngineWireRuntime-plugin-<version>.zip` beside it is a separate, opt-in plugin for reading a running Development or Test game and pressing its keys; you don't need it to use the editor ([its README](https://github.com/ChiR24/Unreal_mcp/blob/dev/plugins/EngineWireRuntime/README.md)).

> [!NOTE]
> Releases up to `0.6.0-beta-e` name the plugin `McpAutomationBridge`: the archive is `McpAutomationBridge-plugin-<version>.zip` and the folder `McpAutomationBridge`. From `0.6.0-beta-f` on it is EngineWire. Already have the old folder? [Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire) covers the switch.

> [!TIP]
> On 0.5.30 instead? Take the `v0.5.30` release and follow its own README. This wiki describes 0.6.

### Option C: prebuilt binaries

On a machine with the engine and a compiler, build the plugin once:

```bash
node scripts/package-plugin.mjs "C:/Program Files/Epic Games/UE_5.7"
```

The script runs RunUAT `BuildPlugin` and writes `build/EngineWire-v<version>-UE5.7-<Platform>.zip` plus a SHA-256 manifest. Unzip it into `<YourProject>/Plugins/` on each target machine. No compiler is needed there.

> [!WARNING]
> Binaries only work with the engine minor and platform they were built for. A 5.7 Win64 build won't load in 5.6, in 5.8 or 5.9, or on macOS.

On Windows, if RunUAT trips over long paths, point `MCP_PACKAGE_STAGING_ROOT` at a short folder such as `X:\t`.

### Option D: from a clone of the repository

```bash
git clone https://github.com/ChiR24/Unreal_mcp.git
```

The default branch, `dev`, carries the newest code, ahead of the newest beta; the repository's README describes it. The layout engine loads the OR-Tools libraries on first use, and a clone does not carry them: fetch them once with `npm run ortools:fetch` (Node.js only, nothing to install). The plugin builds without them, and the layout actions then answer that OR-Tools could not be loaded.

Then either **copy** the plugin with the sync script:

```bash
cd Unreal_mcp
node scripts/sync-mcp-plugin.js --project "C:/Path/To/MyGame/Plugins" --clean-project
```

`--clean-project` removes the old copy first, and `--help` lists the rest (`--engine`, `--dry-run`, `--clean-engine`). The script copies `EngineWire` alone. Copy the [bridge plugins](#bridge-plugins) you want next to it, or use the route below, which sees them all.

Or **reference it in place**, so a `git pull` updates the plugin without copying. Add the repository's `plugins` folder to your `.uproject`:

```json
{
  "AdditionalPluginDirectories": [
    "C:/Path/To/Unreal_mcp/plugins"
  ]
}
```

## First build

A Fab install has nothing to build: skip to the checkpoint. From source, open the `.uproject`. Unreal sees the new plugin source and asks to rebuild the missing modules: answer **Yes**.

| You see | Do this |
| --- | --- |
| *"Missing Modules … Engine modules cannot be compiled at runtime. Please build through your IDE."* | Generate project files (right-click the `.uproject` › **Generate Visual Studio project files**, or your IDE's equivalent), build the `Editor` target once, then reopen the project |
| *"Plugin 'EngineWire' failed to load"* on the very first open | Close the editor and open the project again. It loads once the build has finished. |
| No code target to compile into | The project is Blueprint-only. Install from [Fab](#option-a-fab), add a class through **Tools › New C++ Class**, or use [prebuilt binaries](#option-c-prebuilt-binaries). |

**Checkpoint.** The status bar at the bottom right of the level editor shows **`MCP :3000 (0)`**: the native HTTP server is on by default. **`MCP off`** means **Enable Native MCP Server** is off. Clicking it opens the plugin settings.

## Engine plugins it uses

EngineWire declares its engine-plugin dependencies in its `.uplugin`, so Unreal enables them together with it. You normally don't enable anything by hand.

**Always on with EngineWire:** Python Editor Script Plugin · Editor Scripting Utilities · Niagara · Gameplay Abilities · Smart Objects · Movie Render Pipeline · Movie Pipeline Mask Render Pass · Takes · MetaSound

**Optional:** used when present, skipped when not.

| Engine plugin | Unlocks |
| --- | --- |
| Level Sequence Editor, Electra Player | Sequencer, media playback (`manage_sequence`) |
| Control Rig, RigVM, IK Rig, Animation Data | Control Rig and IK authoring (`animation_physics`) |
| Chaos Vehicles, Chaos Cloth | Vehicles and cloth (`animation_physics`) |
| Niagara Editor | Niagara system and emitter authoring (`manage_effect`) |
| Behavior Tree Editor, Environment Query Editor, StateTree, Gameplay State Tree, Property Binding Utils, Mass Gameplay | Behavior Trees, EQS, State Trees (`manage_ai`). The `component` and `ai` State Tree schemas come from Gameplay State Tree. |
| Geometry Scripting, Geometry Processing, Mesh Modeling Toolset | Procedural meshes (`manage_geometry`). Catmull-Clark, Loop and bilinear subdivision need Mesh Modeling Toolset. |
| Procedural Mesh Component | Procedural terrain (`build_environment` `create_procedural_terrain`) |
| PCG | PCG graphs (`manage_pcg`), in a module of its own that loads only where the PCG plugin is on |
| Synthesis | Source effect presets (`manage_audio`) |
| Enhanced Input | Input actions and mapping contexts (`manage_networking`) |
| Online Subsystem, Online Subsystem Utils | Sessions and LAN play (`manage_networking`) |
| Interchange, Interchange OpenUSD | Asset import and export |
| Data Validation | Validation, with `lint_blueprint`'s rules as a validator |
| Game Features, Data Registry | Game feature plugins (`system_control`, through a bridge) and data registries (`manage_asset`), where the project turns them on |
| Fab, Bridge | Fab asset library access (optional module `EngineWireFab`) |

Other engine plugins (Water, Iris, Online Services, Chooser, Pose Search, Model View ViewModel and more) are reached by name, so EngineWire does not list them. An action whose plugin is off is refused with a code that names it, such as `WATER_PLUGIN_NOT_ENABLED`, and everything else keeps working. `search` and `describe` list what a capability needs under `availability.requiredPlugins`.

### Bridge plugins

Some actions have to link an engine plugin that most projects leave off. Each such engine plugin has a small bridge plugin of EngineWire's own, in the `EngineWire<Name>` folder beside `EngineWire`, off by default. `system_control` `enable_plugin` on the engine plugin (DMXEngine, for example) turns its bridge on too, from the next editor start.

| Bridge | Engine plugin | What it adds |
| --- | --- | --- |
| `EngineWireChaosCache` | Chaos Caching | Simulation caches: record, verify, compare |
| `EngineWireCloth` | Chaos Cloth Asset, Chaos Cloth, Chaos Cloth Asset Dataflow Nodes | Cloth assets and Dataflow cloth |
| `EngineWireDMX` | DMX Engine, DMX Protocol | Fixtures patched and checked |
| `EngineWireEpicMcp` | Model Context Protocol, Toolset Registry (UE 5.8 and later) | EngineWire as a toolset in Epic's own registry |
| `EngineWireFlesh` | Chaos Flesh, Tet Meshing | Flesh assets |
| `EngineWireGameFeatures` | Game Features | Game feature plugins: listed, switched, made |
| `EngineWireGroom` | Hair Strands | Grooms and their bindings |
| `EngineWireLiveLink` | Live Link | Subjects bound to a sequence and checked |
| `EngineWireMutable` | Mutable | Customizable objects |
| `EngineWireNDisplay` | nDisplay | Display configurations |
| `EngineWirePlanarCut` | Planar Cut | Voronoi cuts for `make_destructible` |
| `EngineWireRigLogic` | RigLogic, DNA Calib, MetaHuman SDK, MetaHuman Core Tech | MetaHuman face rigs and performances |
| `EngineWireTextureGraph` | Texture Graph | `compile_texture_graph` |
| `EngineWireUSD` | USD Core | `verify_usd` |
| `EngineWireUSDStage` | USD Importer | USD stages opened and kept in sync |
| `EngineWireZoneGraph` | ZoneGraph (Mass for the agents) | Lanes, traffic and lane agents |

While a bridge is off its actions answer `<NAME>_NOT_BUILT`, such as `DMX_NOT_BUILT`, or `<PLUGIN>_PLUGIN_NOT_ENABLED` where the engine plugin itself is off.

## Server and plugin versions

The stdio server is a thin relay to the plugin's native server, so the current npm package works with any 0.6 plugin, the Fab build included. A 0.5.30 plugin serves 23 separate tools instead of `unreal`, and an earlier one has no native server at all, so update an older plugin first. The plugin's version is shown in **Edit › Plugins** and in `EngineWire.uplugin` (`VersionName`).

## Updating

A Fab install updates through the Epic Games Launcher. From source:

1. Close the editor.
2. Replace the `<YourProject>/Plugins/EngineWire*` folders with the new version, or `git pull` if you referenced a clone.
3. Optionally delete the plugin's `Binaries/` and `Intermediate/` folders to force a clean build.
4. Open the project and let it rebuild.

Your settings (in `Config/DefaultGame.ini`) and capability token (in `Saved/MCP/`) survive updates. Updating from a `McpAutomationBridge` folder takes two extra steps: [Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire).

## Removing

1. Delete the `<YourProject>/Plugins/EngineWire*` folders, or for a Fab install, disable EngineWire in **Edit › Plugins**.
2. Remove the `[/Script/EngineWire.EngineWireSettings]` section from `Config/DefaultGame.ini`, and an old `[/Script/McpAutomationBridge.McpAutomationBridgeSettings]` section if there is one.
3. Delete `Saved/MCP/` if you want the token gone too.
4. Remove the server entry from your MCP clients.

<p align="center"><a href="Connecting-Clients"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/connecting-night.avif"><source type="image/avif" srcset="assets/pages/connecting-day.avif"><img src="assets/pages/connecting-day.webp" alt="Next: Connecting Clients" width="56%"></picture></a></p>

<p align="center"><a href="Quick-Start">← Quick Start</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Connecting-Clients">Connecting Clients →</a></p>
