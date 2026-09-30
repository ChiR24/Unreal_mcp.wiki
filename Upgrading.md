How to move from 0.5.x to the 0.6 line.

In 0.5.x each of the 23 tools (`manage_asset`, `control_actor`, ...) was its own MCP tool, and a client called them directly. In 0.6 a client sees a single tool, `unreal`, and those 23 became internal. Your old action names still work, but they now travel through `unreal`.

0.6 also validates parameters strictly, asks for a consent grant before destructive actions, and folds related actions into families. Details below; the full list is in the [changelog](https://github.com/ChiR24/Unreal_mcp/blob/dev/CHANGELOG.md).

## Steps

1. **Update the plugin.** Close the editor, replace `Plugins/McpAutomationBridge/` with the 0.6 version, reopen and let it rebuild ([Installation](Installation#updating)).
2. **Update the server, or drop it.** On the stdio route, change the package in your client config to `unreal-engine-mcp-server@beta`, or pin the exact version matching your plugin. Plain `unreal-engine-mcp-server` still installs 0.5.30. The native HTTP route needs no Node.js at all ([Connecting Clients](Connecting-Clients)).
3. **Check Node.js.** The stdio server needs 20.19 or later; Node 18 is no longer supported.
4. **Remove settings that no longer exist** (table below). They are ignored, so nothing breaks, but they mislead the next reader.
5. **Update your own scripts, custom clients and instructions** that name the old tools. For a model, the usual fix is one line: "use the unreal tool: search, then describe, then execute".
6. **Native HTTP clients need the token header** if you came from before 0.5.30, when tokens were off by default ([Security](Security#capability-tokens)).

Don't mix versions: a 0.5.30 server with a 0.6 plugin (or the other way round) is not supported.

## Calls: before and after

0.5.x, a direct tool call:

```json
{
  "name": "control_actor",
  "arguments": { "action": "spawn", "classPath": "/Script/Engine.PointLight", "actorName": "KeyLight" }
}
```

0.6, the same thing through the gateway:

```json
{
  "name": "unreal",
  "arguments": {
    "operation": "execute",
    "tool": "control_actor",
    "action": "spawn",
    "params": { "classPath": "/Script/Engine.PointLight", "actorName": "KeyLight" }
  }
}
```

`"capability": "control_actor.spawn"` can replace the `tool` and `action` pair. The parameters move into `params`, and `action` never goes inside `params`.

An old-style call is not executed. It answers with a migration receipt whose `nextCall` is the converted request, ready to send:

```json
{
  "success": false,
  "errorCode": "DIRECT_TOOL_CALL_REMOVED",
  "message": "Direct tool calls are removed. Call the 'unreal' gateway with operation 'execute' to run 'manage_asset.list'.",
  "nextCall": { "operation": "execute", "tool": "manage_asset", "action": "list", "params": { "path": "/Game" } }
}
```

An unknown tool name gets `nextCall: { "operation": "search" }`, and a known tool without an action gets a `describe` for that tool. There is no switch to bring back the 23-tool listing.

## Behavior you will notice

| 0.5.x | 0.6 |
| --- | --- |
| Unknown or misspelled parameters were often ignored | Refused with `UNDECLARED_PARAMETER`, listing the allowed names. Parameter names must match `describe` exactly. |
| Deletes ran on request | 62 capabilities need a `consent` grant in the call ([Security](Security#consent)) |
| Hundreds of separate actions | Related actions are folded into families with a selector (`kind`, `edit`, ...). Old names still resolve and fill in the selector for you ([Tools Reference](Tools-Reference#folded-families)). |
| Some actions reported success without doing the work | Those actions were either fixed or removed. A removed action answers `UNKNOWN_ACTION` with a suggestion. |
| Partial work could report success | Partial results are failures that list what happened (`DELETE_PARTIAL`, `PARTIAL_FAILURE`). `spawn` with a missing mesh fails with `MESH_NOT_FOUND` instead of spawning an empty actor. |
| Tools could be listed and hidden per client | The listing is always the one `unreal` tool. `configure` still enables or disables internal tools, and all 23 start enabled. |

Individual parameter renames (for example `sublevelPath` to `subLevelPath` on `manage_level`) are listed per release under **Migration** in the changelog. `describe` always shows the current names.

## Settings that no longer exist

| Setting | Removed in | Notes |
| --- | --- | --- |
| `MCP_GATEWAY_MODE` (env) | 0.6.0-beta-a | The gateway is permanent |
| **Enable Native Gateway** (`bEnableNativeGateway`) | 0.6.0-beta-a | Same |
| `WASM_ENABLED` (env) | 0.5.19 | WebAssembly support was removed |
| `ASSET_LIST_TTL_MS`, `MCP_DEFAULT_CATEGORIES`, `MCP_ROUTE_STDOUT_LOGS` (env) | after 0.6.0-beta-b | Logs always go to stderr; all tool categories start enabled |
| `MCP_METRICS_PORT` and the Prometheus endpoint | after 0.6.0-beta-b | Diagnostics are in the `ue://health` resource |
| `MCP_AUTOMATION_CLIENT_MODE`, `MCP_AUTOMATION_WS_PORTS`, `MCP_AUTOMATION_SERVER_LEGACY`, `MCP_AUTOMATION_MAX_AUTOMATION_REQUESTS_PER_MINUTE` (env) | after 0.6.0-beta-b | The plugin always listens; the stdio server always dials it |
| Plugin: `LogVerbosity`, `bApplyLogVerbosityToAll`, `bEnableSocketTelemetry`, `HeartbeatIntervalMs`, `EndpointUrl`, `ClientPort` | after 0.6.0-beta-b | The plugin's WebSocket client mode is gone |

"After 0.6.0-beta-b" means the change is on the `dev` branch and ships in the next release.

## Ports and defaults

- The plugin still listens on `8090` and `8091`. The stdio server now dials the first port in the project's **Listen Ports** (found through `UE_PROJECT_PATH`), or `8090`. A config that pins `MCP_AUTOMATION_PORT=8091` keeps working.
- The native HTTP server is still off by default, on port `3000`.
- The capability token has been required by default since 0.5.30.
