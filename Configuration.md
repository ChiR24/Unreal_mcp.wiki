# Configuration

Settings live in three places:

1. **Plugin settings**, in the editor under **Edit > Project Settings > Plugins > MCP Automation Bridge**. They are saved to `Config/DefaultGame.ini`, so they are per project and can be committed.
2. **Environment variables for the stdio server**, set in your MCP client's `env` block or in a `.env` file. They only matter on the stdio route.
3. **`MCP_NATIVE_PORT`**, an environment variable for the *editor* process that overrides the native HTTP port.

Most connection and security settings are read when the listeners start, so restart the editor after changing them.

## Plugin settings

### Native MCP

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| Enable Native MCP Server | `bEnableNativeMCP` | `False` | Serve MCP over Streamable HTTP at `/mcp` |
| Native MCP Port | `NativeMCPPort` | `3000` | Must differ from the WebSocket ports. The `MCP_NATIVE_PORT` environment variable overrides it at startup. |
| Load All Tools on Start | `bLoadAllToolsOnStart` | `True` | When off, only the `core` internal tools start enabled; the rest can be enabled with `configure` |
| Server Instructions | `NativeMCPInstructions` | empty | Text appended to the instructions native clients receive at `initialize`. Good for project conventions. |

### Connection (WebSocket bridge)

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| Always Listen | `bAlwaysListen` | `True` | Start the WebSocket listener with the editor. The stdio route needs it. |
| Listen Host | `ListenHost` | `127.0.0.1` | Bind address for the WebSocket listener *and* the native HTTP server. Anything but loopback also needs **Allow Non Loopback**. |
| Listen Ports | `ListenPorts` | `8090,8091` | Comma-separated WebSocket ports. The stdio server dials the first one. |
| Multi Listen | `bMultiListen` | `True` | Open a listener on every port in **Listen Ports**, not just the first |
| Auto Reconnect Delay | `AutoReconnectDelay` | `5` s | Wait between attempts to bring a failed listener back |
| Listen Backlog, Accept Sleep Seconds | `ListenBacklog`, `AcceptSleepSeconds` | `10`, `0.01` | Socket tuning; leave alone |
| Heartbeat Timeout Seconds | `HeartbeatTimeoutSeconds` | `10` | Drop a WebSocket client that sends no heartbeat for this long. `0` disables the check. |
| Ticker Interval Seconds | `TickerIntervalSeconds` | `0.1` | How often the plugin drains its request queue on the game thread |

### Security

