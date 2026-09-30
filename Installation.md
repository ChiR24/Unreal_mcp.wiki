# Installation

This page covers getting the **MCP Automation Bridge** plugin into a project and building it. Connecting an AI client is the next step: [Connecting Clients](Connecting-Clients).

## Requirements

| | |
| --- | --- |
| Unreal Engine | 5.0 to 5.8 |
| Platforms | Windows (Win64), macOS, Linux. The plugin is editor-only and is never packaged into your game. |
| Project | A project with C++ code, so the plugin can compile. Blueprint-only projects need [prebuilt binaries](#option-c-prebuilt-binaries). |
| Compiler | The toolchain your engine version expects (Visual Studio or Rider on Windows, Xcode on macOS, clang on Linux) |
| Node.js | 20.19 or later, **only** for the stdio route. The native HTTP route needs no Node.js. |

The plugin guards version-specific engine APIs for every minor from 5.0 to 5.8, and day-to-day testing happens on the newest engines. If it fails to compile on your engine version, open an [issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) with the build log; that is treated as a bug.

## Get the plugin

### Option A: release archive

Each [release](https://github.com/ChiR24/Unreal_mcp/releases) ships `McpAutomationBridge-plugin-<version>.zip` (and `.tar.gz`). The archive holds source only, with no `Binaries/` or `Intermediate/`. Inside is `plugins/McpAutomationBridge/`; copy that `McpAutomationBridge` folder to `<YourProject>/Plugins/McpAutomationBridge/`.

For the 0.6 line, take the newest `v0.6` pre-release. For 0.5.30, take the `v0.5.30` release and see its own README; this wiki describes 0.6.

### Option B: from a clone of the repository

```bash
git clone https://github.com/ChiR24/Unreal_mcp.git
```

The default branch, `dev`, is the 0.6 line. Then either:

- **Copy** `Unreal_mcp/plugins/McpAutomationBridge/` into `<YourProject>/Plugins/`, or let the sync script do it:

  ```bash
  cd Unreal_mcp
  node scripts/sync-mcp-plugin.js --project "C:/Path/To/MyGame/Plugins" --clean-project
  ```

  `--clean-project` removes the old copy first. `--help` lists the rest (`--engine`, `--dry-run`, `--clean-engine`).

- **Reference it in place** by adding the repository's `plugins` folder to your `.uproject`, so a `git pull` updates the plugin without copying:

  ```json
  {
    "AdditionalPluginDirectories": [
      "C:/Path/To/Unreal_mcp/plugins"
    ]
  }
  ```

### Option C: prebuilt binaries

Use this for Blueprint-only projects, or to hand a team a plugin nobody has to compile. On a machine with the engine and a compiler:

```bash
node scripts/package-plugin.mjs "C:/Program Files/Epic Games/UE_5.7"
```

The script runs RunUAT `BuildPlugin` and writes `build/McpAutomationBridge-v<version>-UE5.7-<Platform>.zip` plus a SHA-256 manifest. Unzip it into `<YourProject>/Plugins/` on the target machine.

Binaries only work with the engine minor and platform they were built for: a 5.7 Win64 build will not load in 5.6, 5.8 or on macOS. On Windows, if RunUAT fails on long paths, point `MCP_PACKAGE_STAGING_ROOT` at a short folder such as `X:\t`.

## First build

Open the `.uproject`. Unreal sees the new plugin source and asks to rebuild the missing modules; answer **Yes**.

- *"Missing Modules ... Engine modules cannot be compiled at runtime. Please build through your IDE."* Generate project files (right-click the `.uproject` > **Generate Visual Studio project files**, or your IDE's equivalent), build the `Editor` target once in your IDE, then open the project again.
- *"Plugin 'McpAutomationBridge' failed to load"* the very first time: close the editor and reopen the project. It loads once the build has finished.
- A Blueprint-only project has no code target to compile into. Add any class through **Tools > New C++ Class** to turn it into a C++ project, or use [prebuilt binaries](#option-c-prebuilt-binaries).

When it works, the status bar (bottom-right of the level editor) shows **MCP off**, or **MCP :3000 (0)** once the native HTTP server is enabled. Clicking it opens the plugin settings.

## Engine plugins it uses

The bridge declares its engine-plugin dependencies in its `.uplugin`, so Unreal enables them together with it. You normally don't enable anything by hand.

**Always enabled with the bridge:** Python Editor Script Plugin, Editor Scripting Utilities, Niagara, Gameplay Abilities, Smart Objects.

**Optional: used when present, skipped when not:**

| Engine plugin | What it unlocks |
| --- | --- |
| Level Sequence Editor, Takes, Movie Render Pipeline, Movie Pipeline Mask Render Pass, Electra Player | Sequencer, Take Recorder, Movie Render Queue, media playback (`manage_sequence`) |
| Control Rig, RigVM, IK Rig, Animation Data | Control Rig and IK authoring (`animation_physics`) |
| Chaos Vehicles, Chaos Cloth | Vehicles and cloth (`animation_physics`) |
| Niagara Editor | Niagara system and emitter authoring (`manage_effect`) |
| Behavior Tree Editor, Environment Query Editor, StateTree, Mass Gameplay | Behavior Trees, EQS, State Trees (`manage_ai`) |
| Geometry Scripting, Geometry Processing, Procedural Mesh Component | Procedural meshes (`manage_geometry`) |
| PCG | PCG graphs (`manage_pcg`). Compiled in only when your project itself enables the PCG plugin. |
| MetaSound, Synthesis | MetaSound authoring (`manage_audio`) |
| Enhanced Input | Input actions and mapping contexts (`manage_networking`) |
| Online Subsystem, Online Subsystem Utils | Sessions and LAN play (`manage_networking`) |
| Interchange, Interchange OpenUSD | Asset import and export |
| Data Validation, StructUtils | Validation and struct helpers |
| Fab, Bridge | Fab asset library access (optional module `McpAutomationBridgeFab`) |

`search` and `describe` list the engine plugins a capability needs under `availability.requiredPlugins`. If one of them is missing, that capability returns an error and everything else keeps working.

## Keep the server and the plugin on the same version

If you use the stdio route, the Node.js package and the plugin must come from the same release: `unreal-engine-mcp-server@0.6.0-beta-b` with plugin `0.6.0-beta-b`, and so on. The plugin's version is shown in **Edit > Plugins** and in its `.uplugin` (`VersionName`). The native HTTP route has no second component to keep in step.

## Updating

1. Close the editor.
2. Replace `<YourProject>/Plugins/McpAutomationBridge/` with the new version, or `git pull` if you referenced a clone.
3. Optional but tidy: delete the plugin's `Binaries/` and `Intermediate/` folders to force a clean build.
4. Open the project and let it rebuild. If you use the stdio route, update the npm version in your client config too.

Your settings (in `Config/DefaultGame.ini`) and capability token (in `Saved/MCP/`) survive updates.

## Removing

Delete `<YourProject>/Plugins/McpAutomationBridge/`, remove the `[/Script/McpAutomationBridge.McpAutomationBridgeSettings]` section from `Config/DefaultGame.ini`, and delete `Saved/MCP/` if you want the token gone too. Remove the server entry from your MCP clients.

Next: [Connecting Clients](Connecting-Clients).
