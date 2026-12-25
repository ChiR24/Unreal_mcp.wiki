<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/troubleshooting-night.webp"><source type="video/mp4" srcset="assets/pages/troubleshooting-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/troubleshooting-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/troubleshooting-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/troubleshooting-day.avif"><source type="image/avif" srcset="assets/pages/troubleshooting-day.avif"><img src="assets/pages/troubleshooting-day.webp" alt="STUCK? The red wire has tied itself into a knot at the end of the word, and a crew of small people is looking at it." width="100%"></picture></p>

Find what you see, follow the fix. If something does not connect, start with one command: it checks Node.js, the token, the port and the editor's answer, and says which of them it is.

```powershell
$env:UE_PROJECT_PATH = "C:\Path\To\MyGame"; npx unreal-engine-mcp-server@beta doctor
```

```bash
UE_PROJECT_PATH=/path/to/MyGame npx unreal-engine-mcp-server@beta doctor
```

<p><a href="#connecting"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/troubleshooting-1-night.avif"><img src="assets/streets/troubleshooting-1-day.avif" alt="It does not connect" width="25%" align="top"></picture></a><a href="#the-plugin-does-not-build-or-load"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/troubleshooting-2-night.avif"><img src="assets/streets/troubleshooting-2-day.avif" alt="It does not build or load" width="25%" align="top"></picture></a><a href="#calls-fail"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/troubleshooting-3-night.avif"><img src="assets/streets/troubleshooting-3-day.avif" alt="Calls fail" width="25%" align="top"></picture></a><a href="#the-editor-is-slow-or-play-in-editor-runs-at-a-few-frames-per-second"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/troubleshooting-4-night.avif"><img src="assets/streets/troubleshooting-4-day.avif" alt="The editor is slow" width="25%" align="top"></picture></a></p>

