<p align="center"><img src="assets/headers/Installation.svg" alt="Get started · Installation: add the plugin, build once" width="100%"></p>

Getting the **EngineWire** plugin into your project: from Fab, prebuilt, or from source. Connecting an AI client comes next, in [🔌 Connecting Clients](Connecting-Clients).

**On this page** · [Requirements](#requirements) · [Get the plugin](#get-the-plugin) · [First build](#first-build) · [Engine plugins](#engine-plugins-it-uses) · [Versions](#server-and-plugin-versions) · [Updating](#updating) · [Removing](#removing)

## Requirements

| Requirement | Detail |
| --- | --- |
| 🎮 **Unreal Engine** | 5.0 to 5.8 |
| 💻 **Platforms** | Windows (Win64), macOS, Linux. The plugin is editor-only and never ships in your game. |
| 🧱 **Project** | Any project with [Fab](#option-a-fab), Blueprint-only included. Building from source needs one with C++ code; Blueprint-only projects can also use [prebuilt binaries](#option-c-prebuilt-binaries). |
| 🔧 **Compiler** | Only to build from source: the toolchain your engine version expects, Visual Studio or Rider on Windows, Xcode on macOS, clang on Linux |
| 🟩 **Node.js** | 20.19 or later, **only** for the stdio route. The native HTTP route needs no Node.js. |

> [!NOTE]
> The plugin guards version-specific engine APIs for every minor from 5.0 to 5.8, and day-to-day testing happens on the newest engines. If it fails to compile on your version, [open an issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) with the build log; that's treated as a bug.

## Get the plugin

<table>
<tr>
<td width="50%" valign="top">

**🛒 [Fab](#option-a-fab)**<br>
Prebuilt for UE 5.0 to 5.8, installed from the Epic Games Launcher. No compiler, Blueprint-only projects included. The easiest choice.

</td>
<td width="50%" valign="top">

**📦 [Release archive](#option-b-release-archive)**<br>
Download a zip, copy one folder, let Unreal build it.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🧱 [Prebuilt binaries](#option-c-prebuilt-binaries)**<br>
Compile once, share with a team that has no compiler.

</td>
<td width="50%" valign="top">

**🌿 [From a clone](#option-d-from-a-clone-of-the-repository)**<br>
The latest `dev` code, updated with `git pull`. For contributors and early adopters.

</td>
</tr>
</table>

### Option A: Fab

[EngineWire on Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc) carries the plugin prebuilt for every engine from 5.0 to 5.8.

1. Get EngineWire on Fab, then open the Epic Games Launcher.
2. In **Unreal Engine › Library › Fab Library**, find **EngineWire** and click **Install to Engine** for your engine version.
3. Open your project, enable **EngineWire** in **Edit › Plugins**, and restart the editor. Fab installs it as an engine plugin, so nothing is copied into the project and nothing is compiled.
4. The status bar at the bottom-right should read **`MCP :3000`**. The 0.6.0 Fab build ships with the native server off (**`MCP off`**): tick **Enable Native MCP Server** in **Edit › Project Settings › Plugins › EngineWire › Native MCP**, and restart the editor once more.

> [!NOTE]
> Fab updates follow Epic's review, so the Fab build can trail the newest [release](https://github.com/ChiR24/Unreal_mcp/releases).

### Option B: release archive

Each [release](https://github.com/ChiR24/Unreal_mcp/releases) ships `EngineWire-plugin-<version>.zip` (and `.tar.gz`). The archive holds source only, with no `Binaries/` or `Intermediate/`.

1. Open the release marked **Latest** and download the plugin zip. The pre-releases listed above it are betas of the next version; this wiki describes the Latest one.
2. Inside is `plugins/EngineWire/`. Copy that `EngineWire` folder to `<YourProject>/Plugins/EngineWire/`.

> [!NOTE]
> Releases up to `0.6.0-beta-e` name the plugin `McpAutomationBridge`: the archive is `McpAutomationBridge-plugin-<version>.zip` and the folder `McpAutomationBridge`. From `0.6.0-beta-f` on it is EngineWire. Already have the old folder? [⬆️ Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire) covers the switch.

> [!TIP]
> On 0.5.30 instead? Take the `v0.5.30` release and follow its own README. This wiki describes 0.6.

### Option C: prebuilt binaries

On a machine with the engine and a compiler, build the plugin once:

```bash
node scripts/package-plugin.mjs "C:/Program Files/Epic Games/UE_5.7"
```

The script runs RunUAT `BuildPlugin` and writes `build/EngineWire-v<version>-UE5.7-<Platform>.zip` plus a SHA-256 manifest. Unzip it into `<YourProject>/Plugins/` on each target machine. No compiler is needed there.

> [!WARNING]
> Binaries only work with the engine minor and platform they were built for. A 5.7 Win64 build won't load in 5.6, in 5.8, or on macOS.

On Windows, if RunUAT trips over long paths, point `MCP_PACKAGE_STAGING_ROOT` at a short folder such as `X:\t`.

### Option D: from a clone of the repository

```bash
git clone https://github.com/ChiR24/Unreal_mcp.git
```

The default branch, `dev`, carries the newest code, ahead of the latest release; the repository's README describes it. On `dev` the layout engine loads the OR-Tools libraries on first use, and a clone does not carry them: fetch them once with `npm run ortools:fetch` (Node.js only, nothing to install). The plugin builds without them, and the layout actions then answer that OR-Tools could not be loaded. Then either **copy** the plugin with the sync script:

```bash
cd Unreal_mcp
node scripts/sync-mcp-plugin.js --project "C:/Path/To/MyGame/Plugins" --clean-project
```

`--clean-project` removes the old copy first, and `--help` lists the rest (`--engine`, `--dry-run`, `--clean-engine`). The script copies `EngineWire` alone. On `dev`, the `EngineWire<Name>` folders beside it are bridge plugins, each holding the actions that link one optional engine plugin (DMX, Groom, USD and others), plus `EngineWireRuntime`, a separate opt-in plugin for reading a running Development or Test game. The bridges are off by default, and `system_control` `enable_plugin` on the engine plugin turns its bridge on too, from the next editor start. Copy the ones you want next to `EngineWire`, or use the route below, which sees them all.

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

**✅ Checkpoint:** the status bar at the bottom-right of the level editor shows **`MCP :3000 (0)`**: the native HTTP server is on by default. The 0.6.0 Fab build shows **`MCP off`** until you tick **Enable Native MCP Server**. Clicking it opens the plugin settings.

## Engine plugins it uses

EngineWire declares its engine-plugin dependencies in its `.uplugin`, so Unreal enables them together with it. You normally don't enable anything by hand.

**Always on with EngineWire:** Python Editor Script Plugin · Editor Scripting Utilities · Niagara · Gameplay Abilities · Smart Objects

**Optional: used when present, skipped when not:**

| Engine plugin | Unlocks |
| --- | --- |
| Level Sequence Editor, Takes, Movie Render Pipeline, Movie Pipeline Mask Render Pass, Electra Player | 🎬 Sequencer, Take Recorder, Movie Render Queue, media playback (`manage_sequence`) |
| Control Rig, RigVM, IK Rig, Animation Data | 🦴 Control Rig and IK authoring (`animation_physics`) |
| Chaos Vehicles, Chaos Cloth | 🚗 Vehicles and cloth (`animation_physics`) |
| Niagara Editor | ✨ Niagara system and emitter authoring (`manage_effect`) |
| Behavior Tree Editor, Environment Query Editor, StateTree, Gameplay State Tree, Property Binding Utils, Mass Gameplay | 🧠 Behavior Trees, EQS, State Trees (`manage_ai`). The `component` and `ai` State Tree schemas come from Gameplay State Tree. |
| Geometry Scripting, Geometry Processing, Mesh Modeling Toolset | 🔷 Procedural meshes (`manage_geometry`). Catmull-Clark, Loop and bilinear subdivision need Mesh Modeling Toolset. |
| Procedural Mesh Component | ⛰️ Procedural terrain (`build_environment` `create_procedural_terrain`) |
| PCG | 🌲 PCG graphs (`manage_pcg`). Built from source, it is compiled in only when your project itself enables the PCG plugin; a package made with `scripts/package-plugin.mjs` for UE 5.2 or later requires PCG outright. |
| MetaSound, Synthesis | 🔊 MetaSound authoring (`manage_audio`) |
| Enhanced Input | 🎮 Input actions and mapping contexts (`manage_networking`) |
| Online Subsystem, Online Subsystem Utils | 🌐 Sessions and LAN play (`manage_networking`) |
| Interchange, Interchange OpenUSD | 📥 Asset import and export |
| Data Validation, StructUtils | ✔️ Validation and struct helpers |
| Fab, Bridge | 🛒 Fab asset library access (optional module `EngineWireFab`) |

`search` and `describe` list the engine plugins a capability declares it needs under `availability.requiredPlugins`. The list is not checked before a call: with one of them missing, the capability's own handler answers an error, and everything else keeps working.

## Server and plugin versions

The stdio server is a thin relay to the plugin's native server, so the current npm package works with any 0.6 plugin, the Fab build included. A 0.5.30 plugin serves 23 separate tools instead of `unreal`, and an earlier one has no native server at all, so update an older plugin first. The plugin's version is shown in **Edit › Plugins** and in `EngineWire.uplugin` (`VersionName`).

## Updating

A Fab install updates through the Epic Games Launcher. From source:

1. Close the editor.
2. Replace `<YourProject>/Plugins/EngineWire/` with the new version, or `git pull` if you referenced a clone.
3. Optionally delete the plugin's `Binaries/` and `Intermediate/` folders to force a clean build.
4. Open the project and let it rebuild.

Your settings (in `Config/DefaultGame.ini`) and capability token (in `Saved/MCP/`) survive updates. Updating from a `McpAutomationBridge` folder takes two extra steps: [⬆️ Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire).

## Removing

1. Delete `<YourProject>/Plugins/EngineWire/`, or for a Fab install, disable EngineWire in **Edit › Plugins**.
2. Remove the `[/Script/EngineWire.EngineWireSettings]` section from `Config/DefaultGame.ini`, and an old `[/Script/McpAutomationBridge.McpAutomationBridgeSettings]` section if there is one.
3. Delete `Saved/MCP/` if you want the token gone too.
4. Remove the server entry from your MCP clients.

---

<div align="center">

[← 🚀 Quick Start](Quick-Start) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [🔌 Connecting Clients →](Connecting-Clients)

</div>
