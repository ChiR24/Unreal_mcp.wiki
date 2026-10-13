<p align="center"><img src="assets/headers/Connecting-Clients.svg" alt="Get started · Connecting Clients: two routes, one tool" width="100%"></p>

Two ways for an MCP client to reach the editor. Both expose the same single `unreal` tool, so pick whichever your client handles best, and give each client **one** of them, not both.

```mermaid
flowchart LR
    q["Can your client connect to an HTTP MCP server<br/>and send a custom request header?"]
    q -- "Yes" --> A["Route A · Native HTTP"]
    q -- "No, or not sure" --> B["Route B · stdio"]
    classDef ask fill:#30363d,stroke:#8b949e,color:#f0f6fc
    classDef route fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    class q ask
    class A,B route
```

| | 🌐 Route A · Native HTTP | 🧩 Route B · stdio |
| --- | --- | --- |
| **How** | The plugin serves MCP at `http://127.0.0.1:3000/mcp` | The client launches `unreal-engine-mcp-server`, which talks to the plugin over a WebSocket on `127.0.0.1:8090` |
| **Node.js** | ❌ Not needed | ✅ 20.19 or later |
| **Capability token** | You put it in the `X-MCP-Capability-Token` header | Read from the project automatically, given `UE_PROJECT_PATH` |
| **Several clients at once** | ✅ Up to 16 sessions | Each client runs its own server process |
| **Editor must be running when the client starts** | ✅ Yes: the server lives in the editor. Not with the [proxy](#keep-the-session-across-editor-restarts). | ❌ No: the server connects on the first call |
| **After an editor restart** | The client reconnects by hand, unless it goes through the [proxy](#keep-the-session-across-editor-restarts) | The next call reconnects by itself |

The plugin must already be installed: [📦 Installation](Installation).

## Route A: native HTTP

### 1. Switch it on

In **Edit › Project Settings › Plugins › EngineWire › Native MCP** (on releases up to 0.6.0-beta-e, **Plugins › MCP Automation Bridge**):

- tick **Enable Native MCP Server** (it's off by default);
- leave **Native MCP Port** at `3000` unless something else uses it.

<p align="center"><img src="assets/screenshots/settings-native-mcp.png" alt="The Native MCP section of the plugin settings, with Enable Native MCP Server ticked and the port set to 3000" width="560"></p>

Restart the editor. **✅ Checkpoint:** the status bar shows **`MCP :3000 (0)`**, and the Output Log contains:

```text
LogMcpNativeTransport: Native MCP server started on http://127.0.0.1:3000/mcp
```

### 2. Get the capability token

With default settings, the endpoint answers **`401 Invalid capability token`** to any request without your project's token. The plugin creates the token the first time the editor starts:

```text
<YourProject>/Saved/MCP/capability-token
```

It is 64 hexadecimal characters. If you type your own **Capability Token** into the plugin settings, that value is used instead. Rotation, scoped tokens and turning the token off are covered in [🔐 Security](Security#capability-tokens).

### 3. Add the server to your client

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http unreal-engine http://127.0.0.1:3000/mcp --header "X-MCP-Capability-Token: <token>"
```

Or commit a project-scoped `.mcp.json` that reads the token from an environment variable, so the secret stays out of the repository:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "type": "http",
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "X-MCP-Capability-Token": "${UNREAL_MCP_TOKEN}"
      }
    }
  }
}
```

A call still running after 27 seconds answers anyway, with a `taskId` to read its result once the editor is done ([long calls](Using-the-Gateway#long-calls)), so a client limit per tool call of 30 seconds or more is enough. In Claude Code that limit is the `MCP_TOOL_TIMEOUT` environment variable (milliseconds).

</details>

<details>
<summary><b>Cursor</b></summary>

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "X-MCP-Capability-Token": "<token>"
      }
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b></summary>

`.vscode/mcp.json`. The `inputs` block makes VS Code ask for the token once and store it, rather than keeping it in the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "unreal-mcp-token",
      "description": "Unreal MCP capability token (Saved/MCP/capability-token)",
      "password": true
    }
  ],
  "servers": {
    "unreal-engine": {
      "type": "http",
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "X-MCP-Capability-Token": "${input:unreal-mcp-token}"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Other clients</b></summary>

Any client that supports **Streamable HTTP** and custom request headers works with the URL and header above. If yours can't send headers, use [Route B](#route-b-stdio-through-nodejs) instead, or switch off **Require Capability Token**. Read [Security › Turning the token off](Security#turning-the-token-off) first: that lets any program on your machine drive the editor.

</details>

### 4. Check it

<p align="center"><img src="assets/screenshots/status-bar.png" alt="Unreal Editor status bar showing MCP :3000 (1): the native MCP server on port 3000 with one client connected" width="620"></p>

- ✅ The status bar count goes up when the client connects: **`MCP :3000 (1)`**.
- ✅ The client lists exactly one tool from this server: `unreal`.
- ✅ The Output Log, filtered by `LogMcpNativeTransport`, shows the session and then two lines per call. Each call is logged under the internal tool and action it was routed to:

```text
LogMcpNativeTransport: MCP session initialized (active sessions: 1)
LogMcpNativeTransport: Received notification: notifications/initialized
LogMcpNativeTransport: tools/call: control_editor [play] (RequestId=DF2B071B48E19342B5BC1D92188B5605)
LogMcpNativeTransport: tools/call completed: DF2B071B48E19342B5BC1D92188B5605 (tool=control_editor, success=true)
```

### Keep the session across editor restarts

A client connected straight to `/mcp` loses its session whenever the editor closes or crashes, and has to reconnect by hand (in Claude Code, through `/mcp`). The package's **`proxy`** command sits in between: your client launches it over stdio, and it forwards everything to the plugin's endpoint. It needs Node.js 20.19 or later.

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["-y", "unreal-engine-mcp-server@beta", "proxy"],
      "env": {
        "UE_PROJECT_PATH": "C:/Path/To/MyGame"
      }
    }
  }
}
```

For Claude Code: `claude mcp add unreal-engine --env UE_PROJECT_PATH=C:/Path/To/MyGame -- npx -y unreal-engine-mcp-server@beta proxy`.

- **Editor down:** every call answers `NOT_CONNECTED` instead of failing the connection, and the client stays connected.
- **Editor back:** the next call opens a new session with the editor and runs. After an editor restart, the call that finds the old session gone is sent again once, on the new one.
- **Tool list:** the proxy keeps the editor's last tool list and instructions in a cache file, so a client that starts before the editor still sees the real `unreal` tool.
- **Token:** found the same way as on Route B: `MCP_AUTOMATION_CAPABILITY_TOKEN`, else the token file of the project in `UE_PROJECT_PATH`. It travels in the `X-MCP-Capability-Token` header.
- **Progress** notifications from the editor are relayed as they arrive.

| Variable | Default | Meaning |
| --- | --- | --- |
| `UNREAL_MCP_URL` | `http://127.0.0.1:3000/mcp` | The endpoint to forward to. Change the port when **Native MCP Port** or `MCP_NATIVE_PORT` does. |
| `UNREAL_MCP_PROXY_CACHE` | `unreal-mcp/proxy-<port>.json` in your user cache folder (`%LOCALAPPDATA%` on Windows, `$XDG_CACHE_HOME` or `~/.cache` elsewhere) | Where the tool list and instructions are kept |

## Route B: stdio through Node.js

The package is `unreal-engine-mcp-server` on npm.

> [!WARNING]
> Use the **`@beta`** tag for the 0.6 line. Plain `unreal-engine-mcp-server` still installs 0.5.30, which doesn't match a 0.6 plugin.

Two environment variables matter:

- **`UE_PROJECT_PATH`**: your project folder or its `.uproject` file. The server reads the capability token from `Saved/MCP/capability-token` and the plugin's port from `Config/DefaultGame.ini`.
- **`LOG_LEVEL`** (optional): `debug`, `info` (default), `warn` or `error`. Logs go to stderr, never stdout.

Everything else is on [⚙️ Configuration](Configuration#environment-variables-stdio-server).

<details open>
<summary><b>Claude Desktop</b></summary>

`%APPDATA%\Claude\claude_desktop_config.json` (Windows) or `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS):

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

</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add unreal-engine --env UE_PROJECT_PATH=C:/Path/To/MyGame -- npx -y unreal-engine-mcp-server@beta
```

On native Windows, put `cmd /c` before `npx`.

</details>

<details>
<summary><b>Cursor, Windsurf, VS Code and others</b></summary>

The same `command` / `args` / `env` block as Claude Desktop works in Cursor (`~/.cursor/mcp.json`), Windsurf (`~/.codeium/windsurf/mcp_config.json`) and most other clients. VS Code uses `"servers"` instead of `"mcpServers"` and needs `"type": "stdio"`.

</details>

> [!TIP]
> If a Windows client reports that it can't find `npx`, launch it through `cmd`: `"command": "cmd"` with `"args": ["/c", "npx", "-y", "unreal-engine-mcp-server@beta"]`.

### From a clone

After `npm install` and `npm run build` in the repository, point the client at the built server:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "node",
      "args": ["C:/Path/To/Unreal_mcp/dist/cli.js"],
      "env": {
        "UE_PROJECT_PATH": "C:/Path/To/MyGame"
      }
    }
  }
}
```

### Docker

The repository's `Dockerfile` builds an image that runs the stdio server:

```bash
docker build -t unreal-mcp .
```

The container has to reach the editor's WebSocket, which only listens on `127.0.0.1`, so this is practical on Linux with host networking. The container can't read your project folder, so pass the token directly:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "--network", "host", "-e", "MCP_AUTOMATION_CAPABILITY_TOKEN", "unreal-mcp"],
      "env": {
        "MCP_AUTOMATION_CAPABILITY_TOKEN": "<token>"
      }
    }
  }
}
```

