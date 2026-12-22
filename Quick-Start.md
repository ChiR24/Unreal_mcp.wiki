<p align="center"><img src="assets/headers/Quick-Start.svg" alt="Get started · Quick Start: ten minutes to your first prompt" width="100%"></p>

From an empty project to an AI assistant working in your editor, in about ten minutes: ① add the plugin, ② open the project, ③ connect a client, ④ try it.

## Before you start

| | You need |
| :---: | --- |
| 🎮 | **Unreal Engine 5.0 – 5.9** on Windows, macOS or Linux |
| 🧱 | **Any project** with the Fab build, Blueprint-only included. Building from source needs **a project with C++ code**, meaning it has a `Source/` folder; a Blueprint-only one can add any class through **Tools › New C++ Class**, or use [prebuilt binaries](Installation#option-c-prebuilt-binaries). |
| 🤖 | **An MCP client**: Claude Code, Claude Desktop, Cursor, VS Code, … (ChatGPT and claude.ai: [☁️ Remote Access](Remote-Access)) |
| 🟩 | **Node.js 20.19 or later**, only if you take Route B in step 3 |

## ① Add the plugin

**🛒 From Fab (no compiler).** Get [EngineWire on Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc). In the Epic Games Launcher, open **Unreal Engine › Library › Fab Library**, find **EngineWire** and click **Install to Engine** for your engine version. Open your project, enable **EngineWire** in **Edit › Plugins** and restart the editor. There is nothing to build, so go straight to the checkpoint in ②.

**📦 From a release.**

1. On the [Releases page](https://github.com/ChiR24/Unreal_mcp/releases), take the newest **0.6.1 beta** (marked Pre-release), the one this wiki describes, or the stable **0.6.0** (marked Latest), and download the plugin zip, `EngineWire-plugin-<version>.zip`.
2. The zip contains a `plugins/` folder with `EngineWire` and, in the betas, its 16 bridge plugins. Copy them into your project's `Plugins` folder:

```text
MyGame/
├── MyGame.uproject
└── Plugins/
    ├── EngineWire/
    ├── EngineWireDMX/
    ├── EngineWireGroom/
    └── …
```

   The bridges are off until you need one ([what each is for](Installation#bridge-plugins)); `EngineWire` alone is enough to start.

> [!NOTE]
> The plugin was called **MCP Automation Bridge** until 0.6.0-beta-f renamed it EngineWire. Releases up to [v0.6.0-beta-e](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.0-beta-e) ship it that way: `McpAutomationBridge-plugin-<version>.zip`, a `McpAutomationBridge` folder, and settings under **Plugins › MCP Automation Bridge**. Every step on this page works the same with the old name.

## ② Open the project

Open `MyGame.uproject`. From a release, Unreal asks whether to rebuild the missing modules: choose **Yes**. The plugin is large, so the first build can take several minutes.

**✅ Checkpoint:** the status bar in the editor's bottom-right corner shows **`MCP :3000 (0)`**: the plugin loaded and serves MCP on port 3000, with no client yet. If it reads **`MCP off`**, the server is switched off, which is how the 0.6.0 Fab build came: see step 1 of Route A.

> [!TIP]
> *"Engine modules cannot be compiled at runtime"* instead of the rebuild prompt? Build the project once in Visual Studio, Rider or Xcode, then open it again. More in [🩺 Troubleshooting](Troubleshooting#the-plugin-does-not-build-or-load).

## ③ Connect a client

Pick one route:

<table>
<tr>
<td width="50%" valign="top">

**🌐 Route A · Native HTTP**

The plugin serves MCP itself.

- ✅ No Node.js
- ✅ Several clients can share one editor
- ✏️ You paste the capability token into the client once

**Best for:** Claude Code, Cursor, VS Code

</td>
<td width="50%" valign="top">

**🧩 Route B · stdio**

Your client launches a small Node.js server.

- ✅ Token picked up automatically
- ✅ Keeps the session when the editor restarts
- ✏️ Needs Node.js 20.19+

**Best for:** Claude Desktop, or clients that only launch local commands

</td>
</tr>
</table>

### Route A · Native HTTP

1. The native server is on by default, on port `3000`. Only if the status bar reads **`MCP off`**, open **Edit › Project Settings › Plugins › EngineWire** and, under **Native MCP**, tick **Enable Native MCP Server**.

   <img src="assets/screenshots/settings-native-mcp.png" alt="The Native MCP section of the plugin settings, with Enable Native MCP Server ticked and the port set to 3000" width="560">

2. If you ticked it, restart the editor. **✅ Checkpoint:** the status bar reads **`MCP :3000 (0)`**, meaning the port and the number of open sessions (a session stays counted until it expires or is closed, not only while its client is connected).
3. Read the capability token the plugin generated for your project:

   ```powershell
   Get-Content "C:\Path\To\MyGame\Saved\MCP\capability-token"
   ```

   ```bash
   cat /path/to/MyGame/Saved/MCP/capability-token
   ```

4. Add the server to your client and send the token in the `X-MCP-Capability-Token` header. For Claude Code:

   ```bash
   claude mcp add --transport http unreal-engine http://127.0.0.1:3000/mcp --header "X-MCP-Capability-Token: <paste token>"
   ```

   Cursor, VS Code and the rest: [🔌 Connecting Clients](Connecting-Clients#route-a-native-http).

**✅ Checkpoint:** when the client connects, the count in the status bar goes up:

<p align="center"><img src="assets/screenshots/status-bar.png" alt="Unreal Editor status bar showing MCP :3000 (1): the native MCP server on port 3000 with one client connected" width="620"></p>

> [!IMPORTANT]
> Treat the token like a password. Anyone who has it can drive your editor. See [🔐 Security](Security#capability-tokens).

> [!TIP]
> This route is cut off whenever the editor closes, and the client may have to be reconnected by hand. To keep one session through editor restarts, take [Route B](#route-b--stdio): its server stays up while the editor is down.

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

Or let the package write the entry (new in the 0.6.1 betas): `npx unreal-engine-mcp-server@beta init claude --project C:/Path/To/MyGame` shows it for Claude Code's `.mcp.json` (also `cursor`, `vscode`, `gemini` and `codex`), and `--write` saves it, keeping the file's other servers.

`UE_PROJECT_PATH` is your project folder (or its `.uproject` file). The server reads the capability token from it and, from 0.6.1-beta-c, the port the editor listens on (`Saved/MCP/endpoint.json`), and relays every call there; an older server calls port 3000 unless `UNREAL_MCP_URL` names another. Restart the client after editing its config. While the editor is closed every tool call answers `NOT_CONNECTED` (the server still answers `initialize`, `ping` and the tool list itself); the first call after it is back goes through, with no reconnect.

### ChatGPT and claude.ai

They run in the cloud and cannot reach your machine. In the editor, **Tools › Connect AI Apps** makes a one-time link that lets in the app you paste it into: [☁️ Remote Access](Remote-Access).

## ④ Try it

With the editor open, ask your assistant:

| Ask | What happens |
| --- | --- |
| *"List the actors in the current level."* | A read: nothing changes |
| *"Spawn a point light 300 units above the origin."* | A write: a new actor appears in the level |
| *"Take a screenshot of the viewport."* | The image comes back, so the model can check its own work |

Behind the scenes, each step is up to three calls to the `unreal` tool: **search** to find the capability, **describe** to read its exact parameters (skipped when a clear first hit already carries its `signature`), and **execute** to run it. [🧭 Using the Gateway](Using-the-Gateway) shows those calls.

> [!NOTE]
> Deletes, and some other changes such as duplicating an asset, only run with a consent grant in the call. The assistant gets the grant from `describe`, so those take one extra step. See [Security › Consent](Security#consent).

## Didn't work?

| Symptom | Go to |
| --- | --- |
| The client can't connect, or you get HTTP 401 | [Native HTTP client cannot connect](Troubleshooting#native-http-client-cannot-connect) |
| Something does not connect and you don't know what | `npx unreal-engine-mcp-server@beta doctor` checks Node.js, the token and the editor's answer |
| Every call answers `NOT_CONNECTED` | [`NOT_CONNECTED` from the stdio server](Troubleshooting#not_connected-from-the-stdio-server) |
| The plugin doesn't build | [The plugin does not build or load](Troubleshooting#the-plugin-does-not-build-or-load) |

---

<div align="center">

[← 🏠 Home](Home) &nbsp;·&nbsp; [📦 Installation →](Installation)

</div>
