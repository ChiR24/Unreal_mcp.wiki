# Connecting Clients

There are two ways for an MCP client to reach the editor. Both expose the same single `unreal` tool, so pick whichever your client supports best. Give a client **one** of them, not both, or it will see the tool twice.

| | Route A: native HTTP | Route B: stdio through Node.js |
| --- | --- | --- |
| How | The plugin serves MCP (Streamable HTTP) at `http://127.0.0.1:3000/mcp` | The client launches `unreal-engine-mcp-server`, which talks to the plugin over a WebSocket on `127.0.0.1:8090` |
| Needs Node.js | No | Yes, 20.19 or later |
| Capability token | The client sends it in the `X-MCP-Capability-Token` header | The server reads it from the project, given `UE_PROJECT_PATH` |
| Several clients at once | Yes, up to 16 sessions | Each client runs its own server process |
| Editor must be running when the client starts | Yes: the server lives in the editor | No: the server starts on its own and connects on the first call |

The plugin must already be installed: [Installation](Installation).

## Route A: native HTTP

### 1. Switch it on

**Edit > Project Settings > Plugins > MCP Automation Bridge > Native MCP**:

- **Enable Native MCP Server**: on (it is off by default).
- **Native MCP Port**: `3000` unless something else uses it.

Restart the editor. The status bar should show **MCP :3000 (0)**, and the Output Log should contain:

```text
LogMcpNativeTransport: Native MCP server started on http://127.0.0.1:3000/mcp
```

`GET /mcp` opens the event stream, `POST /mcp` carries JSON-RPC and `DELETE /mcp` ends a session. You don't need to know that unless you are writing your own client.

### 2. Get the capability token

With default settings the endpoint answers `401 Invalid capability token` to any request that doesn't carry the project's token. The plugin creates the token the first time the editor starts, at:

```text
<YourProject>/Saved/MCP/capability-token
```

It is 64 hexadecimal characters. If you set **Capability Token** in the plugin settings yourself, that value is used instead of the file. Rotating, disabling and scoped tokens are covered in [Security](Security#capability-tokens).

### 3. Add the server to your client

#### Claude Code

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

Long editor operations (lighting builds, imports, packaging) can outlast a client's per-call time limit. In Claude Code, raise it with the `MCP_TOOL_TIMEOUT` environment variable (milliseconds).

#### Cursor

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

#### VS Code

`.vscode/mcp.json`. The `inputs` block makes VS Code ask for the token once and store it, instead of keeping it in the file:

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

#### Other clients

Any client that supports Streamable HTTP and custom request headers works with the URL and header above. If your client can't send headers, either use [Route B](#route-b-stdio-through-nodejs), or switch off **Require Capability Token**. The second option lets any program on your machine drive the editor; read [Security](Security#turning-the-token-off) first.

### 4. Check it

- The status bar count goes up when the client connects: **MCP :3000 (1)**.
- The Output Log shows `MCP session initialized (active sessions: 1)`, then a `tools/call: ...` line for every call. Filter by `LogMcpNativeTransport`.
- The client lists exactly one tool from this server: `unreal`.

## Route B: stdio through Node.js

The package is `unreal-engine-mcp-server` on npm. Use the `@beta` tag for the 0.6 line: plain `unreal-engine-mcp-server` still installs 0.5.30, which does not match a 0.6 plugin.

Two environment variables matter:

- `UE_PROJECT_PATH`: your project folder or its `.uproject` file. The server reads the capability token from `Saved/MCP/capability-token` and the plugin's port from the project's `Config/DefaultGame.ini`.
- `LOG_LEVEL` (optional): `debug`, `info` (default), `warn` or `error`. Logs go to stderr, never stdout.

Everything else is on [Configuration](Configuration#environment-variables-stdio-server).

#### Claude Desktop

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

If a client on Windows reports that it cannot find `npx`, launch it through `cmd`: `"command": "cmd"` with `"args": ["/c", "npx", "-y", "unreal-engine-mcp-server@beta"]`.

#### Claude Code

```bash
claude mcp add unreal-engine --env UE_PROJECT_PATH=C:/Path/To/MyGame -- npx -y unreal-engine-mcp-server@beta
```

On native Windows, put `cmd /c` before `npx`.

#### Cursor, Windsurf and others

The same `command` / `args` / `env` block as Claude Desktop works in Cursor (`~/.cursor/mcp.json`), Windsurf (`~/.codeium/windsurf/mcp_config.json`) and most other clients. VS Code uses `"servers"` instead of `"mcpServers"` and needs `"type": "stdio"`.

#### From a clone

After `npm install` and `npm run build` in the repository:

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

#### Docker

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

- The client lists one tool from this server, `unreal`, even while the editor is closed.
- The first call connects to the editor. If the editor isn't running, calls answer `NOT_CONNECTED` and name the address they tried, for example `ws://127.0.0.1:8090`.
- Run with `LOG_LEVEL=debug` to see the connection attempts and the handshake in the client's server log.

## Several editors, several clients

- **Two editors at once, native route**: give each editor its own port. Set `MCP_NATIVE_PORT` in the environment that launches the editor (it overrides **Native MCP Port** without touching the project's config), then point each client entry at its port.

  ```powershell
  $env:MCP_NATIVE_PORT = "3001"; & "C:\Program Files\Epic Games\UE_5.7\Engine\Binaries\Win64\UnrealEditor.exe" "C:\Path\To\OtherGame\OtherGame.uproject"
  ```

- **Two editors at once, stdio route**: give each project different **Listen Ports** (for example `8092,8093`) and set each client entry's `UE_PROJECT_PATH` to its project. The server dials the first port listed in that project's settings.
- **Several clients, one editor**: the native route serves up to 16 sessions at once, for example Claude Code and Cursor side by side.

## Tell the assistant about your project

**Server Instructions** in the Native MCP settings is free text that the plugin appends to the instructions a native-route client receives when it connects. Use it for project conventions, for example "All gameplay Blueprints live under /Game/Core/Blueprints; name widgets WBP_*". Most clients add these instructions to the model's context once per session. On the stdio route, put the same text in your client's own project instructions (for example `CLAUDE.md` for Claude Code).

## Remote machines

Both routes listen on loopback only. Reaching the editor from another machine takes deliberate settings on both sides; see [Security](Security#lan-access).
