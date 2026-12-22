<p align="center">
  <img src="https://github.com/ChiR24/Unreal_mcp/wiki/assets/banner.svg" alt="EngineWire: let any AI assistant work inside the Unreal Editor" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ChiR24/Unreal_mcp/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/ChiR24/Unreal_mcp?label=release&color=3dff7a&labelColor=161a16"></a>
  <a href="https://www.npmjs.com/package/unreal-engine-mcp-server"><img alt="npm version" src="https://img.shields.io/npm/v/unreal-engine-mcp-server?label=npm&color=7dff4f&labelColor=161a16"></a>
  <img alt="Unreal Engine 5.0 to 5.9" src="https://img.shields.io/badge/Unreal%20Engine-5.0%20%E2%80%93%205.9-9dff2e?labelColor=161a16">
  <a href="https://github.com/ChiR24/Unreal_mcp/blob/dev/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-d6ff3a?labelColor=161a16"></a>
  <a href="https://github.com/ChiR24/Unreal_mcp"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ChiR24/Unreal_mcp?style=flat&color=f3ffc2&labelColor=161a16"></a>
</p>

<p align="center">
  <b>EngineWire</b> connects <b>Claude</b>, <b>ChatGPT</b>, <b>Cursor</b>, <b>VS Code</b> or any other <a href="https://modelcontextprotocol.io">MCP</a> client to a running Unreal Editor,<br>
  and lets it build levels, Blueprints, UI, materials, effects and more.
</p>

<p align="center">
  <a href="https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc"><b>🛒 Get it on Fab</b></a> &nbsp;·&nbsp;
  <a href="Quick-Start"><b>🚀 Quick Start</b></a> &nbsp;·&nbsp;
  <a href="Installation"><b>📦 Install</b></a> &nbsp;·&nbsp;
  <a href="Connecting-Clients"><b>🔌 Connect a client</b></a> &nbsp;·&nbsp;
  <a href="Troubleshooting"><b>🩺 Troubleshooting</b></a> &nbsp;·&nbsp;
  <a href="https://enginewire.dev"><b>🌐 Website</b></a>
</p>

## 🖥️ See it in action

<p align="center">
  <a href="https://github.com/ChiR24/Unreal_mcp/wiki/assets/screenshots/editor.webp"><img src="https://github.com/ChiR24/Unreal_mcp/wiki/assets/screenshots/editor.webp" alt="Unreal Editor 5.8 showing a platformer level built with the MCP; the status bar reads MCP :3000 (1)" width="100%"></a>
</p>

<p align="center"><sub>A platformer level built with the MCP, open in Unreal Editor 5.8. Bottom right: the plugin's status, <code>MCP :3000 (1)</code>, meaning the native server is running on port 3000 with one client connected. Click to enlarge.</sub></p>

## ✨ What it can do

<table>
<tr>
<td width="33%" valign="top">

**🏗️ Levels and actors**<br>
Spawn one actor or hundreds in a single call, place and attach them, find the ones sunk into the floor, and load, stream and save levels.

</td>
<td width="33%" valign="top">

**🧩 Blueprints and UI**<br>
Create Blueprints, variables and components, build whole event graphs in one batch, and lay out UMG widgets, with a preview image to check them.

</td>
<td width="33%" valign="top">

**🎨 Materials and worlds**<br>
Material graphs and instances, procedural textures, lighting moods, terrain and foliage, buildings and rooms, Niagara effects and PCG graphs.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**🕹️ Gameplay**<br>
Characters, rigs and animation, Gameplay Ability System, AI (Behavior Trees, State Trees, EQS, crowds and squads), inventory, networking and Enhanced Input.

</td>
<td width="33%" valign="top">

**🎬 Cinematics and audio**<br>
Level Sequences, cameras, Movie Render Queue and Take Recorder; Sound Cues, MetaSounds, room acoustics and adaptive music.

</td>
<td width="33%" valign="top">

**🧪 Play and verify**<br>
Run Play-In-Editor with synthetic input, take screenshots and video the model can see, read logs, profile, and package builds.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**✅ Build it, then prove it**<br>
Say what should be true after a call, and the reply says whether it is. Levels proved reachable, dungeons solved so they can be played, and an audit beside most of what it builds.

</td>
<td width="33%" valign="top">

**🧮 Engines inside**<br>
A Datalog engine, an answer set solver, OR-Tools CP-SAT and a spatial core run inside the plugin, so layouts and budgets are solved rather than guessed.

</td>
<td width="33%" valign="top">

**🤝 Agents and evidence**<br>
Several agents in one editor with leases and rollback, long calls as tasks, and a tamper-evident record of what was run.

</td>
</tr>
</table>

Over 750 capabilities in all. The assistant finds them by searching in plain words, so nobody has to learn their names.

## 🧭 How it works

```mermaid
flowchart TB
    client["AI client<br/>Claude Code · Cursor · VS Code · …"]
    cloud["Cloud AI app<br/>ChatGPT · claude.ai"]
    node["unreal-engine-mcp-server<br/>Node.js, optional"]
    subgraph ue["Unreal Editor"]
        plugin["EngineWire<br/>editor plugin"]
        apis["Editor APIs<br/>game thread"]
        plugin --> apis
    end
    client -- "Route A · HTTP :3000/mcp" --> plugin
    client -- "Route B · stdio" --> node
    node -- "HTTP :3000/mcp" --> plugin
    cloud -. "Remote access · HTTPS, off by default" .-> plugin
    classDef ext fill:#30363d,stroke:#8b949e,color:#f0f6fc
    classDef ours fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    classDef engine fill:#238636,stroke:#3fb950,color:#ffffff
    class client,cloud ext
    class node,plugin ours
    class apis engine
    style ue fill:#8b949e1f,stroke:#8b949e
```