Use `-i` without `-t`: a TTY corrupts the JSON-RPC stream.

### Check it

- ✅ The client lists one tool from this server, `unreal`, even while the editor is closed.
- ✅ The first call connects to the editor. If the editor isn't running, calls answer `NOT_CONNECTED` and name the address they tried, for example `ws://127.0.0.1:8090`.
- 🔎 Run with `LOG_LEVEL=debug` to see the connection attempts and handshake in the client's server log.

## Several editors, several clients

| Setup | How |
| --- | --- |
| **Two editors, native route** | Give each editor its own port. Set `MCP_NATIVE_PORT` in the environment that launches the editor (it overrides **Native MCP Port** without touching the project's config), then point each client entry at its port. |
| **Two editors, stdio route** | Give each project different **Listen Ports** (for example `8092,8093`) and set each client entry's `UE_PROJECT_PATH` to its project. The server dials the first port listed in that project's settings. |
| **Several clients, one editor** | The native route serves up to 16 sessions at once, for example Claude Code and Cursor side by side. |

Starting a second editor on port `3001` from PowerShell:

```powershell
$env:MCP_NATIVE_PORT = "3001"; & "C:\Program Files\Epic Games\UE_5.7\Engine\Binaries\Win64\UnrealEditor.exe" "C:\Path\To\OtherGame\OtherGame.uproject"
```

## Tell the assistant about your project

**Server Instructions**, in the Native MCP settings, is free text that the plugin appends to the instructions native clients receive when they connect. Most clients add those instructions to the model's context once per session. Use it for conventions:

> *All gameplay Blueprints live under /Game/Core/Blueprints. Widgets are named WBP_\*.*

On the stdio route, put the same text in your client's own project instructions, for example `CLAUDE.md` for Claude Code.

## Remote machines

Both routes listen on loopback only. Reaching the editor from another machine takes deliberate settings on both sides: see [🔐 Security › LAN access](Security#lan-access).

---

<div align="center">

[← 📦 Installation](Installation) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [🧭 Using the Gateway →](Using-the-Gateway)

</div>