| You see | Go to |
| --- | --- |
| The client can't connect over HTTP, or gets `401`, `400`, `403`, `404` or `503` | [Native HTTP client cannot connect](#native-http-client-cannot-connect) |
| Every call answers `NOT_CONNECTED` or `TOKEN_REFUSED` | [`NOT_CONNECTED` from the stdio server](#not_connected-from-the-stdio-server) |
| The client lists 23 tools, or `unreal` twice | [Wrong tool list](#the-client-lists-23-tools-instead-of-unreal) |
| The stdio server doesn't start | [The stdio server doesn't start](#the-stdio-server-doesnt-start) |
| ChatGPT or claude.ai does not get in | [Remote Access](Remote-Access#if-an-app-does-not-connect) |
| The plugin doesn't compile or load, or a call answers `..._NOT_BUILT` or `..._PLUGIN_NOT_ENABLED` | [The plugin does not build or load](#the-plugin-does-not-build-or-load) |
| The model keeps inventing names: `UNKNOWN_CAPABILITY`, `UNDECLARED_PARAMETER` | [The assistant invents names](#the-assistant-invents-names) |
| `CONSENT_REQUIRED`, `PATH_NOT_PERMITTED`, `COMMAND_BLOCKED`, `LEASE_HELD`, `REPEATED_FAILURE`, `RESULT_TOO_LARGE` | [Refusals](#refusals) |
| A call that answered "still running", a timeout, `EDITOR_BLOCKED`, `EDITOR_MODAL_ACTIVE` | [Calls time out](#calls-time-out-or-the-client-gives-up) |
| The editor is slow, or Play-In-Editor runs at a few frames per second | [Background throttling](#the-editor-is-slow-or-play-in-editor-runs-at-a-few-frames-per-second) |
| Any other error code | [When a call fails](Using-the-Gateway#when-a-call-fails), the whole list |

## Where to look

| To know | Look at |
| --- | --- |
| **One check for all of it** | The `doctor` command above. It never shows the token's value, and also says whether both sides run the same version. |
| **Is the plugin loaded?** | The status bar at the bottom-right of the level editor: **`MCP off`** means loaded with native HTTP off; **`MCP :3000 (N)`** means native HTTP is on with *N* sessions open (a client that left without closing its session stays counted for up to an hour). No indicator means the plugin didn't load. |
| **Plugin log** | **Window › Output Log**, searched for `LogEngineWire` or `LogMcp` (the plugin's log categories start with these, `LogEngineWireSubsystem` among them). The native HTTP server logs as `LogMcpNativeTransport`, one line per call naming the internal tool and action it ran. The same lines are in `<YourProject>/Saved/Logs/<YourProject>.log`. |
| **stdio server log** | stderr, which your client shows in its MCP server log. Claude Desktop writes it under `%APPDATA%\Claude\logs\` (Windows) or `~/Library/Logs/Claude/` (macOS); in Claude Code, use `claude --debug` or `/mcp`. It shows `connected to <address>` when the server reaches the editor. |
| **Cloud apps** | The Output Log, filtered by `LogMcpRemoteAccess`: one line for each request from the internet. See [Remote Access](Remote-Access#if-an-app-does-not-connect). |
| **The failing call** | The reply's `errorCode`, `message` and `nextCall` |

<p align="center"><img src="assets/screenshots/status-bar.png" alt="Unreal Editor status bar showing MCP :3000 (1): the native MCP server on port 3000 with one client connected" width="620"></p>

## Connecting

### Native HTTP client cannot connect

Work down the list:

1. **Is the editor running** with the project open? The native server lives inside the editor, so a client started first simply fails to connect. Reconnect the client once the editor is up (in Claude Code, through `/mcp`), or use the [stdio route](Connecting-Clients#keep-the-session-across-editor-restarts), which never needs a reconnect.
2. **Does the status bar read `MCP :3000`?** If it reads **`MCP off`**, tick **Enable Native MCP Server** in the plugin settings and restart the editor. The 0.6.0 Fab build came with it off.
3. **Is the port free?** `Failed to start Native MCP server on port 3000` in the Output Log means another program holds it, often a second editor. Change **Native MCP Port** (or set `MCP_NATIVE_PORT`) and update the client URL. Port `0` gives each project a port of its own ([several projects at once](Connecting-Clients#several-editors-several-clients)).
4. **Is the URL right?** It's `http://127.0.0.1:3000/mcp`, including `/mcp`, using the client's *Streamable HTTP* transport (Claude Code calls it `http`). Clients limited to the old SSE-only transport won't work.

Then match the HTTP status:

| Status | Meaning | Fix |
| :---: | --- | --- |
| **401** `Invalid capability token` | The `X-MCP-Capability-Token` header is missing or wrong | Copy `Saved/MCP/capability-token` again, without a trailing newline. If you deleted the file or changed **Capability Token**, the token changed. |
| **401** `Capability token does not match this session` | The token changed mid-session | Reconnect the client |
| **400** | A request the native server can't take: an `MCP-Protocol-Version` header it doesn't support, a missing `Mcp-Session-Id` header, or a malformed body. An unknown or expired session answers **404** | Reconnect the client so it starts a new session; if it keeps failing, update the client or use the stdio route ([protocol versions](Resources-and-Prompts#protocol-versions)) |
| **403** `Invalid Origin` | The request came from a web page | Browser origins are only accepted while token auth is on |
| **415** | A `POST` whose body is not declared as JSON | Send `Content-Type: application/json`. MCP clients do; `curl -d` alone does not |
| **421** | Token auth is off, and the request names another host or came through a proxy | Call `127.0.0.1` directly, or turn token auth on |
| **429** `TOO_MANY_PENDING_TOOL_CALLS` | 4 calls of this session, or 16 of all clients, are open at once | It was not run. Send it again once one of them has answered |
| **503** | More than 32 simultaneous connections | Close clients you don't use |
| `RATE_LIMITED` | More than 600 requests or 120 tool calls a minute from one client | Wait the `retryAfterSeconds` it names (the stdio server does this by itself), or raise the two limits in the [settings](Configuration#security-settings) |

> [!NOTE]
> The native server keeps at most 16 sessions. When all are taken, one idle for two minutes gives up its slot, and any session expires after an hour without activity. Reconnect after an expiry.

### `NOT_CONNECTED` from the stdio server

The stdio proxy can list a cached or placeholder tool while the editor is offline. A tool call then returns `NOT_CONNECTED`. This means the endpoint is unavailable, not necessarily that the editor crashed. Recent proxies can use the project's endpoint, crash and in-flight records to give more detail. Check whether the last operation took effect before retrying it.

1. **Start the editor** with the plugin, and check that the status bar reads **`MCP :3000`**. **`MCP off`** means the native server is off: tick **Enable Native MCP Server** and restart the editor.
2. **Check `UE_PROJECT_PATH`.** It must name the project that is open. From 0.6.1-beta-c the server reads the port from that project's `Saved/MCP/endpoint.json`, and `UNREAL_MCP_URL` overrides that file: remove one that points at an old port. An older server calls port 3000, so on another port set `UNREAL_MCP_URL`.

**`TOKEN_REFUSED`**, or before 0.6.1-beta-c a `NOT_CONNECTED` ending in `initialize answered HTTP 401`, means the editor is running but did not take the token. Point `UE_PROJECT_PATH` at the project that is open (the folder or its `.uproject`), or set `MCP_AUTOMATION_CAPABILITY_TOKEN`.

Once the editor answers, the next call goes through without a reconnect.

### The client lists 23 tools instead of `unreal`

That is a 0.5.x plugin or server. Update the plugin; if `npx` still runs a cached 0.5.30, use `unreal-engine-mcp-server@latest` once ([Upgrading](Upgrading)).

If the client shows the `unreal` tool **twice**, it has both routes configured. Keep one.

### The stdio server doesn't start

- `node --version` must be 20.19 or later.
- On Windows, some clients can't launch `npx` directly. Use `"command": "cmd"` with `"args": ["/c", "npx", "-y", "unreal-engine-mcp-server"]`, which is what `npx unreal-engine-mcp-server@beta init <client>` writes.
- Run the same command in a terminal to see its error: `npx -y unreal-engine-mcp-server`. Started by hand, it sits waiting for MCP messages on stdin. That's normal; stop it with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## The plugin does not build or load

| You see | Fix |
| --- | --- |
| *"Missing Modules … Engine modules cannot be compiled at runtime. Please build through your IDE."* | Generate project files, build the `Editor` target in Visual Studio, Rider or Xcode, then open the project |
| No way to compile at all | The project is Blueprint-only. Install the prebuilt plugin from [Fab](Installation#option-a-fab), add a C++ class (**Tools › New C++ Class**), or use [prebuilt binaries](Installation#option-c-prebuilt-binaries). |
| *"Plugin 'EngineWire' failed to load"* on the first open | Close the editor and open the project again |
| *"… because module 'EngineWire' could not be loaded"*, on 0.6.0 | 0.6.0 did not load while Movie Render Queue, Takes or MetaSound was switched off. Enable those three in **Edit › Plugins**, or take the 0.6.1 beta, which switches on the engine plugins it needs. |
| Compile errors after an update | Delete `Plugins/EngineWire/Binaries` and `Intermediate`, then rebuild. Make sure the plugin folders were replaced, not merged with the old ones, the bridge plugins included. |
| UnrealBuildTool refuses the compiler on UE 5.9 | Unreal 5.9 does not accept MSVC 14.51 or the first builds of 14.50 and 14.44. Install 14.50.35723 or 14.44.35211, or a later build of either. |
| Both `McpAutomationBridge` and `EngineWire` in `Plugins/` | Delete the old `McpAutomationBridge` folder. Two copies would both start listeners on the same ports. See [Upgrading](Upgrading#from-mcp-automation-bridge-to-enginewire). |
| Compile errors on your engine version | [Open an issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) with the engine version and the first errors from the build log |
| The build runs out of memory | The plugin has many source files. Close other programs, or lower UnrealBuildTool's parallel job count. |
| A capability says its engine plugin is missing (`..._PLUGIN_NOT_ENABLED`, `..._NOT_BUILT`) | Enable that engine plugin, in **Edit › Plugins** or with `system_control enable_plugin`, which turns on its [bridge plugin](Installation#bridge-plugins) too, and restart the editor. The Fab build has no bridges: take them from the release. |

## Calls fail

### The assistant invents names

`UNKNOWN_CAPABILITY`, `UNKNOWN_TOOL`, `UNKNOWN_ACTION` or `UNDECLARED_PARAMETER`, again and again, means the model guesses instead of following the workflow. The tool description and the server instructions both explain it, but not every client passes the instructions to the model.

> [!TIP]
> Add one line to your prompt or project instructions: *"Use the unreal tool: search, then describe, then execute, and copy each nextCall."* Smaller models benefit most.

### Refusals

| Code | Why | Fix |
| --- | --- | --- |
| `CONSENT_REQUIRED` | Expected for deletes and some other writes | The model should send the `consentGrant` from `describe` as `consent`; if it doesn't, tell it to ([Security › Consent](Security#consent)) |
| `PATH_NOT_PERMITTED` | With a [scoped token](Security#scopes-and-scoped-tokens): the path is outside the token's allowed prefixes, or could not be proven inside them, or the action works on the whole project | Use a path under those prefixes. A path outside `/Game`, `/Engine`, `/Script`, `/Temp`, `/Niagara` and the content mounts the editor reports is refused by the action itself (`INVALID_PATH`); a plugin's or Fab pack's mount (e.g. `/MyPlugin/...`) is accepted once the editor reports it. |
| `LEASE_HELD` | Another agent holds a lease on what the call would change | Wait until that agent is done, or work elsewhere |
| `REPEATED_FAILURE` | The same call failed three times in a row, each within a minute of the one before, so it was not run again | Change the call: read the last error, or `describe` the action again |
| `COMMAND_BLOCKED` | The console command chains commands (`;`, `&&`, `\|`, …) or is blocked, such as `quit` | Send one command per call |
| `RESULT_TOO_LARGE` | The reply would exceed about 100,000 characters (an image may add up to 6,000,000) and can't be split into pages | Narrow it with a filter, a folder or a `limit`, or keep only the fields you need with `options.select`. After a write, read the result back instead of sending it again |

### Calls time out, or the client gives up

- **A reply with `task.state: running`** (or `queued`) is not a failure. The call was still going after 27 seconds, so it answered early and the editor keeps working. Don't send it again: read the result with `get_task_result` (`waitSeconds: 25` answers the moment it ends), or stop it with `cancel_task` ([Long calls](Using-the-Gateway#long-calls)).
- A client whose own limit per tool call is under 30 seconds can still cut a call off before that answer. In Claude Code, raise `MCP_TOOL_TIMEOUT`.
- The native server ends a call when the editor has shown no progress on it for 5 minutes (a stuck game thread), and any call after an hour (a Movie Render Queue render has its own deadline); the stdio server waits up to 10 minutes for the editor's answer. A call that already answered `running` keeps going, and its result stays readable. See [Configuration › Timeouts](Configuration#timeouts).
- `EDITOR_MODAL_ACTIVE` means a dialog (save prompt, restore packages, an error) is waiting in the editor; the reply names its title. Close it and retry. `EDITOR_BLOCKED` means the editor's game thread hasn't ticked for over 15 seconds, or for a minute while another call holds it: wait for the blocking work (a Fab import, a long build) to end, then retry.

> [!IMPORTANT]
> **The editor keeps working after a timeout.** Read the state again before retrying, or retry with the same `options.idempotencyKey` so the work can't run twice.

## The editor is slow, or Play-In-Editor runs at a few frames per second

Unreal throttles an editor that isn't the foreground window, and automation mostly runs while you're in another one. From Unreal 5.1 on, a Play that a call started keeps its full speed while calls keep coming. A Play you started yourself, and the viewports, keep the editor's setting, and timing-sensitive checks there (movement, physics) can give nonsense results.

1. Turn off **Edit › Editor Preferences › General › Performance › Use Less CPU when in Background**.
2. Don't minimize the editor. A minimized editor is throttled even with that setting off.

## Asking for help

Open an [issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) or a [discussion](https://github.com/ChiR24/Unreal_mcp/discussions) with:

- [ ] plugin and server versions, engine version, operating system
- [ ] the route (native HTTP or stdio) and the client
- [ ] the failing request and its full reply (`errorCode`, `message`)
- [ ] the relevant Output Log lines (the categories that start with `LogEngineWire` and `LogMcp`, such as `LogEngineWireSubsystem` and `LogMcpNativeTransport`), and the stdio server log if you use that route

> [!CAUTION]
> Remove your capability token from anything you paste.

<p align="center"><a href="FAQ"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/faq-night.avif"><source type="image/avif" srcset="assets/pages/faq-day.avif"><img src="assets/pages/faq-day.webp" alt="Next: FAQ" width="56%"></picture></a></p>

<p align="center"><a href="Security">← Security</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="FAQ">FAQ →</a></p>
