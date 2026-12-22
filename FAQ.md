<p align="center"><img src="assets/headers/FAQ.svg" alt="Help · FAQ: short answers" width="100%"></p>

Short answers. Click a question to open it.

## 🌟 General

<details>
<summary><b>What is MCP?</b></summary>

<br>

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard that lets AI applications use external tools. EngineWire is an MCP server for the Unreal Editor, so any MCP client can use it.

</details>

<details>
<summary><b>What is EngineWire, and what happened to MCP Automation Bridge?</b></summary>

<br>

EngineWire is the editor plugin's name since 0.6.0-beta-f; it used to be MCP Automation Bridge. Releases up to `0.6.0-beta-e` ship the old name. The npm package (`unreal-engine-mcp-server`), the MCP Registry entry, the `unreal` tool, `MCP_AUTOMATION_CAPABILITY_TOKEN` and your capability token didn't change. [⬆️ Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire) has the steps.

</details>

<details>
<summary><b>Which AI clients work?</b></summary>

<br>

Any MCP client. Claude Code, Claude Desktop, Cursor and VS Code are covered step by step in [🔌 Connecting Clients](Connecting-Clients). A client needs either Streamable HTTP with custom headers (native route) or the ability to launch a local command (stdio route). ChatGPT, claude.ai and other apps that run in the cloud come in through [☁️ Remote Access](Remote-Access).

</details>

<details>
<summary><b>Which models work?</b></summary>

<br>

Any model your client runs that can call tools. The single-tool design is meant to help smaller models too: they search for what they need, and search and describe replies include the exact next call to make. Stronger models still make fewer mistakes on long, multi-step jobs.

</details>

<details>
<summary><b>Why is there only one tool?</b></summary>

<br>

Listing over 750 capabilities, each with a full schema, would use up much of a model's context before it did anything, and would push many clients past their tool limits. With one tool, the model searches, loads the one contract it needs, and runs it. See [🧭 Using the Gateway](Using-the-Gateway).

</details>

<details>
<summary><b>Is it free?</b></summary>

<br>

Yes, under the MIT license. On Fab the Personal license is free; studios above Fab's revenue limit take its Professional license. Otherwise you pay only for whatever your AI client or model costs.

</details>

## 🛠️ Setup

<details>
<summary><b>Which Unreal Engine versions and platforms are supported?</b></summary>

<br>

UE 5.0 to 5.9 on Windows, macOS and Linux. The plugin is editor-only.

</details>

<details>
<summary><b>Can it be used in a shipped game?</b></summary>

<br>

No. It is an editor plugin, and its modules are never packaged into your game.

</details>

<details>
<summary><b>Does it work with Blueprint-only projects?</b></summary>

<br>

Yes, through [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc): the Fab build installs into the engine prebuilt. Building from source needs a C++ project: add any C++ class to convert it, or build [prebuilt binaries](Installation#option-c-prebuilt-binaries) once and share them.

</details>

<details>
<summary><b>Do I need Node.js?</b></summary>

<br>

Only for the stdio route. The native HTTP route runs entirely inside the editor.

</details>

<details>
<summary><b>Native HTTP or stdio: which should I use?</b></summary>

<br>

**Native HTTP** if your client supports Streamable HTTP with headers (Claude Code, Cursor, VS Code): no Node.js, and several clients can share one editor. **stdio** for Claude Desktop, or any client that only launches local commands; it also picks up the token by itself and keeps the session across editor restarts. Both expose exactly the same tool. Comparison: [🔌 Connecting Clients](Connecting-Clients).

</details>

<details>
<summary><b>Do the plugin and the npm package versions match?</b></summary>

<br>

They are released together under the same number, but since 0.6.0 they don't have to match: the stdio server relays to the plugin's native server, so the current npm package works with any 0.6 plugin, the Fab build included. A 0.5.x plugin serves 23 separate tools instead of `unreal`. The plugin's version is in **Edit › Plugins** and in `EngineWire.uplugin`.

</details>

<details>
<summary><b>My client loses the editor every time I restart it. Can that be avoided?</b></summary>

<br>

Yes: use the stdio route. While the editor is down, calls answer `NOT_CONNECTED`, and the first call after it's back goes through, with no reconnect. A client connected straight to the native HTTP route may have to be reconnected by hand. See [🔌 Connecting Clients](Connecting-Clients#keep-the-session-across-editor-restarts).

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

Yes. One editor serves up to 16 native HTTP sessions, for example Claude Code and Cursor together. Two editors need two ports: set **Native MCP Port** to `0` and each project gets its own, which the stdio server finds by itself ([details](Connecting-Clients#several-editors-several-clients)). When several agents work in one editor, `system_control` `lease` keeps them out of each other's way, and `rollback_agent` undoes one agent's changes alone.

</details>

<details>
<summary><b>Can it run Python?</b></summary>

<br>

Yes, through `system_control.execute_python`, with explicit consent per call. Not for a token held to folders, and never for a cloud app. The Python Editor Script Plugin is enabled together with EngineWire. Most tasks have a dedicated capability, which is safer and returns structured results, so the assistant should prefer those.

</details>

<details>
<summary><b>A call answered "still running". Did it fail?</b></summary>

<br>

No. Any call still going after 27 seconds answers early, so your client's time limit doesn't cut it off, and the editor keeps working on it. Don't send it again: read its result with `get_task_result` and the `taskId` the answer gave, or stop it with `cancel_task`. A client that speaks MCP tasks gets a task instead. See [🧭 Using the Gateway › Long calls](Using-the-Gateway#long-calls).

</details>

<details>
<summary><b>Where is the complete list of what it can do?</b></summary>

<br>

The generated [Action Reference](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.1-beta-c/docs/action-reference.generated.md) lists every capability of 0.6.1-beta-c with its effect, scope and consent. There is one for [the stable 0.6.0](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.0/docs/action-reference.generated.md) and one for [`dev`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/action-reference.generated.md), which has what comes next. [🧰 Tools Reference](Tools-Reference) gives the overview.

</details>

## 🔐 Safety and privacy

<details>
<summary><b>Can it wreck my project?</b></summary>

<br>

It can change and delete things; that is the point. The safeguards:

- destructive capabilities need a per-call [consent grant](Security#consent);
- `control_editor.undo` steps back through editor transactions, and each reply says whether undo takes that change back;
- every call that ran is in a tamper-evident log ([receipt ledger](Security#other-safeguards));
- partial failures are reported, not hidden.

💡 **Use source control anyway**, and commit before letting an assistant loose on a big task.

</details>

<details>
<summary><b>Does it send my project anywhere?</b></summary>

<br>

The plugin and the server talk only to each other and to your MCP client, over `127.0.0.1`. If you switch on [remote access](Remote-Access), the cloud apps you invited reach the editor through an encrypted tunnel. Nothing sends telemetry. The exceptions are capabilities that exist to use an online service: Fab and MetaHuman calls go through the engine's own Epic services, and only when you run them.

Your AI client does send tool results (asset names, property values, screenshots) to its model provider, as it does with any tool.

</details>

## 🧭 The project

<details>
<summary><b>I'm on 0.5.30. Should I move to 0.6?</b></summary>

<br>

Yes. 0.6.0 is the stable release: npm `latest`, the GitHub releases and [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc), with new capabilities, fixes and the single-tool gateway. 0.6.1 is in beta: a pre-release on GitHub, and npm `beta`. [⬆️ Upgrading](Upgrading) lists what changes in each.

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
