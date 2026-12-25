<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/configuration-night.webp"><source type="video/mp4" srcset="assets/pages/configuration-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/configuration-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/configuration-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/configuration-day.avif"><source type="image/avif" srcset="assets/pages/configuration-day.avif"><img src="assets/pages/configuration-day.webp" alt="TUNE IT. The full stop is a dial set to port 3000. Below stand five switches as they are at the start: native MCP, token and all tools are on; remote and consent windows are off." width="100%"></picture></p>

Every setting the plugin and the server read, with its default. Most setups touch a single one: `UE_PROJECT_PATH`, for the stdio route. The HTTP route needs none, and everything else works as it comes.

<p><a href="#plugin-settings"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/configuration-1-night.avif"><img src="assets/streets/configuration-1-day.avif" alt="Plugin settings" width="25%" align="top"></picture></a><a href="#environment-variables-stdio-server"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/configuration-2-night.avif"><img src="assets/streets/configuration-2-day.avif" alt="Server: environment variables" width="25%" align="top"></picture></a><a href="#mcp_native_port"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/configuration-3-night.avif"><img src="assets/streets/configuration-3-day.avif" alt="Port" width="25%" align="top"></picture></a><a href="#timeouts"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/configuration-4-night.avif"><img src="assets/streets/configuration-4-day.avif" alt="Timeouts" width="25%" align="top"></picture></a></p>

