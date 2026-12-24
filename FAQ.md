<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/faq-night.webp"><source type="video/mp4" srcset="assets/pages/faq-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/faq-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/faq-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/faq-day.avif"><source type="image/avif" srcset="assets/pages/faq-day.avif"><img src="assets/pages/faq-day.webp" alt="WHAT IF? The question is written by thousands of people with open umbrellas, seen from above." width="100%"></picture></p>

Short answers. The answer stands beside the question; open it for the rest.

<p><a href="#general"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/faq-1-night.avif"><img src="assets/streets/faq-1-day.avif" alt="General" width="25%" align="top"></picture></a><a href="#setup"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/faq-2-night.avif"><img src="assets/streets/faq-2-day.avif" alt="Setup" width="25%" align="top"></picture></a><a href="#using-it"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/faq-3-night.avif"><img src="assets/streets/faq-3-day.avif" alt="Using it" width="25%" align="top"></picture></a><a href="#safety-and-privacy"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/faq-4-night.avif"><img src="assets/streets/faq-4-day.avif" alt="Safety and privacy" width="25%" align="top"></picture></a></p>

## General

<details>
<summary><b>What is MCP?</b> The common plug between AI apps and tools.</summary>

<br>

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard that lets AI applications use external tools. EngineWire is an MCP server for the Unreal Editor, so any MCP client can use it.

</details>

<details>
<summary><b>What is EngineWire, and what happened to MCP Automation Bridge?</b> The same plugin, under a new name.</summary>

<br>

EngineWire is the editor plugin's name since 0.6.0-beta-f; it used to be MCP Automation Bridge. Releases up to `0.6.0-beta-e` ship the old name. The npm package (`unreal-engine-mcp-server`), the MCP Registry entry, the `unreal` tool, `MCP_AUTOMATION_CAPABILITY_TOKEN` and your capability token didn't change. [Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire) has the steps.

</details>

<details>
<summary><b>Which AI clients work?</b> Any that speaks MCP.</summary>

<br>

Claude Code, Claude Desktop, Cursor (now Grok Build) and VS Code are covered step by step in [Connecting Clients](Connecting-Clients). A client needs either Streamable HTTP with custom headers (native route) or the ability to launch a local command (stdio route). ChatGPT, claude.ai and other apps that run in the cloud come in through [Remote Access](Remote-Access).

</details>

<details>
<summary><b>Which models work?</b> Any that can call tools.</summary>

<br>

The single-tool design is meant to help smaller models too: they search for what they need, and search and describe replies include the exact next call to make. Stronger models still make fewer mistakes on long, multi-step jobs.

</details>

<details>
<summary><b>Why is there only one tool?</b> So that the model keeps its context for your work.</summary>

<br>

Listing over 750 capabilities, each with a full schema, would use up much of a model's context before it did anything, and would push many clients past their tool limits. With one tool, the model searches, loads the one contract it needs, and runs it. See [Using the Gateway](Using-the-Gateway).

</details>

<details>
<summary><b>Is it free?</b> Yes, under the MIT license.</summary>

<br>

On Fab the Personal license is free; studios above Fab's revenue limit take its Professional license. Otherwise you pay only for whatever your AI client or model costs. [Where the tokens go](https://enginewire.dev/unreal-mcp-tokens) shows how to keep that low.

</details>

<details>
<summary><b>What has been made with it?</b> A short film and a game.</summary>

<br>