| Setting | ini key | Default | Meaning |
| --- | --- | --- | --- |
| Require Capability Token | `bRequireCapabilityToken` | `True` | Both routes refuse clients without the token. See [Security](Security#capability-tokens). |
| Capability Token | `CapabilityToken` | empty | Your own token. When empty, the plugin generates one in `Saved/MCP/capability-token`. |
| Scoped Capability Tokens | `ScopedCapabilityTokens` | none | Extra tokens with narrower scopes, paths, projects and quotas. See [Security](Security#scopes-and-scoped-tokens). |
| Allow Non Loopback | `bAllowNonLoopback` | `False` | Allow **Listen Host** to be a LAN address. The native server additionally refuses to bind off-loopback without **Require Capability Token**. |
| Enable TLS, TLS Certificate Path, TLS Private Key Path | `bEnableTls`, `TlsCertificatePath`, `TlsPrivateKeyPath` | off | `wss://` for the WebSocket listener, from PEM files. Pair it with `MCP_AUTOMATION_USE_TLS=true` on the stdio server. |
| Max Messages Per Minute | `MaxMessagesPerMinute` | `0` (off) | Disconnect a WebSocket client that sends more messages than this per minute |
| Max Automation Requests Per Minute | `MaxAutomationRequestsPerMinute` | `0` (off) | The same, counting automation requests only |
| Max Client Requests Per Minute | `MaxClientRequestsPerMinute` | `600` | Native HTTP: requests per session per minute, all methods. `0` disables. |
| Max Client Tool Calls Per Minute | `MaxClientToolCallsPerMinute` | `120` | Native HTTP: tool calls per session per minute. `0` disables. |

**Movie Render Queue and Take Recorder limits** (under Security) cap what an automated render or recording may ask for. The defaults are 8192 px per side, 33,554,432 px per frame, 10,000 frames, 240 fps, 64 samples (256 spatial × temporal), 8 enabled and 32 queued jobs, a one-hour render deadline, and 64 Take Recorder sources. Console variables, executor classes, burn-in classes and Take Recorder source classes must be on their allowlists. Raise these only if your renders legitimately need more.

### Editing the ini directly

The same settings in `Config/DefaultGame.ini`:

```ini
[/Script/McpAutomationBridge.McpAutomationBridgeSettings]
bEnableNativeMCP=True
NativeMCPPort=3000
ListenPorts=8090,8091
NativeMCPInstructions=Gameplay Blueprints live under /Game/Core. Widgets are named WBP_*.
```

Close the editor before editing the file by hand, or it may write its own values back over yours.

## Environment variables (stdio server)

Set these in the client's `env` block. None is required, but without `UE_PROJECT_PATH` the server can't find the token or the project's port.

| Variable | Default | Meaning |
| --- | --- | --- |
| `UE_PROJECT_PATH` | unset | Project folder or `.uproject` file. Used to read `Saved/MCP/capability-token` and the project's **Listen Ports**. |
| `MCP_AUTOMATION_HOST` | `127.0.0.1` | Editor host. Aliases: `MCP_AUTOMATION_WS_HOST`, `MCP_AUTOMATION_CLIENT_HOST`. A non-loopback address also needs `MCP_AUTOMATION_ALLOW_NON_LOOPBACK=true`. |
| `MCP_AUTOMATION_PORT` | the project's first **Listen Ports** entry, else `8090` | Editor WebSocket port. Aliases: `MCP_AUTOMATION_WS_PORT`, `MCP_AUTOMATION_CLIENT_PORT`. |
| `MCP_AUTOMATION_ALLOW_NON_LOOPBACK` | `false` | Permit a LAN host. See [Security](Security#lan-access). |
| `MCP_AUTOMATION_CAPABILITY_TOKEN` | read from the token file | Token to present. Takes precedence over the file. |
| `MCP_AUTOMATION_USE_TLS` | `false` | Connect with `wss://` (the plugin must have **Enable TLS** on) |
| `MCP_CONNECTION_TIMEOUT_MS` | `5000` | Connect and handshake timeout. Alias: `UNREAL_CONNECTION_TIMEOUT`. |
| `MCP_REQUEST_TIMEOUT_MS` | per capability | One timeout for every request, overriding the per-capability budgets. Alias: `MCP_AUTOMATION_REQUEST_TIMEOUT_MS`. |
| `MCP_AUTOMATION_MAX_MESSAGES_PER_MINUTE` | `600` | Disconnect if the editor sends more messages than this per minute |
| `MCP_ADDITIONAL_PATH_PREFIXES` | empty | Extra content roots to allow, comma-separated, e.g. `/MyPluginContent/,/ProjectAnimation/`. Needed for plugins with their own content mount points. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. Logs go to stderr. Alias: `LOGLEVEL`. |
| `MCP_ENV_FILE` | unset | Load this `.env` file instead of searching for one |
| `MCP_AUTOMATION_BRIDGE_ENABLED` | `true` | `false` never connects to the editor: `search` and `describe` still work, `execute` does not |
| `MCP_AUTOMATION_WS_PROTOCOLS` | `mcp-automation` | Extra WebSocket subprotocols to offer, comma-separated |
| `MOCK_UNREAL_CONNECTION` | `false` | Testing only: pretend an editor is connected |

### `.env` files

The server loads one `.env` file at startup, and it never overrides a variable that is already set. It looks, in order, at:

1. the file named by `MCP_ENV_FILE` (nothing else is tried when this is set);
2. `.env` in the package root (the repository folder, for a clone);
3. `.env` in the current working directory.

## `MCP_NATIVE_PORT`

Set in the environment that starts the editor, it replaces **Native MCP Port** for that run without editing the project's config. This is how you run two editors side by side. An invalid value is ignored with a warning in the Output Log. Example: [Connecting Clients](Connecting-Clients#several-editors-several-clients).

## Timeouts

| What | Limit |
| --- | --- |
| Connecting to the editor (stdio) | `MCP_CONNECTION_TIMEOUT_MS`, 5 s |
| One call, stdio route | A budget from the capability's declared cost: 15 s for cheap reads, 2 minutes for unclassified actions, longer for heavy jobs. Progress reports from the editor extend it by 30 s at a time. |
| One call, native route | 5 minutes. A Movie Render Queue render can wait up to its configured render deadline. |
| Ceiling | Either route stops waiting after 5 minutes for a single call, except native renders |
| Per call (stdio) | `options.timeoutMs` (1 to 600,000 ms) replaces the capability's budget for that call, still under the ceiling |
| Every call (stdio) | `MCP_REQUEST_TIMEOUT_MS` pins every call to one value, still under the ceiling |
| Your client | Clients have their own limit per tool call. In Claude Code it is `MCP_TOOL_TIMEOUT`. |

When a client or the server stops waiting, the editor keeps working on the request. Read the state again (for example with `inspect` or `get_summary`) before retrying, or use an `idempotencyKey` so a retry can't run the work twice.

An editor that stops ticking for more than 15 seconds, usually because a modal dialog is open, answers `EDITOR_BLOCKED` straight away instead of queueing requests behind the dialog.
