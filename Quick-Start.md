# Quick Start

The shortest route from nothing to an AI assistant working in your editor. Every step links to the full page if you need more.

**You need:**

- Unreal Engine 5.0 to 5.8 on Windows, macOS or Linux.
- A project with C++ code (a `Source/` folder). A Blueprint-only project cannot compile the plugin; add any C++ class through **Tools > New C++ Class**, or use prebuilt binaries ([Installation](Installation#option-c-prebuilt-binaries)).
- An MCP client such as Claude Code, Claude Desktop, Cursor or VS Code.
- Node.js 20.19 or later, but only if you take route B in step 3.

## 1. Add the plugin to your project

1. On the [Releases page](https://github.com/ChiR24/Unreal_mcp/releases), open the newest `v0.6` pre-release ([v0.6.0-beta-b](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.0-beta-b) at the time of writing) and download `McpAutomationBridge-plugin-<version>.zip`.
2. The zip contains `plugins/McpAutomationBridge/`. Copy the `McpAutomationBridge` folder into your project:

   ```text
   MyGame/
   ├── MyGame.uproject
   └── Plugins/
       └── McpAutomationBridge/
           ├── McpAutomationBridge.uplugin
           └── Source/
   ```

## 2. Open the project

Open `MyGame.uproject`. Unreal asks whether to rebuild the missing modules: choose **Yes**. The plugin is large, so the first build can take several minutes.

If you get *"Engine modules cannot be compiled at runtime. Please build through your IDE"* instead, build the project once in Visual Studio, Rider or Xcode and open it again. See [Troubleshooting](Troubleshooting#the-plugin-does-not-build-or-load).

When the editor is up, the status bar in the bottom-right corner shows **MCP off**. That means the plugin loaded, and its built-in HTTP server is still switched off.

## 3. Connect your client

Pick one route:

| | Route A: native HTTP | Route B: stdio through Node.js |
| --- | --- | --- |
| Needs Node.js | No | Yes, 20.19+ |
| Capability token | You copy it into the client config once | Read from the project automatically |
| Good for | Claude Code, Cursor, VS Code, anything that supports Streamable HTTP with headers | Claude Desktop, and any client that only launches local commands |

### Route A: native HTTP

1. In the editor, open **Edit > Project Settings > Plugins > MCP Automation Bridge**, and under **Native MCP** tick **Enable Native MCP Server**. The port defaults to `3000`.
2. Restart the editor. The status bar now reads **MCP :3000 (0)**: the port, then the number of connected clients.
3. Read the capability token the plugin generated for this project:

   ```powershell
   Get-Content "C:\Path\To\MyGame\Saved\MCP\capability-token"
   ```

   ```bash
   cat /path/to/MyGame/Saved/MCP/capability-token
   ```

4. Register the server with your client, sending the token in the `X-MCP-Capability-Token` header. For Claude Code:

   ```bash
   claude mcp add --transport http unreal-engine http://127.0.0.1:3000/mcp --header "X-MCP-Capability-Token: <paste token>"
   ```

   Cursor, VS Code and the rest are in [Connecting Clients](Connecting-Clients#route-a-native-http).

Treat the token like a password: anyone who has it can drive your editor. See [Security](Security#capability-tokens).

### Route B: stdio through Node.js

Add this to your client's MCP configuration. For Claude Desktop the file is `%APPDATA%\Claude\claude_desktop_config.json` on Windows and `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS.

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

`UE_PROJECT_PATH` is the project folder (or its `.uproject` file). The server uses it to find the capability token and the plugin's port, so there is nothing else to set.

`@beta` matters: without it npm serves 0.5.30, which does not match a 0.6 plugin. Restart the client after editing its config.

## 4. Try it

With the editor open, ask your assistant something small:

> List the actors in the current level.

> Spawn a point light 300 units above the origin and take a screenshot of the viewport.

Behind the scenes, each step is three calls to the `unreal` tool: `search` to find the capability, `describe` to read its exact parameters, and `execute` to run it. [Using the Gateway](Using-the-Gateway) shows those calls in detail.

Some actions, mostly ones that delete or overwrite work, only run with a consent grant in the call. The assistant gets the grant from `describe`, so those actions take one extra step. See [Security](Security#consent).

## Didn't work?

| Symptom | Where to look |
| --- | --- |
| Client says the server failed to connect, or HTTP 401 | [Troubleshooting: native HTTP](Troubleshooting#native-http-client-cannot-connect) |
| `NOT_CONNECTED` from every call | [Troubleshooting: stdio bridge](Troubleshooting#not_connected-from-the-stdio-server) |
| Plugin does not build | [Troubleshooting: build](Troubleshooting#the-plugin-does-not-build-or-load) |

Next: [Connecting Clients](Connecting-Clients) for other clients and setups, or [Using the Gateway](Using-the-Gateway) to see how the assistant works with the editor.
