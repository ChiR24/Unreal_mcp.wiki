<p align="center"><img src="assets/headers/Configuration.svg" alt="Set it up · Configuration: every setting and its default" width="100%"></p>

Every setting the plugin and the server read, with its default.

> [!TIP]
> Most setups touch a single setting: `UE_PROJECT_PATH` for the stdio route. The HTTP route needs none, except on the 0.6.0 Fab build, which ships with **Enable Native MCP Server** off. Everything else has a working default.

<table>
<tr>
<td width="33%" valign="top">

**🧩 [Plugin settings](#plugin-settings)**<br>
In the editor, under **Edit › Project Settings › Plugins › EngineWire**. Saved per project in `Config/DefaultGame.ini`.

</td>
<td width="33%" valign="top">

**🟩 [Environment variables](#environment-variables-stdio-server)**<br>
For the stdio server only, set in your MCP client's `env` block.

</td>
<td width="33%" valign="top">

**🚪 [`MCP_NATIVE_PORT`](#mcp_native_port)**<br>
An environment variable for the *editor* process that overrides the native HTTP port.

</td>
</tr>
</table>

**On this page** · [Native MCP](#native-mcp) · [Connection](#connection-websocket-bridge) · [Security](#security-settings) · [ini file](#editing-the-ini-directly) · [Environment variables](#environment-variables-stdio-server) · [Timeouts](#timeouts)

## Plugin settings

Most connection and security settings are read when the listeners start, so restart the editor after changing them.

<details open>
<summary><b>📸 The settings page in Unreal Editor 5.8</b></summary>

<br>

<p align="center"><img src="assets/screenshots/settings.png" alt="The plugin's page in Project Settings: Connection, Security, Heartbeat, Debug and Native MCP sections" width="432"></p>

<p align="center"><sub>Taken before the rename, with the page title cropped off; the settings are the same under EngineWire. The label and value columns are shown closer together than in the editor. This project has <b>Require Capability Token</b> switched off; it is on by default.</sub></p>

</details>

### Native MCP

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Enable Native MCP Server** | `bEnableNativeMCP` | `True` (`False` in the 0.6.0 Fab build) | Serve MCP over Streamable HTTP at `/mcp`. Both routes use it. |
| **Native MCP Port** | `NativeMCPPort` | `3000` | Must differ from the WebSocket ports. `MCP_NATIVE_PORT` overrides it at startup. |
| **Load All Tools on Start** | `bLoadAllToolsOnStart` | `True` | When off, only the `core` internal tools start enabled; `configure` can enable the rest. |
| **Server Instructions** | `NativeMCPInstructions` | empty | Text appended to the instructions clients receive at `initialize`, on both routes. Good for project conventions. |

### Connection (WebSocket bridge)

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Always Listen** | `bAlwaysListen` | `True` | Start the WebSocket listener with the editor. Neither route uses it. |
| **Listen Host** | `ListenHost` | `127.0.0.1` | Bind address for the WebSocket listener *and* the native HTTP server. Anything but loopback also needs **Allow Non Loopback**. |
| **Listen Ports** | `ListenPorts` | `8090,8091` | Comma-separated WebSocket ports |
| **Multi Listen** | `bMultiListen` | `True` | Open a listener on every port in **Listen Ports**, not only the first |
| **Heartbeat Timeout Seconds** | `HeartbeatTimeoutSeconds` | `10` | A WebSocket client's Pong frame counts as a heartbeat. After this long without one, the plugin closes its WebSocket sockets and listeners and opens them again after **Auto Reconnect Delay**. `0` disables the check. |
| **Auto Reconnect Delay** | `AutoReconnectDelay` | `5` s | Wait between attempts to bring a failed listener back |
| **Ticker Interval Seconds** | `TickerIntervalSeconds` | `0.1` | How often the WebSocket connection manager ticks (heartbeat check, reconnect countdown). The request queue itself drains every editor tick. |
| Listen Backlog · Accept Sleep Seconds | `ListenBacklog` · `AcceptSleepSeconds` | `10` · `0.01` | Socket tuning. Leave alone. |

### Security settings

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Require Capability Token** | `bRequireCapabilityToken` | `True` | Both routes refuse clients without the token. See [🔐 Security](Security#capability-tokens). |
| **Capability Token** | `CapabilityToken` | empty | Your own token. When empty, the plugin generates one in `Saved/MCP/capability-token`. |
| **Scoped Capability Tokens** | `ScopedCapabilityTokens` | none | Extra tokens with narrower scopes, paths, projects and quotas. See [🔐 Security](Security#scopes-and-scoped-tokens). |
| **Allow Non Loopback** | `bAllowNonLoopback` | `False` | Let **Listen Host** be a LAN address. The native server also refuses to bind off-loopback unless **Require Capability Token** is on. |
| **Enable TLS** · **TLS Certificate Path** · **TLS Private Key Path** | `bEnableTls` · `TlsCertificatePath` · `TlsPrivateKeyPath` | off | `wss://` for the WebSocket listener, from PEM files |
| **Max Messages Per Minute** | `MaxMessagesPerMinute` | `0` (off) | Disconnect a WebSocket client that sends more messages than this per minute |
| **Max Automation Requests Per Minute** | `MaxAutomationRequestsPerMinute` | `0` (off) | The same, counting automation requests only |
| **Max Client Requests Per Minute** | `MaxClientRequestsPerMinute` | `600` | Native HTTP: requests per session per minute, all methods. `0` disables. |
| **Max Client Tool Calls Per Minute** | `MaxClientToolCallsPerMinute` | `120` | Native HTTP: tool calls per session per minute. `0` disables. |

<details>
<summary><b>Movie Render Queue and Take Recorder limits</b></summary>

<br>

These cap what an automated render or recording may ask for. Raise them only if your renders legitimately need more.

| Limit | Default |
| --- | --- |
| Resolution | 8192 px per side, 33,554,432 px per frame |
| Length and rate | 10,000 frames, 240 fps, 1,000 handle frames per side |
| Anti-aliasing | 64 samples; 256 spatial × temporal |
| Jobs | 8 enabled, 32 in the queue |
| Render deadline | 1 hour, then up to 30 s to cancel |
| Take Recorder | 64 sources per request, names and class paths up to 1,024 characters |
| Console variables | 32 per request, each at most 1,000 in magnitude |
| Total work | 4,000,000,000,000 (pixels × frames × samples over the enabled jobs) |
| Output | 12 digits of frame-number padding; 10,000 entries read when the output folder is scanned |

Console variables, executor classes, burn-in classes and Take Recorder source classes must also be on their allowlists (under the same **Security** category). By default: `r.MotionBlurQuality` and `r.DepthOfFieldQuality`; the PIE and in-process executors; the default burn-in; the camera-cut and level-visibility Take Recorder sources.

</details>

### Editing the ini directly

The same settings in `Config/DefaultGame.ini`:

```ini
[/Script/EngineWire.EngineWireSettings]
bEnableNativeMCP=True
NativeMCPPort=3000
ListenPorts=8090,8091
NativeMCPInstructions=Gameplay Blueprints live under /Game/Core. Widgets are named WBP_*.
```

> [!CAUTION]
> Close the editor before editing the file by hand, or it may write its own values back over yours.

Before the rename, the section was `[/Script/McpAutomationBridge.McpAutomationBridgeSettings]`. While the new section is empty, the plugin still reads the old one. To move your values over, rename that header to `[/Script/EngineWire.EngineWireSettings]` with the editor closed.

## Environment variables (stdio server)

Set these in the client's `env` block. None is required, but without `UE_PROJECT_PATH` (or `MCP_AUTOMATION_CAPABILITY_TOKEN`) the server has no token to send, and the plugin refuses its calls.

| Variable | Default | Meaning |
| --- | --- | --- |
| `UE_PROJECT_PATH` | unset | Project folder or `.uproject` file. Used to read `Saved/MCP/capability-token`, on every request. |
| `MCP_AUTOMATION_CAPABILITY_TOKEN` | read from the token file | Token to send. Takes precedence over the file. |
| `UNREAL_MCP_URL` | `http://127.0.0.1:3000/mcp` | The editor's `/mcp` endpoint. Change the port when **Native MCP Port** or `MCP_NATIVE_PORT` does. |
| `UNREAL_MCP_PROXY_CACHE` | `unreal-mcp/proxy-<port>.json` in your user cache folder | Where the editor's last tool list and instructions are kept. See [🔌 Connecting Clients](Connecting-Clients#keep-the-session-across-editor-restarts). |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` (`LOGLEVEL` also works). Logs go to stderr. |

> [!NOTE]
> Since 0.6.0 the stdio server is a relay to the plugin's native server. The older server's variables (`MCP_AUTOMATION_HOST`, `MCP_AUTOMATION_PORT`, `MCP_ADDITIONAL_PATH_PREFIXES`, the WebSocket and timeout settings, `MOCK_UNREAL_CONNECTION`) and its `.env` files are no longer read.

## `MCP_NATIVE_PORT`

Set in the environment that starts the editor, it replaces **Native MCP Port** for that run without editing the project's config. (The editor also reads `MCP_MAX_MESSAGES_PER_MINUTE` and `MCP_MAX_AUTOMATION_REQUESTS_PER_MINUTE`, which override the WebSocket rate limits, and `MCP_MEGASCANS_LIBRARY_DIR` and `MCP_FAB_LIBRARY_DIR`, which point at those libraries' folders.) This is how two editors run side by side. An invalid value is ignored, with a warning in the Output Log. Example: [🔌 Connecting Clients](Connecting-Clients#several-editors-several-clients).

## Timeouts

| What | Limit |
| --- | --- |
| **One call** | **5 minutes without any sign of progress, 1 hour in all**, on the native server (it pings an open call every 8 s, so a live call runs up to the hour). A Movie Render Queue render can wait up to its render deadline. |
| **Answer while running** | A call still open after 27 s answers with a task to read later, so the client's own limit doesn't cut it off. The server keeps waiting for the result up to the limits above. See [🧭 Long calls](Using-the-Gateway#long-calls). |
| Your client | Clients have their own limit per tool call. In Claude Code it is `MCP_TOOL_TIMEOUT`. Anything from 30 s up works with the 27 s answer. |

> [!IMPORTANT]
> When a client or the server stops waiting, the editor keeps working on the request. Read a still-running call's result with `get_task_result`, or read the state again (with `inspect` or `get_summary`, for example) before retrying, or retry with the same `idempotencyKey` so the work can't run twice.

An editor with a dialog open answers `EDITOR_MODAL_ACTIVE` straight away, naming the dialog, and one whose game thread has not ticked for more than 15 seconds answers `EDITOR_BLOCKED`, instead of queueing requests behind either.

---

<div align="center">

[← 📚 Resources and Prompts](Resources-and-Prompts) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [🔐 Security →](Security)

</div>