| Where a setting lives | What it is for |
| --- | --- |
| [**Plugin settings**](#plugin-settings) | In the editor, under **Edit › Project Settings › Plugins › EngineWire**. Saved per project in `Config/DefaultGame.ini`. |
| [**Environment variables**](#environment-variables-stdio-server) | For the stdio server only, set in your MCP client's `env` block |
| [**`MCP_NATIVE_PORT`**](#mcp_native_port) | An environment variable for the *editor* process that overrides the native HTTP port |

**On this page** · [Native MCP](#native-mcp) · [Security](#security-settings) · [Epic's Unreal MCP](#epics-unreal-mcp) · [Write contracts](#write-contracts) · [Remote access](#remote-access) · [WebSocket listener](#connection-websocket-listener) · [ini file](#editing-the-ini-directly) · [Environment variables](#environment-variables-stdio-server) · [Timeouts](#timeouts)

## Plugin settings

Most connection and security settings are read when the listeners start, so restart the editor after changing them.

### Native MCP

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Enable Native MCP Server** | `bEnableNativeMCP` | `True` | Serve MCP over Streamable HTTP at `/mcp`. Both routes use it. |
| **Native MCP Port** | `NativeMCPPort` | `3000` | `0` gives the project a port of its own (49152 to 65535, from its path; the next free one when taken). Whatever the port, the editor writes it to `Saved/MCP/endpoint.json` once it listens. `MCP_NATIVE_PORT` overrides it at startup. |
| **Load All Tools on Start** | `bLoadAllToolsOnStart` | `True` | When off, only the `core` internal tools start enabled; `configure` can enable the rest. |
| **Server Instructions** | `NativeMCPInstructions` | empty | Text for the instructions clients receive at `initialize`, on both routes. It stands before the rules, so a client that cuts a long text keeps it. Good for project conventions. |

### Connection (WebSocket listener)

Neither route uses this listener. It is for a client of that protocol, such as another plugin's client of its own actions.

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Always Listen** | `bAlwaysListen` | `False` | Start the WebSocket listener with the editor |
| **Listen Host** | `ListenHost` | `127.0.0.1` | Bind address. Keep it on loopback to use native MCP: with any other host the native server falls back to `127.0.0.1` while **Allow Non Loopback** is off, and does not start while it is on. |
| **Listen Ports** | `ListenPorts` | `8090,8091` | Comma-separated WebSocket ports |
| **Multi Listen** | `bMultiListen` | `True` | Open a listener on every port in **Listen Ports**, not only the first |
| **Heartbeat Timeout Seconds** | `HeartbeatTimeoutSeconds` | `10` | A WebSocket client's Pong frame counts as a heartbeat. After this long without one, the plugin closes its WebSocket sockets and listeners and opens them again after **Auto Reconnect Delay**. `0` disables the check. |
| **Auto Reconnect Delay** | `AutoReconnectDelay` | `5` s | Wait between attempts to bring a failed listener back |
| **Ticker Interval Seconds** | `TickerIntervalSeconds` | `0.1` | How often the WebSocket connection manager ticks (heartbeat check, reconnect countdown). The request queue itself drains every editor tick. |
| Listen Backlog · Accept Sleep Seconds | `ListenBacklog` · `AcceptSleepSeconds` | `10` · `0.01` | Socket tuning. Leave alone. |

### Security settings

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Require Capability Token** | `bRequireCapabilityToken` | `True` | Both routes refuse clients without the token. See [Security](Security#capability-tokens). |
| **Capability Token** | `CapabilityToken` | empty | Your own token. When empty, the plugin generates one in `Saved/MCP/capability-token`. |
| **Scoped Capability Tokens** | `ScopedCapabilityTokens` | none | Extra tokens with narrower scopes, paths, projects and quotas. See [Security](Security#scopes-and-scoped-tokens). |
| **Allow Consent Windows** | `bAllowConsentWindows` | `False` | Let the consent form allow a capability under one folder for a few calls or minutes, never elevated consent or Admin. **Consent Window Max Calls** (`20`, at most 50), **Consent Window Minutes** (`10`, at most 30) and **Confirm Consent Windows In Editor** (on) shape it. See [Security](Security#consent-windows). |
| **Trusted Extension Providers** | `TrustedExtensionProviders` | empty | Plugins whose own capabilities may join the catalog |
| **Allow Non Loopback** | `bAllowNonLoopback` | `False` | Let the *WebSocket listener* bind a LAN **Listen Host**, together with **Require Capability Token** and **Enable TLS**. The native server never binds a LAN address. |
| **Enable TLS** · **TLS Certificate Path** · **TLS Private Key Path** | `bEnableTls` · `TlsCertificatePath` · `TlsPrivateKeyPath` | off | `wss://` for the WebSocket listener, from PEM files. UE 5.7 and later. |
| **Max Messages Per Minute** | `MaxMessagesPerMinute` | `0` (off) | Disconnect a WebSocket client that sends more messages than this per minute |
| **Max Automation Requests Per Minute** | `MaxAutomationRequestsPerMinute` | `0` (off) | The same, counting automation requests only |
| **Max Client Requests Per Minute** | `MaxClientRequestsPerMinute` | `600` | Native HTTP: requests per client per minute, all methods. `0` disables. |
| **Max Client Tool Calls Per Minute** | `MaxClientToolCallsPerMinute` | `120` | Native HTTP: tool calls per client per minute. `0` disables. |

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

### Epic's Unreal MCP

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| **Use Epic's Unreal MCP** | `bEnableEpicMcp` | `False` | Work with Epic's own Unreal MCP (UE 5.8 and later): Epic's editor toolsets join EngineWire's catalog, behind the same scopes and consent. Off, the two servers stay apart. Takes effect at once. The editor's `ENGINEWIRE_EPIC_MCP` environment variable (`1` or `0`) overrides it. |
| **EngineWire Toolset Profile** | `EpicMcpToolsetProfile` | empty | Names a scoped token's profile. With it, and the `EngineWireEpicMcp` [bridge plugin](Installation#bridge-plugins) on, EngineWire registers a toolset of its own with Epic's server, held to that profile. |

### Write contracts

Under **EngineWire Write Contracts** in Project Settings:

| Setting | Default | Meaning |
| --- | --- | --- |
| **Record Write Traces** | off | Keep each write's observation, for `system_control mine_write_contracts` to learn rules from |
| **Check Write Contracts** | on | Judge each write against the rules mined for it. One that breaks a rule answers `CONTRACT_VIOLATED`, naming the field and what every observed run read there. |

### Remote access

The settings for ChatGPT, claude.ai and other cloud apps have a page of their own, **EngineWire Remote Access**: see [Remote Access](Remote-Access#settings).

### Editing the ini directly

The same settings in `Config/DefaultGame.ini`:

```ini
[/Script/EngineWire.EngineWireSettings]
bEnableNativeMCP=True
NativeMCPPort=0
NativeMCPInstructions=Gameplay Blueprints live under /Game/Core. Widgets are named WBP_*.
```

> [!CAUTION]
> Close the editor before editing the file by hand, or it may write its own values back over yours.

Before the rename, the section was `[/Script/McpAutomationBridge.McpAutomationBridgeSettings]`. While the new section is empty, the plugin still reads the old one. To move your values over, rename that header to `[/Script/EngineWire.EngineWireSettings]` with the editor closed.

## Environment variables (stdio server)

Set these in the client's `env` block. None is required, but without `UE_PROJECT_PATH` (or `MCP_AUTOMATION_CAPABILITY_TOKEN`) the server has no token to send, and the plugin refuses its calls.

| Variable | Default | Meaning |
| --- | --- | --- |
| `UE_PROJECT_PATH` | unset | Project folder or `.uproject` file. Used to read `Saved/MCP/capability-token` and `Saved/MCP/endpoint.json`, on every request. |
| `MCP_AUTOMATION_CAPABILITY_TOKEN` | read from the token file | Token to send. Takes precedence over the file. |
| `UNREAL_MCP_URL` | unset | A fixed `/mcp` URL overrides project discovery. From 0.6.1-beta-c, the proxy otherwise uses the project's `Saved/MCP/endpoint.json`. An absent or invalid file falls back to `http://127.0.0.1:3000/mcp`; a valid file reporting a stopped editor does not. |
| `UNREAL_MCP_ALLOW_REMOTE_TOKEN` | unset | `1` sends the token to an endpoint on another machine, over plain HTTP. Without it the server sends it only to this machine. |
| `UNREAL_MCP_PROXY_CACHE` | `unreal-mcp/proxy-<port>.json` in your user cache folder | Where the editor's last tool list and instructions are kept. See [Connecting Clients](Connecting-Clients#keep-the-session-across-editor-restarts). |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` (`LOGLEVEL` also works). Logs go to stderr. |

> [!NOTE]
> Since 0.6.0 the stdio server is a relay to the plugin's native server. The older server's variables (`MCP_AUTOMATION_HOST`, `MCP_AUTOMATION_PORT`, `MCP_ADDITIONAL_PATH_PREFIXES`, the WebSocket and timeout settings, `MOCK_UNREAL_CONNECTION`) and its `.env` files are no longer read.

## `MCP_NATIVE_PORT`

Set in the environment that starts the editor, it replaces **Native MCP Port** for that run without editing the project's config. (The editor also reads `MCP_MAX_MESSAGES_PER_MINUTE` and `MCP_MAX_AUTOMATION_REQUESTS_PER_MINUTE`, which override the WebSocket rate limits, and `MCP_MEGASCANS_LIBRARY_DIR` and `MCP_FAB_LIBRARY_DIR`, which point at those libraries' folders.) This is one way to run two editors side by side; **Native MCP Port** `0` is the other. An invalid value is ignored, with a warning in the Output Log. Example: [Connecting Clients](Connecting-Clients#several-editors-several-clients).

## Timeouts

| What | Limit |
| --- | --- |
| **One call** | The native server normally allows five minutes without progress and sends progress after eight seconds of silence. Movie Render Queue has its own render and cancellation limits. Once a running task has been returned, work with a registered cancellation handler can continue beyond the ordinary lifetime limit. |
| **Answer while running** | An ordinary call still open after about 27 seconds returns a task to follow. The work continues. See [Long calls](Using-the-Gateway#long-calls). |
| Your client | A 30-second client limit leaves about three seconds for overhead on the usual task path. Network delays or retries can still exceed it. |

> [!IMPORTANT]
> A client timeout does not prove that work stopped. Follow the task with `get_task_result` or check the state before retrying. A key can prevent a duplicate while the editor still holds it, not after an editor restart.

An editor with a dialog open answers `EDITOR_MODAL_ACTIVE` straight away, naming the dialog. One whose game thread has not ticked for more than 15 seconds, or for a minute while another call holds it, answers `EDITOR_BLOCKED`. Until then a call waits its turn.

<p align="center"><a href="Security"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/security-night.avif"><source type="image/avif" srcset="assets/pages/security-day.avif"><img src="assets/pages/security-day.webp" alt="Next: Security" width="56%"></picture></a></p>

<p align="center"><a href="Resources-and-Prompts">← Resources and Prompts</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Security">Security →</a></p>