- **One plugin does the work.** The editor-only C++ plugin, *EngineWire*, answers `search` and `describe` itself and runs every editor action on the editor's game thread.
- **Two ways in.** Clients reach it either over HTTP served by the plugin itself (no Node.js), or over stdio through the small Node.js server, which relays to that same HTTP endpoint and keeps the session across editor restarts. Both expose the same single tool, `unreal`.
- **A third for the cloud.** ChatGPT and claude.ai cannot reach your machine. [Remote access](Remote-Access) lets in the ones you invite, each with its own sign-in and limits.
- **Safe by default.** Everything listens on `127.0.0.1` and needs your project's capability token. Destructive capabilities need a consent grant in every call. See [🔐 Security](Security).

## 🗺️ Find your way

<table>
<tr>
<td width="33%" valign="top">

**[🚀 Quick Start](Quick-Start)**<br>
From an empty project to a working assistant in about ten minutes.

</td>
<td width="33%" valign="top">

**[📦 Installation](Installation)**<br>
Install from Fab, a release or source; the engine plugins it uses, and first-build problems.

</td>
<td width="33%" valign="top">

**[🔌 Connecting Clients](Connecting-Clients)**<br>
Setup for Claude Code, Claude Desktop, Cursor, VS Code, ChatGPT and others.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[🧭 Using the Gateway](Using-the-Gateway)**<br>
How the `unreal` tool works: search, describe, execute, with real requests and replies.

</td>
<td width="33%" valign="top">

**[🧰 Tools Reference](Tools-Reference)**<br>
Everything it can do, grouped into 23 internal tools and capability families.

</td>
<td width="33%" valign="top">

**[📚 Resources and Prompts](Resources-and-Prompts)**<br>
MCP resources, prompt templates, completions, progress and protocol versions.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[⚙️ Configuration](Configuration)**<br>
Plugin settings, environment variables and timeouts.

</td>
<td width="33%" valign="top">

**[🔐 Security](Security)**<br>
Capability tokens, other machines and cloud apps, scopes, consent, and what gets blocked.

</td>
<td width="33%" valign="top">

**[🩺 Troubleshooting](Troubleshooting)**<br>
Fixes, sorted by symptom.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[💬 FAQ](FAQ)**<br>
Short answers to common questions.

</td>
<td width="33%" valign="top">

**[⬆️ Upgrading](Upgrading)**<br>
Moving from 0.5.x to the single-tool gateway, and from MCP Automation Bridge to EngineWire.

</td>
<td width="33%" valign="top">

**[🛠️ Development](Development)**<br>
Build from source, run the tests, add a capability.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[☁️ Remote Access](Remote-Access)**<br>
ChatGPT, claude.ai and other cloud apps in your editor.

</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</table>

## 📌 Versions

| | **0.6.1** (this wiki) | 0.6.0 | 0.5.30 |
| --- | --- | --- | --- |
| Status | In beta. The newest build is [0.6.1-beta-c](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.1-beta-c), a pre-release on GitHub | **Stable**: the release GitHub marks Latest | Previous stable release |
| npm | `unreal-engine-mcp-server@beta` | `unreal-engine-mcp-server` (`latest`) | `unreal-engine-mcp-server@0.5.30` |
| Capabilities | 783 | 453 | |
| Unreal Engine | 5.0 to 5.9 | 5.0 to 5.8 | 5.0 to 5.8 |
| What the client sees | One tool, `unreal`, with `search` · `describe` · `execute` · `configure` | The same | 23 separate tools (`manage_asset`, `control_actor`, …) |
| Editor plugin | **EngineWire** | **EngineWire** (betas up to 0.6.0-beta-e ship it as `McpAutomationBridge`) | `McpAutomationBridge` |

> [!NOTE]
> On 0.6.0? [⬆️ Upgrading](Upgrading#from-060-to-061) lists what 0.6.1 changes. Coming from 0.5.x? A direct call to an old tool name is no longer run: it answers `DIRECT_TOOL_CALL_REMOVED` with a `nextCall` that runs it through the `unreal` tool. Already on a 0.6 beta? The plugin was renamed from MCP Automation Bridge to EngineWire. [⬆️ Upgrading](Upgrading) walks through both.

## 🤝 Community

| Looking for | Go to |
| --- | --- |
| 💬 Questions and ideas | [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions) |
| 🐞 Bugs and feature requests | [Issues](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) |
| 📦 Downloads | [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc) · [Releases](https://github.com/ChiR24/Unreal_mcp/releases) · [npm](https://www.npmjs.com/package/unreal-engine-mcp-server) · MCP Registry `io.github.ChiR24/unreal-engine-mcp` |
| 📝 What changed | [Changelog](https://github.com/ChiR24/Unreal_mcp/blob/dev/CHANGELOG.md) |
| 🗺️ What's next | [Project roadmap](https://github.com/users/ChiR24/projects/3) |

---

<div align="center">

[🚀 Quick Start →](Quick-Start)

</div>
