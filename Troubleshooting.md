# Troubleshooting

Organized by symptom. Start with the logs; they usually name the problem.

## Where to look

| What | Where |
| --- | --- |
| Is the plugin loaded? | The status bar in the level editor's bottom-right corner: **MCP off** (loaded, native HTTP off) or **MCP :3000 (N)** (native HTTP on, *N* clients connected). No indicator means the plugin did not load. |
| Plugin log | **Window > Output Log**, filtered by `LogMcp`. The native HTTP server logs as `LogMcpNativeTransport`. The same lines are in `<YourProject>/Saved/Logs/<YourProject>.log`. |
| stdio server log | stderr, which your client shows in its MCP server log. Claude Desktop writes it under `%APPDATA%\Claude\logs\` (Windows) or `~/Library/Logs/Claude/` (macOS); in Claude Code, run `claude --debug` or check `/mcp`. Set `LOG_LEVEL=debug` for connection details. |
| The failing call | The reply's `errorCode`, `message` and `nextCall`. The `receipt` has a `correlationId` to match against log lines. |

## Connecting

### Native HTTP client cannot connect

Work down the list:

1. **The editor must be running** with the project open. The native server lives inside the editor, so a client started before it simply fails to connect. Reconnect the client once the editor is up (in Claude Code, through `/mcp`).
2. **The status bar must read `MCP :3000`.** If it reads **MCP off**, tick **Enable Native MCP Server** in the plugin settings and restart the editor.
3. **Check the port.** `Failed to start Native MCP server on port 3000` in the Output Log means another program holds it. Change **Native MCP Port** (or set `MCP_NATIVE_PORT`) and update the client URL.
4. **HTTP 401 `Invalid capability token`.** The `X-MCP-Capability-Token` header is missing or doesn't match. Copy `Saved/MCP/capability-token` again, without a trailing newline. If you deleted the file or changed **Capability Token**, the token has changed. `Capability token does not match this session` means the token changed during a session: reconnect.
5. **Check the URL and transport.** Use `http://127.0.0.1:3000/mcp`, including the `/mcp` path, with the client's *Streamable HTTP* transport (Claude Code calls it `http`). A client limited to the old SSE-only transport won't work.
6. **HTTP 400** on a request that names a protocol version means the client uses a version the native server doesn't support. Update the client or use the stdio route ([Resources and Prompts](Resources-and-Prompts#protocol-versions)).
7. **HTTP 403 `Invalid Origin`**: the request came from a web page. The endpoint only accepts browser origins while token auth is on.
8. **HTTP 503**: more than 32 simultaneous connections. Close clients you don't use. There are also at most 16 sessions. When all 16 are taken, a session idle for two minutes gives up its slot, and any session expires after an hour without activity. Reconnect after an expiry.

### `NOT_CONNECTED` from the stdio server

The server starts without the editor and connects on the first call, so tools appear even when nothing is running. Every `execute` then answers something like:

```text
Unreal Engine is not connected: no bridge listener responded at ws://127.0.0.1:8090.
```

1. **Start the editor** with the plugin, and check that the status bar indicator is there.
2. **Check the port.** The server dials `MCP_AUTOMATION_PORT`, or else the first **Listen Ports** entry of the project in `UE_PROJECT_PATH`, or else `8090`. If `UE_PROJECT_PATH` points at a different project than the one that is open, the port can be wrong.
3. **Port 8090 taken by another program?** The plugin skips a busy port and still listens on `8091`. Set `MCP_AUTOMATION_PORT=8091`, or change **Listen Ports**.
4. **Handshake refused (token).** A `UE_PROJECT_PATH is not set; cannot locate the capability-token file` or `Token file not readable` warning means the server has no token to present, and the plugin refuses the connection. Fix `UE_PROJECT_PATH` (the project folder or its `.uproject`), or set `MCP_AUTOMATION_CAPABILITY_TOKEN`.
5. **Always Listen** must be on in the plugin settings (it is by default).

### The client lists 23 tools instead of `unreal`

That is the 0.5.30 server. npm's default tag is still 0.5.30; use `unreal-engine-mcp-server@beta` ([Upgrading](Upgrading)).

### The client shows the `unreal` tool twice

The same client has both routes configured. Keep one.

### The stdio server doesn't start