[Slow Time](https://enginewire.dev/slow-time) is a 52-second short, built shot by shot by an AI agent and directed by a person in plain words. [NARIO RIDER](https://chir24.itch.io/nario-rider) is a parody platformer, free for Windows, whose logic, levels, materials, two heroes' models and story were made the same way; the music, many sounds and many props come from asset packs on Fab.

</details>

## Setup

<details>
<summary><b>Which Unreal Engine versions and platforms are supported?</b> 5.0 to 5.9, on Windows, macOS and Linux.</summary>

<br>

The plugin is editor-only. The stable 0.6.0 covers 5.0 to 5.8.

</details>

<details>
<summary><b>Can it be used in a shipped game?</b> No, it stays in the editor.</summary>

<br>

It is an editor plugin, and its modules are never packaged into your game.

</details>

<details>
<summary><b>Does it work with Blueprint-only projects?</b> Yes, through Fab.</summary>

<br>

The [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc) build installs into the engine prebuilt. Building from source needs a C++ project: add any C++ class to convert it, or build [prebuilt binaries](Installation#option-c-prebuilt-binaries) once and share them.

</details>

<details>
<summary><b>Do I need Node.js?</b> Only for the stdio route.</summary>

<br>

The native HTTP route runs entirely inside the editor.

</details>

<details>
<summary><b>Native HTTP or stdio: which should I use?</b> HTTP if your client can send headers, stdio if not.</summary>

<br>

**Native HTTP** suits Claude Code, Cursor and VS Code: no Node.js, and several clients can share one editor. **stdio** is for Claude Desktop, or any client that only launches local commands; it reads the project token and keeps the client connected while it opens a new editor session after a restart. Both expose exactly the same tool. Comparison: [Connecting Clients](Connecting-Clients).

</details>

<details>
<summary><b>Do the plugin and the npm package versions have to match?</b> No, not since 0.6.0.</summary>

<br>

The 0.6 proxy relays calls to the plugin's native gateway, but versions differ in how they find the port. Before 0.6.1-beta-c, set `UNREAL_MCP_URL` for a non-default port. The npm beta tag may lag the GitHub pre-release. A 0.5.30 plugin serves 23 separate tools instead of `unreal`. The plugin's version is in **Edit › Plugins** and in `EngineWire.uplugin`.

</details>

<details>
<summary><b>My client loses the editor every time I restart it. Can that be avoided?</b> Yes: use the stdio route.</summary>

<br>

While the editor is down, tool calls answer `NOT_CONNECTED`. The proxy automatically opens a new session when the editor is available again. A client connected straight to the native HTTP route may have to be reconnected by hand. See [Connecting Clients](Connecting-Clients#keep-the-session-across-editor-restarts).

</details>

## Using it

<details>
<summary><b>Can the assistant see the editor?</b> Yes, in screenshots.</summary>

<br>

`control_editor.screenshot` returns the viewport image to the client, so a model that accepts images can look at its own work. `manage_blueprint.preview_widget` renders a UMG widget to an image the same way.

</details>

<details>
<summary><b>Can several clients, or several editors, be used at once?</b> Yes, both.</summary>

<br>

One editor serves up to 16 native HTTP sessions, for example Claude Code and Cursor together. Two editors need two ports: set **Native MCP Port** to `0` and each project gets its own, which the stdio server finds by itself ([details](Connecting-Clients#several-editors-several-clients)). When several agents work in one editor, `system_control` `lease` keeps them out of each other's way, and `rollback_agent` undoes one agent's changes alone.

</details>

<details>
<summary><b>Can it run Python?</b> Yes, and it asks each time.</summary>

<br>

`system_control.execute_python` needs explicit consent per call. It is refused to a token held to folders, and always to a cloud app. The Python Editor Script Plugin is enabled together with EngineWire. Most tasks have a dedicated capability, which is safer and returns structured results, so the assistant should prefer those.

</details>

<details>
<summary><b>A call answered "still running". Did it fail?</b> No, the editor is still at it.</summary>

<br>

An ordinary long-running call returns a task after about 27 seconds while the editor continues working. Don't send it again: read its result with `get_task_result` and the `taskId` the answer gave, or stop it with `cancel_task`. A client that speaks MCP tasks gets a task instead. See [Using the Gateway › Long calls](Using-the-Gateway#long-calls).

</details>

<details>
<summary><b>Where is the complete list of what it can do?</b> In the Action Reference.</summary>

<br>

The generated [Action Reference](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.1-beta-c/docs/action-reference.generated.md) lists every capability of 0.6.1-beta-c with its effect, scope and consent. There is one for [the stable 0.6.0](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.0/docs/action-reference.generated.md) and one for [`dev`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/action-reference.generated.md), which has what comes next. [Tools Reference](Tools-Reference) gives the overview.

</details>

## Safety and privacy

<details>
<summary><b>Can it wreck my project?</b> It can change or delete work. Use source control and limit permissions.</summary>

<br>

- Destructive capabilities need a per-call [consent grant](Security#consent).
- `control_editor.undo` steps back through editor transactions, not every change. Check the `undo` information when present; it does not restore saved files.
- The [receipt ledger](Security#other-safeguards) records editor executions and policy refusals, not every request. A failed log write does not stop the action.
- Partial failures are reported, not hidden.

**Use source control anyway**, and commit before letting an assistant loose on a big task.

</details>

<details>
<summary><b>Does it send my project anywhere?</b> EngineWire does not. Your AI client sends what it reads to its model.</summary>

<br>

The plugin and the server talk only to each other and to your MCP client, over `127.0.0.1`. If you switch on [remote access](Remote-Access), the cloud apps you invited reach the editor through an encrypted tunnel. Nothing sends telemetry. The exceptions are capabilities that exist to use an online service: Fab and MetaHuman calls go through the engine's own Epic services, and only when you run them.

Your AI client does send tool results (asset names, property values, screenshots) to its model provider, as it does with any tool.

</details>

## The project

<details>
<summary><b>Is 0.6.1 stable?</b> Not yet. It is in beta.</summary>

<br>

0.6.1 is a pre-release: on GitHub, where the newest build is [0.6.1-beta-c](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.1-beta-c), and on npm, under the tag `beta`. The stable release is 0.6.0. [What differs](Upgrading#from-060-to-061).

</details>

<details>
<summary><b>I'm on 0.5.30. Should I move to 0.6?</b> Yes.</summary>

<br>

0.6.0 is the stable release: npm `latest`, the GitHub releases and [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc), with new capabilities, fixes and the single-tool gateway. [Upgrading](Upgrading) lists what changes.

</details>

<details>
<summary><b>How do I report a bug or ask for a feature?</b> On GitHub.</summary>

<br>

[Issues](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) for bugs and feature requests, [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions) for questions and ideas. Security problems go through [private vulnerability reporting](https://github.com/ChiR24/Unreal_mcp/security/advisories/new). [Troubleshooting](Troubleshooting#asking-for-help) lists what to include in a report.

</details>

<p align="center"><a href="Upgrading"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/upgrading-night.avif"><source type="image/avif" srcset="assets/pages/upgrading-day.avif"><img src="assets/pages/upgrading-day.webp" alt="Next: Upgrading" width="56%"></picture></a></p>

<p align="center"><a href="Troubleshooting">← Troubleshooting</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Upgrading">Upgrading →</a></p>
