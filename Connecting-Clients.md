<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/connecting-night.webp"><source type="video/mp4" srcset="assets/pages/connecting-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/connecting-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/connecting-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/connecting-day.avif"><source type="image/avif" srcset="assets/pages/connecting-day.avif"><img src="assets/pages/connecting-day.webp" alt="PLUG IN. The full stop is a socket with a red plug marked CLAUDE CODE in it. Four more plugs lie ready: CURSOR, VS CODE, CLAUDE DESKTOP and ANY OTHER." width="100%"></picture></p>

At the end of this page your client lists one tool, `unreal`, and the editor's status bar counts it in. The plugin must already be installed: [Installation](Installation).

There are two ways in for a client on your machine. Both end at the same tool, so pick one for each client, not both.

<p><a href="#route-a-native-http"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/connecting-1-night.avif"><img src="assets/streets/connecting-1-day.avif" alt="HTTP: Route A, straight into the editor" width="50%" align="top"></picture></a><a href="#route-b-stdio-through-nodejs"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/connecting-2-night.avif"><img src="assets/streets/connecting-2-day.avif" alt="stdio: Route B, through Node.js" width="50%" align="top"></picture></a></p>

| | Route A · Native HTTP | Route B · stdio |
| --- | --- | --- |
| **Pick it when** | your client can connect to an HTTP MCP server **and** send a custom request header | it cannot, or you are not sure |
| **How** | The plugin serves MCP at `http://127.0.0.1:3000/mcp` | The client launches `unreal-engine-mcp-server`, which relays every call to that same `/mcp` |
| **Node.js** | Not needed | 20.19 or later |
| **Capability token** | You put it in the `X-MCP-Capability-Token` header | Read from the project automatically, given `UE_PROJECT_PATH` |
| **Several clients at once** | Yes, up to 16 sessions | Each client runs its own server process |
| **Editor must be running when the client starts** | Yes: the server lives in the editor | No: calls answer `NOT_CONNECTED` until it is up |
| **After an editor restart** | The client is cut off and may need reconnecting by hand | The next call goes through by itself ([details](#keep-the-session-across-editor-restarts)) |

An app that runs in the cloud, such as ChatGPT or claude.ai, has a way of its own: [Remote Access](Remote-Access).

## Route A: native HTTP

### 1. Switch it on

In **Edit › Project Settings › Plugins › EngineWire › Native MCP** (on releases up to 0.6.0-beta-e, **Plugins › MCP Automation Bridge**):

- **Enable Native MCP Server** is on by default (the 0.6.0 Fab build shipped with it off);
- leave **Native MCP Port** at `3000` unless something else uses it, or you work with [several projects at once](#several-editors-several-clients).

<p align="center"><img src="assets/screenshots/settings-native-mcp.png" alt="The Native MCP section of the plugin settings, with Enable Native MCP Server ticked and the port set to 3000" width="560"></p>

Restart the editor after changing either. **Checkpoint:** the status bar shows **`MCP :3000 (0)`**, and the Output Log contains:

```text
LogMcpNativeTransport: Native MCP server started on http://127.0.0.1:3000/mcp
```

### 2. Get the capability token

With default settings, the endpoint answers **`401 Invalid capability token`** to any request without your project's token. The plugin creates the token the first time the editor starts:

```text
<YourProject>/Saved/MCP/capability-token
```

It is 64 hexadecimal characters. If you type your own **Capability Token** into the plugin settings, that value is used instead; the stdio server does not read the settings, so give it the same value as `MCP_AUTOMATION_CAPABILITY_TOKEN`. Rotation, scoped tokens and turning the token off are covered in [Security](Security#capability-tokens).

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

An ordinary call still running after about 27 seconds returns a `taskId` ([long calls](Using-the-Gateway#long-calls)). A 30-second client limit leaves little room for network delays. Follow the task instead of repeating the write.

</details>

<details>
<summary><b>Cursor</b>, now Grok Build</summary>

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project. The files kept their old name:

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

Any client that supports **Streamable HTTP** and custom request headers works with the URL and header above. If yours can't send headers, use [Route B](#route-b-stdio-through-nodejs) instead. Keep **Require Capability Token** on.

</details>

### 4. Check it

<p align="center"><img src="assets/screenshots/status-bar.png" alt="Unreal Editor status bar showing MCP :3000 (1): the native MCP server on port 3000 with one client connected" width="620"></p>

- The status bar count goes up when the client connects: **`MCP :3000 (1)`**.
- The client lists exactly one tool from this server: `unreal`.
- The Output Log, filtered by `LogMcpNativeTransport`, shows the session and then two lines per call. Each call is logged under the internal tool and action it was routed to:

```text
LogMcpNativeTransport: MCP session initialized (active sessions: 1)
LogMcpNativeTransport: Received notification: notifications/initialized
LogMcpNativeTransport: tools/call: control_editor [play] (RequestId=DF2B071B48E19342B5BC1D92188B5605)
LogMcpNativeTransport: tools/call completed: DF2B071B48E19342B5BC1D92188B5605 (tool=control_editor, success=true)
```

> [!TIP]
> A client connected straight to `/mcp` is cut off whenever the editor closes or crashes, and may have to be reconnected by hand once it is back (in Claude Code, through `/mcp`). Route B keeps it: see [Keep the session across editor restarts](#keep-the-session-across-editor-restarts).

## Route B: stdio through Node.js

The package is `unreal-engine-mcp-server` on npm: a small stdio proxy in front of the plugin's native server, which must be on for editor calls ([step 1 of Route A](#1-switch-it-on)). It answers `initialize` and `ping` itself and relays tool calls to the editor. The proxy version determines whether it discovers the project's port.

**Let it write the config for you.** Run this where the config file belongs (for Claude Code, Cursor and VS Code, your workspace):

```bash
npx unreal-engine-mcp-server@beta init claude --project C:/Path/To/MyGame
```

The preview writes nothing. Review it privately: it can include other servers' settings. `--write` updates `unreal-engine` in the current folder's JSON config for `claude` (Claude Code, not Desktop), `cursor`, `vscode` or `gemini`. `codex` uses the home folder's `.codex/config.toml`; edit an existing server section by hand. `--project` sets `UE_PROJECT_PATH`, not the config location. The entry launches the untagged npm package (`cmd /c npx` on Windows), even when `init` itself ran with `@beta`.

**Or add it by hand.**

<details open>
<summary><b>Claude Desktop</b></summary>

`%APPDATA%\Claude\claude_desktop_config.json` (Windows) or `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS):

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

</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add unreal-engine --env UE_PROJECT_PATH=C:/Path/To/MyGame -- npx -y unreal-engine-mcp-server
```

On native Windows, put `cmd /c` before `npx`.

</details>

<details>
<summary><b>Cursor, Devin Desktop (once Windsurf), VS Code and others</b></summary>

The same `command` / `args` / `env` block as for Claude Desktop goes into the file of Cursor (`~/.cursor/mcp.json`), of Devin Desktop, which was called Windsurf until June 2026 (`~/.config/devin/mcp_config.json`, on Windows `%APPDATA%\devin\mcp_config.json`), and of most other clients. VS Code uses `"servers"` instead of `"mcpServers"` and needs `"type": "stdio"`.

</details>

Two environment variables matter:

| Variable | What it is |
| --- | --- |
| `UE_PROJECT_PATH` | Your project folder or its `.uproject` file. The server reads two things from it: the capability token (`Saved/MCP/capability-token`) and, from 0.6.1-beta-c, the port the editor listens on (`Saved/MCP/endpoint.json`). |
| `LOG_LEVEL` | Optional: `debug`, `info` (default), `warn` or `error`. Logs go to stderr, never stdout. |

Everything else is on [Configuration](Configuration#environment-variables-stdio-server).

> [!TIP]
> If a Windows client reports that it can't find `npx`, launch it through `cmd`: `"command": "cmd"` with `"args": ["/c", "npx", "-y", "unreal-engine-mcp-server"]`.

### Keep the session across editor restarts

The stdio connection stays open while the editor is down. The proxy replaces the upstream session; it does not preserve the editor's in-memory state:

- **Editor down:** tool calls answer `NOT_CONNECTED` and the client stays connected to the proxy. Where crash and in-flight records are available, the proxy can identify the interrupted call. Check its effect before repeating it.
- **Editor back:** the next call opens a new session with the editor and runs. After an editor restart, the call that finds the old session gone is sent again once, on the new one.
- **Tool list:** the server keeps the editor's last tool list and instructions in a cache file, so a client that starts before the editor still sees the real `unreal` tool (on a first run, before any list was kept, a short placeholder `unreal` tool stands in until the editor answers).
- **Token:** `MCP_AUTOMATION_CAPABILITY_TOKEN`, else the token file of the project in `UE_PROJECT_PATH`, read on every request. It travels in the `X-MCP-Capability-Token` header.
- **Progress** notifications from the editor are relayed as they arrive.

| Variable | Default | Meaning |
| --- | --- | --- |
| `UNREAL_MCP_URL` | from 0.6.1-beta-c the port in the project's `Saved/MCP/endpoint.json`, else `http://127.0.0.1:3000/mcp` | A fixed endpoint to forward to, for an editor on another machine. Setting it turns the endpoint file off. |
| `UNREAL_MCP_PROXY_CACHE` | `unreal-mcp/proxy-<port>.json` in your user cache folder (`%LOCALAPPDATA%` on Windows, `$XDG_CACHE_HOME` or `~/.cache` elsewhere) | Where the tool list and instructions are kept |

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

The container has to reach the editor's native server, which only listens on `127.0.0.1`, so this is practical on Linux with host networking. The container can't read your project folder, so pass the token directly:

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
- The first call connects to the editor. If the editor isn't running, calls answer `NOT_CONNECTED` and name the address they tried, for example `http://127.0.0.1:3000/mcp`.
- The client's server log shows `connected to <address>` when the server reaches the editor, and `lost <address>` when the editor goes away.
- `npx unreal-engine-mcp-server@beta doctor`, with `UE_PROJECT_PATH` set, checks Node.js, the token (its value is never shown), where the editor listens, whether it answers, and whether both sides run the same version.

## Several editors, several clients

| Setup | How |
| --- | --- |
| **Two projects, stdio route** | From 0.6.1-beta-c: set **Native MCP Port** to `0` in each project: it then gets a port of its own, the same on every start, and writes it to `Saved/MCP/endpoint.json`. Each client entry only needs its own `UE_PROJECT_PATH`. |
| **Two projects, native route** | The same setting; then put each project's port (from `Saved/MCP/endpoint.json`) in its client entry. Or pick the ports yourself with `MCP_NATIVE_PORT`, below. |
| **Several clients, one editor** | The native route serves up to 16 sessions at once, for example Claude Code and Cursor side by side. |

`MCP_NATIVE_PORT`, set in the environment that launches the editor, overrides **Native MCP Port** for that run without touching the project's config. A second editor on port `3002`, from PowerShell:

```powershell
$env:MCP_NATIVE_PORT = "3002"; & "C:\Program Files\Epic Games\UE_5.7\Engine\Binaries\Win64\UnrealEditor.exe" "C:\Path\To\OtherGame\OtherGame.uproject"
```

## Tell the assistant about your project

**Server Instructions**, in the Native MCP settings, is free text that the plugin appends to the instructions native clients receive when they connect. Most clients add those instructions to the model's context once per session. Use it for conventions:

> *All gameplay Blueprints live under /Game/Core/Blueprints. Widgets are named WBP_\*.*

The stdio server passes them on too, from the last time it reached the editor. Your client's own project instructions, such as `CLAUDE.md` for Claude Code, work on both routes.

## Remote machines

The plugin listens on your own machine only. From another computer, come in through an SSH tunnel or a TLS proxy: [Security › Other machines](Security#other-machines). ChatGPT, claude.ai and other cloud apps use [Remote Access](Remote-Access).

<p align="center"><a href="Remote-Access"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/remote-night.avif"><source type="image/avif" srcset="assets/pages/remote-day.avif"><img src="assets/pages/remote-day.webp" alt="Next: Remote Access" width="56%"></picture></a></p>

<p align="center"><a href="Installation">← Installation</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Remote-Access">Remote Access →</a></p>