- `node --version` must be 20.19 or later.
- On Windows, some clients can't launch `npx` directly: use `"command": "cmd"` with `"args": ["/c", "npx", "-y", "unreal-engine-mcp-server@beta"]`.
- Run the same command in a terminal to see its error: `npx -y unreal-engine-mcp-server@beta`. Started by hand, it waits for MCP messages on stdin; that is normal, so stop it with Ctrl+C.

## The plugin does not build or load

- **"Missing Modules ... Engine modules cannot be compiled at runtime. Please build through your IDE."** Generate project files, build the `Editor` target in Visual Studio, Rider or Xcode, then open the project.
- **Blueprint-only project**: there is nothing to compile the plugin into. Add a C++ class (**Tools > New C++ Class**) or use [prebuilt binaries](Installation#option-c-prebuilt-binaries).
- **"Plugin 'McpAutomationBridge' failed to load"** on the very first open: close the editor and open the project again.
- **Compile errors after an update**: delete `Plugins/McpAutomationBridge/Binaries` and `Intermediate`, then rebuild. Make sure the whole plugin folder was replaced, not merged with the old one.
- **Compile errors on your engine version**: please open an [issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) with the engine version and the first errors from the build log.
- **The build runs out of memory**: the plugin has many source files. Close other programs, or lower UnrealBuildTool's parallel job count.
- **A capability says its engine plugin is missing**: enable that engine plugin ([Installation](Installation#engine-plugins-it-uses)). PCG support is compiled in only when the project itself enables PCG, so enable it and rebuild.

## Calls fail

### The assistant invents names

`UNKNOWN_CAPABILITY`, `UNKNOWN_TOOL`, `UNKNOWN_ACTION` or `UNDECLARED_PARAMETER` over and over means the model guesses instead of following the workflow. The tool description and the server instructions both explain it, but not every client passes the instructions to the model. Add one line to your prompt or project instructions: *"Use the unreal tool: search, then describe, then execute, and copy each nextCall."* Smaller models benefit most.

### `CONSENT_REQUIRED`

This is expected for deletes and other destructive work. The model should send the `consentGrant` from `describe` as `consent`. If it doesn't, tell it to ([Security](Security#consent)).

### `PATH_NOT_PERMITTED`

Asset paths must start with `/Game`, `/Engine`, `/Script`, `/Temp` or `/Niagara`. Content from a plugin with its own mount point (for example `/MyPlugin/...`) needs that prefix added to `MCP_ADDITIONAL_PATH_PREFIXES` on the stdio route. With a [scoped token](Security#scopes-and-scoped-tokens), the path must also be inside the token's allowed prefixes.

### `COMMAND_BLOCKED`

The console command contains chaining (`;`, `&&`, `|`, ...) or a blocked command such as `quit`. Send commands one per call.

### `RESULT_TOO_LARGE`

The reply would exceed about 100,000 characters (6,000,000 for images). Narrow the request with a filter, a folder or a `limit`, or ask for a summary variant.

### Calls time out, or the client gives up

- Long operations (lighting builds, imports, packaging, renders) can outlast your client's limit per tool call. In Claude Code, raise `MCP_TOOL_TIMEOUT`.
- Either route stops waiting for a single call after 5 minutes (a native Movie Render Queue render can wait longer). [Configuration](Configuration#timeouts) has the full picture.
- **The editor keeps working after a timeout.** Read the state again before retrying, or retry with the same `options.idempotencyKey` so the work can't run twice.
- `EDITOR_BLOCKED` means the editor's game thread hasn't ticked for over 15 seconds, almost always because a modal dialog is waiting in the editor (save prompts, restore packages, errors). Dismiss it and retry.

## The editor is slow, or Play-In-Editor runs at a few frames per second

Unreal throttles an editor that isn't the foreground window. Automation mostly runs while you're in another window, so everything gets slow, and timing-sensitive Play-In-Editor checks (movement, physics) give nonsense results.

- Turn off **Edit > Editor Preferences > General > Performance > Use Less CPU when in Background**.
- Don't minimize the editor. A minimized editor is throttled even with that setting off.

## Asking for help

Open an [issue](https://github.com/ChiR24/Unreal_mcp/issues/new/choose) or a [discussion](https://github.com/ChiR24/Unreal_mcp/discussions) with:

- plugin and server versions, engine version, operating system;
- the route (native HTTP or stdio) and the client;
- the failing request and its full reply (`errorCode`, `message`);
- the relevant `LogMcp` lines from the Output Log, and the stdio server log at `LOG_LEVEL=debug` if you use that route.

Remove your capability token from anything you paste.
