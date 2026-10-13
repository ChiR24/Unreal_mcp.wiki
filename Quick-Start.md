<p align="center"><img src="assets/headers/Quick-Start.svg" alt="Get started · Quick Start: ten minutes to your first prompt" width="100%"></p>

From an empty project to an AI assistant working in your editor, in about ten minutes: ① add the plugin, ② open the project, ③ connect a client, ④ try it.

## Before you start

| | You need |
| :---: | --- |
| 🎮 | **Unreal Engine 5.0 – 5.8** on Windows, macOS or Linux |
| 🧱 | **A project with C++ code**, meaning it has a `Source/` folder. Blueprint-only? Add any class through **Tools › New C++ Class**, or use [prebuilt binaries](Installation#option-c-prebuilt-binaries). |
| 🤖 | **An MCP client**: Claude Code, Claude Desktop, Cursor, VS Code, … |
| 🟩 | **Node.js 20.19 or later**, only if you take Route B in step 3 |

## ① Add the plugin

1. On the [Releases page](https://github.com/ChiR24/Unreal_mcp/releases), open the newest **`v0.6`** pre-release and download the plugin zip, `EngineWire-plugin-<version>.zip`.
2. The zip contains `plugins/EngineWire/`. Copy that `EngineWire` folder into your project's `Plugins` folder:

```text
MyGame/
├── MyGame.uproject
└── Plugins/
    └── EngineWire/
        ├── EngineWire.uplugin
        └── Source/
```

> [!NOTE]
> The plugin was called **MCP Automation Bridge** until the rename to EngineWire on the `dev` branch. Releases up to [v0.6.0-beta-e](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.0-beta-e) still ship it that way: `McpAutomationBridge-plugin-<version>.zip`, a `McpAutomationBridge` folder, and settings under **Plugins › MCP Automation Bridge**. Every step on this page works the same with the old name.

## ② Open the project

Open `MyGame.uproject`. When Unreal asks whether to rebuild the missing modules, choose **Yes**. The plugin is large, so the first build can take several minutes.

**✅ Checkpoint:** the status bar in the editor's bottom-right corner shows **`MCP off`**. That means the plugin loaded, and its built-in HTTP server is simply switched off for now.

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
- ✅ Works with any MCP client
- ✏️ Needs Node.js 20.19+

**Best for:** Claude Desktop, or clients that only launch local commands

</td>
</tr>
</table>

### Route A · Native HTTP

1. In the editor, open **Edit › Project Settings › Plugins › EngineWire**. Under **Native MCP**, tick **Enable Native MCP Server**. The port defaults to `3000`.

   <img src="assets/screenshots/settings-native-mcp.png" alt="The Native MCP section of the plugin settings, with Enable Native MCP Server ticked and the port set to 3000" width="560">

2. Restart the editor. **✅ Checkpoint:** the status bar reads **`MCP :3000 (0)`**, meaning the port and the number of connected clients.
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
> A session on this route ends whenever the editor closes, so the client has to reconnect. To keep one session through editor restarts, put the package's `proxy` command in between: [🔌 Connecting Clients](Connecting-Clients#keep-the-session-across-editor-restarts).

### Route B · stdio

Add this to your client's MCP configuration. For Claude Desktop the file is `%APPDATA%\Claude\claude_desktop_config.json` on Windows, or `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS.

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["-y", "unreal-engine-mcp-server@beta"],
      "env": {
        "UE_PROJECT_PATH": "C:/Path/To/MyGame"
      }
    }
  }
}
```

`UE_PROJECT_PATH` is your project folder (or its `.uproject` file). The server uses it to find the capability token and the plugin's port, so there is nothing else to set. Restart the client after editing its config.

> [!WARNING]
> Keep the `@beta` tag. Without it, npm installs 0.5.30, which doesn't match a 0.6 plugin.

## ④ Try it

With the editor open, ask your assistant:

| Ask | What happens |
| --- | --- |
| *"List the actors in the current level."* | A read: nothing changes |
| *"Spawn a point light 300 units above the origin."* | A write: a new actor appears in the level |
| *"Take a screenshot of the viewport."* | The image comes back, so the model can check its own work |

Behind the scenes, each step is three calls to the `unreal` tool: **search** to find the capability, **describe** to read its exact parameters, and **execute** to run it. [🧭 Using the Gateway](Using-the-Gateway) shows those calls.

> [!NOTE]
> Deletes, and some other changes such as duplicating an asset, only run with a consent grant in the call. The assistant gets the grant from `describe`, so those take one extra step. See [Security › Consent](Security#consent).

## Didn't work?

| Symptom | Go to |
| --- | --- |
| The client can't connect, or you get HTTP 401 | [Native HTTP client cannot connect](Troubleshooting#native-http-client-cannot-connect) |
| Every call answers `NOT_CONNECTED` | [`NOT_CONNECTED` from the stdio server](Troubleshooting#not_connected-from-the-stdio-server) |
| The plugin doesn't build | [The plugin does not build or load](Troubleshooting#the-plugin-does-not-build-or-load) |

---

<div align="center">

[← 🏠 Home](Home) &nbsp;·&nbsp; [📦 Installation →](Installation)

</div>
