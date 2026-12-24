<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/quickstart-night.webp"><source type="video/mp4" srcset="assets/pages/quickstart-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/quickstart-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/quickstart-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/quickstart-day.avif"><source type="image/avif" srcset="assets/pages/quickstart-day.avif"><img src="assets/pages/quickstart-day.webp" alt="The four steps as four big numbers on a red wire. 1: a box marked PLUGIN is lowered beside it. 2: the number is half filled with a green meadow. 3: a plug marked YOUR AI goes in. 4: a forest has grown on it, with a light hanging above." width="100%"></picture></p>

In about ten minutes an AI assistant will be working in your Unreal Editor. Four steps: add the plugin, open the project, connect a client, try it.

On the website, in your language: [日本語](https://enginewire.dev/ja/quick-start) · [中文](https://enginewire.dev/zh/quick-start) · [한국어](https://enginewire.dev/ko/quick-start) · [Español](https://enginewire.dev/es/quick-start) · [Português](https://enginewire.dev/pt/quick-start) · [Français](https://enginewire.dev/fr/quick-start) · [Deutsch](https://enginewire.dev/de/quick-start) · [Русский](https://enginewire.dev/ru/quick-start) · [Italiano](https://enginewire.dev/it/quick-start) · [हिन्दी](https://enginewire.dev/hi/quick-start)

## Before you start

| You need | Details |
| --- | --- |
| **Unreal Engine 5.0 to 5.9** | On Windows, macOS or Linux |
| **A project** | Any project will do with the Fab build, Blueprint-only included. Building from source needs **one with C++ code**, meaning it has a `Source/` folder; a Blueprint-only one can add any class through **Tools › New C++ Class**, or use [prebuilt binaries](Installation#option-c-prebuilt-binaries). |
| **An MCP client** | Claude Code, Claude Desktop, Cursor, VS Code, … For ChatGPT and claude.ai, see [Remote Access](Remote-Access). |
| **Node.js 20.19 or later** | Only if you take Route B in step 3 |

## ① Add the plugin

<picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/step-1-night.avif"><img src="assets/pages/step-1-day.avif" alt="The number 1, with a red box marked PLUGIN coming down on a rope" width="24%" align="right"></picture>

**From Fab.** There is no compiler to install and nothing to build.

1. Get [EngineWire on Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc).
2. In the Epic Games Launcher, open **Unreal Engine › Library › Fab Library**, find **EngineWire** and click **Install to Engine** for your engine version.
3. Open your project, enable **EngineWire** in **Edit › Plugins** and restart the editor. Go straight to the checkpoint in step 2.

**From a release.**

1. On the [Releases page](https://github.com/ChiR24/Unreal_mcp/releases), take the newest **0.6.1 beta** (marked Pre-release), the one this wiki describes, or the stable **0.6.0** (marked Latest). Download the plugin zip, `EngineWire-plugin-<version>.zip`.
2. The zip holds a `plugins/` folder with `EngineWire` and, in the betas, its 16 bridge plugins. Copy them into your project's `Plugins` folder:

```text
MyGame/
├── MyGame.uproject
└── Plugins/
    ├── EngineWire/
    ├── EngineWireDMX/
    ├── EngineWireGroom/
    └── …
```

The bridges are off until you need one ([what each is for](Installation#bridge-plugins)). `EngineWire` alone is enough to start.

<details>
<summary>A release up to 0.6.0-beta-e has another name on it</summary>

<br>

The plugin was called **MCP Automation Bridge** until 0.6.0-beta-f renamed it EngineWire. Releases up to [v0.6.0-beta-e](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.0-beta-e) ship it that way: `McpAutomationBridge-plugin-<version>.zip`, a `McpAutomationBridge` folder, and settings under **Plugins › MCP Automation Bridge**. Every step on this page works the same with the old name.

</details>

## ② Open the project

<picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/step-2-night.avif"><img src="assets/pages/step-2-day.avif" alt="The number 2, half of it already a green meadow" width="24%" align="right"></picture>

Open `MyGame.uproject`. From a release, Unreal asks whether to rebuild the missing modules: choose **Yes**. The plugin is large, so the first build can take several minutes.

**Checkpoint.** Look at the status bar in the editor's bottom-right corner. If it reads

- **`MCP :3000 (0)`**, the plugin is loaded and serves MCP on port 3000, with no client yet. Go on to step 3.
- **`MCP off`**, the plugin is loaded, but its server is switched off, which is how the 0.6.0 Fab build came. Step 1 of [Route A](#route-a--native-http) switches it on.
- **nothing about MCP**, the plugin did not load: [what to do](Troubleshooting#the-plugin-does-not-build-or-load).

<details>
<summary>Where that is</summary>

<br>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/ChiR24/Unreal_mcp/assets/screenshots/editor.webp"><img src="assets/screenshots/editor.webp" alt="The whole Unreal Editor 5.8 window with a level of the game NARIO RIDER open. In the status bar at the bottom right, ringed in red: MCP :3000 (1)" width="100%"></a></p>

</details>

> [!TIP]
> *"Engine modules cannot be compiled at runtime"* instead of the rebuild prompt? Build the project once in Visual Studio, Rider or Xcode, then open it again.

## ③ Connect a client

<picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/step-3-night.avif"><img src="assets/pages/step-3-day.avif" alt="The number 3, with a plug marked YOUR AI in its roof" width="24%" align="right"></picture>

There are two routes, and one is enough. Both end at the same single tool.

- **Claude Code, Cursor (now Grok Build), VS Code:** take [Route A](#route-a--native-http), straight into the editor. No Node.js. You paste the project's token once, and several clients can share one editor.
- **Claude Desktop,** or any client that only launches a command: take [Route B](#route-b--stdio), through a small Node.js server. It reads the project token and keeps the client connected across editor restarts.
- **ChatGPT, claude.ai:** they come in [another way](#chatgpt-and-claudeai).

### Route A · Native HTTP

1. The native server is on by default, on port `3000`. Only if the status bar reads **`MCP off`**, open **Edit › Project Settings › Plugins › EngineWire** and, under **Native MCP**, tick **Enable Native MCP Server**. Then restart the editor.

   <img src="assets/screenshots/settings-native-mcp.png" alt="The Native MCP section of the plugin settings, with Enable Native MCP Server ticked and the port set to 3000" width="560">

2. Read the capability token the plugin made for your project:

   ```powershell
   Get-Content "C:\Path\To\MyGame\Saved\MCP\capability-token"
   ```

   ```bash
   cat /path/to/MyGame/Saved/MCP/capability-token
   ```

3. Add the server to your client and send the token in the `X-MCP-Capability-Token` header. For Claude Code:

   ```bash
   claude mcp add --transport http unreal-engine http://127.0.0.1:3000/mcp --header "X-MCP-Capability-Token: <paste token>"
   ```

   Cursor, VS Code and the rest: [Connecting Clients](Connecting-Clients#route-a-native-http).

**Checkpoint.** When the client connects, the number in the status bar goes up. It counts open sessions: one stays counted until it expires or is closed, not only while its client is connected.

<p align="center"><img src="assets/screenshots/status-bar.png" alt="Unreal Editor status bar showing MCP :3000 (1): the native MCP server on port 3000 with one client connected" width="620"></p>

> [!IMPORTANT]
> Treat the token like a password. Anyone who has it can drive your editor. See [Security](Security#capability-tokens).

> [!TIP]
> This route is cut off whenever the editor closes, and the client may have to be reconnected by hand. To keep the client connected while the proxy opens a new editor session, take [Route B](#route-b--stdio).

### Route B · stdio

Add this to your client's MCP configuration. For Claude Desktop the file is `%APPDATA%\Claude\claude_desktop_config.json` on Windows, or `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS.

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["-y", "unreal-engine-mcp-server"],
      "env": {
        "UE_PROJECT_PATH": "C:/Path/To/MyGame"
      }
    }
  }
}
```

`UE_PROJECT_PATH` is your project folder, or its `.uproject` file. Restart the client after editing its config.

**For Claude Code, not Claude Desktop**, run this in the workspace where `.mcp.json` belongs. `--project` sets the Unreal project path, not the config destination. Review the preview before adding `--write`. See [client setup](Connecting-Clients#route-b-stdio-through-nodejs) for other targets:

```bash
npx unreal-engine-mcp-server@beta init claude --project C:/Path/To/MyGame
```

The proxy reads the project token and, from 0.6.1-beta-c, the port in `Saved/MCP/endpoint.json`. The generated entry launches the untagged npm package, which can be older than the beta. Older proxies use port 3000 unless you set `UNREAL_MCP_URL`. If the endpoint is unavailable, tool calls answer `NOT_CONNECTED`; the proxy can reconnect automatically.

### ChatGPT and claude.ai

They run in the cloud and cannot reach your machine. In the editor, **Tools › Connect AI Apps** makes a one-time link that lets in the app you paste it into: [Remote Access](Remote-Access).

## ④ Try it

<picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/step-4-night.avif"><img src="assets/pages/step-4-day.avif" alt="The number 4 with a forest on it, and a light hanging above" width="24%" align="right"></picture>

With the editor open, say to your assistant:

- *"List the actors in the current level."*<br>It looks. Nothing changes.
- *"Spawn a point light 300 units above the origin."*<br>It writes: a new actor appears in the level.
- *"Take a screenshot of the viewport."*<br>The picture comes back, so the model can check its own work.

There are [more to copy](https://enginewire.dev/unreal-mcp-prompts), and a [tutorial](https://enginewire.dev/unreal-mcp-tutorial) that builds a small game with you. At the end you play it.

Behind each of these are up to three calls to the `unreal` tool: **search** finds the capability, **describe** reads its exact parameters (skipped when a clear first hit already carries its `signature`), and **execute** runs it. [Using the Gateway](Using-the-Gateway) shows them.

> [!NOTE]
> Deletes, and some other changes such as duplicating an asset, only run with a consent grant in the call. The assistant gets the grant from `describe`, so those take one extra step. See [Security › Consent](Security#consent).

## Didn't work?

Start with the command that checks Node.js, the token and the editor's answer, all at once:

```powershell
$env:UE_PROJECT_PATH = "C:\Path\To\MyGame"; npx unreal-engine-mcp-server@beta doctor
```

```bash
UE_PROJECT_PATH=/path/to/MyGame npx unreal-engine-mcp-server@beta doctor
```

| You see | Go to |
| --- | --- |
| The client can't connect, or you get HTTP 401 | [Native HTTP client cannot connect](Troubleshooting#native-http-client-cannot-connect) |
| Every call answers `NOT_CONNECTED` | [`NOT_CONNECTED` from the stdio server](Troubleshooting#not_connected-from-the-stdio-server) |
| The plugin doesn't build | [The plugin does not build or load](Troubleshooting#the-plugin-does-not-build-or-load) |

<p align="center"><a href="Installation"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/installation-night.avif"><source type="image/avif" srcset="assets/pages/installation-day.avif"><img src="assets/pages/installation-day.webp" alt="Next: Installation" width="56%"></picture></a></p>

<p align="center"><a href="Home">Home</a> &nbsp;·&nbsp; <a href="Installation">Installation →</a></p>
