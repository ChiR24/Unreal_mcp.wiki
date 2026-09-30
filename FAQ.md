<p align="center"><img src="assets/headers/FAQ.svg" alt="Help · FAQ: short answers" width="100%"></p>

Short answers. Click a question to open it.

## 🌟 General

<details>
<summary><b>What is MCP?</b></summary>

<br>

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard that lets AI applications use external tools. This project is an MCP server for the Unreal Editor, so any MCP client can use it.

</details>

<details>
<summary><b>Which AI clients work?</b></summary>

<br>

Any MCP client. Claude Code, Claude Desktop, Cursor and VS Code are covered step by step in [🔌 Connecting Clients](Connecting-Clients). A client needs either Streamable HTTP with custom headers (native route) or the ability to launch a local command (stdio route).

</details>

<details>
<summary><b>Which models work?</b></summary>

<br>

Any model your client runs that can call tools. The single-tool design is meant to help smaller models too: they search for what they need, and every reply includes the exact next call to make. Stronger models still make fewer mistakes on long, multi-step jobs.

</details>

<details>
<summary><b>Why is there only one tool?</b></summary>

<br>

Listing about 400 actions, each with a full schema, would use up much of a model's context before it did anything, and would push many clients past their tool limits. With one tool, the model searches, loads the one contract it needs, and runs it. See [🧭 Using the Gateway](Using-the-Gateway).

</details>

<details>
<summary><b>Is it free?</b></summary>

<br>

Yes, under the MIT license. You pay only for whatever your AI client or model costs.

</details>

## 🛠️ Setup

<details>
<summary><b>Which Unreal Engine versions and platforms are supported?</b></summary>

<br>

UE 5.0 to 5.8 on Windows, macOS and Linux. The plugin is editor-only.

</details>

<details>
<summary><b>Can it be used in a shipped game?</b></summary>

<br>

No. It is an editor plugin, and its modules are never packaged into your game.

</details>

<details>
<summary><b>Does it work with Blueprint-only projects?</b></summary>

<br>

The plugin compiles from source, which needs a C++ project. Add any C++ class to convert the project, or build [prebuilt binaries](Installation#option-c-prebuilt-binaries) once and share them.

</details>

<details>
<summary><b>Do I need Node.js?</b></summary>

<br>

Only for the stdio route. The native HTTP route runs entirely inside the editor.

</details>

<details>
<summary><b>Native HTTP or stdio: which should I use?</b></summary>

<br>

**Native HTTP** if your client supports Streamable HTTP with headers (Claude Code, Cursor, VS Code): no Node.js, and several clients can share one editor. **stdio** for Claude Desktop, or any client that only launches local commands; it also picks up the token by itself. Both expose exactly the same tool. Comparison: [🔌 Connecting Clients](Connecting-Clients).

</details>

<details>
<summary><b>Do the plugin and the npm package versions match?</b></summary>

<br>

Yes. They are released together under the same number (for example `0.6.0-beta-b`), and the stdio route expects matching versions. The plugin's version is in **Edit › Plugins** and in `McpAutomationBridge.uplugin`.

</details>

## 🎮 Using it

<details>
<summary><b>Can the assistant see the editor?</b></summary>

<br>

Yes. `control_editor.screenshot` returns the viewport image to the client, so a model that accepts images can look at its own work. `manage_blueprint.preview_widget` renders a UMG widget to an image the same way.

</details>

<details>
<summary><b>Can several clients, or several editors, be used at once?</b></summary>

<br>

Yes. One editor serves up to 16 native HTTP sessions, for example Claude Code and Cursor together. Two editors need two ports: set `MCP_NATIVE_PORT` per editor, or give each project its own **Listen Ports** on the stdio route ([details](Connecting-Clients#several-editors-several-clients)).

</details>

<details>
<summary><b>Can it run Python?</b></summary>

<br>

Yes, through `system_control.execute_python`, with explicit consent per call. The Python Editor Script Plugin is enabled together with the bridge. Most tasks have a dedicated capability, which is safer and returns structured results, so the assistant should prefer those.

</details>

<details>
<summary><b>Where is the complete list of what it can do?</b></summary>

<br>

The generated [Action Reference](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/action-reference.generated.md) lists every capability with its effect, scope and consent. [🧰 Tools Reference](Tools-Reference) gives the overview.

</details>

## 🔐 Safety and privacy

<details>
<summary><b>Can it wreck my project?</b></summary>

<br>

It can change and delete things; that is the point. The safeguards:

- deletes need a per-call [consent grant](Security#consent);
- `control_editor.undo` steps back through editor transactions;
- partial failures are reported, not hidden.

💡 **Use source control anyway**, and commit before letting an assistant loose on a big task.

</details>

<details>
<summary><b>Does it send my project anywhere?</b></summary>

<br>

The plugin and the server talk only to each other and to your MCP client, over `127.0.0.1` unless you enable LAN access. Nothing sends telemetry. The exceptions are capabilities that exist to use an online service: Fab and MetaHuman calls go through the engine's own Epic services, and only when you run them.

Your AI client does send tool results (asset names, property values, screenshots) to its model provider, as it does with any tool.

</details>

## 🧭 The project

<details>
<summary><b>I'm on 0.5.30. Should I move to 0.6?</b></summary>

<br>

0.6 is still a beta, but it is where development happens: new capabilities, fixes, and the single-tool gateway. [⬆️ Upgrading](Upgrading) lists what changes.

</details>

<details>
<summary><b>How do I report a bug or ask for a feature?</b></summary>

<br>

[Issues](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) for bugs and feature requests, [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions) for questions and ideas. Security problems go through [private vulnerability reporting](https://github.com/ChiR24/Unreal_mcp/security/advisories/new). [🩺 Troubleshooting](Troubleshooting#asking-for-help) lists what to include in a report.

</details>

---

<div align="center">

[← 🩺 Troubleshooting](Troubleshooting) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [⬆️ Upgrading →](Upgrading)

</div>
