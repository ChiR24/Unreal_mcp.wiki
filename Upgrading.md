<p align="center"><img src="assets/headers/Upgrading.svg" alt="Help · Upgrading: from 0.5.x to one tool" width="100%"></p>

Moving from 0.5.x to 0.6, where your old action names keep working but go through a single tool. Already on a 0.6 beta? [Skip to the plugin rename](#from-mcp-automation-bridge-to-enginewire).

<table>
<tr>
<td width="33%" valign="top">

**🧭 One tool**<br>
The 23 tools (`manage_asset`, `control_actor`, …) became internal. Clients see one tool, `unreal`, and call the old actions through it.

</td>
<td width="33%" valign="top">

**🧾 Strict parameters**<br>
Parameter names must match the contract exactly. Unknown ones are refused with a list of the allowed names.

</td>
<td width="33%" valign="top">

**✋ Consent for deletes**<br>
Deletes, and some other writes, need a consent grant in each call.

</td>
</tr>
</table>

The full list of changes is in the [changelog](https://github.com/ChiR24/Unreal_mcp/blob/dev/CHANGELOG.md), under the **Migration** sections of the 0.6.0 betas (the 0.6.0 entry itself sums them up under Changed and Removed).

## Checklist

- [ ] **Update the plugin.** Install 0.6 from [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc), or close the editor, replace `Plugins/McpAutomationBridge/` with the 0.6 plugin from a release, reopen and let it rebuild ([📦 Installation](Installation#updating)). The plugin is now `EngineWire`: follow [the rename steps](#from-mcp-automation-bridge-to-enginewire).
- [ ] **Update the server, or drop it.** On the stdio route, use `unreal-engine-mcp-server` 0.6.0 or later (if `npx` still runs a cached 0.5.30, use `unreal-engine-mcp-server@latest` once). It relays to the plugin's native server, so turn **Enable Native MCP Server** on if your project has it off. The native HTTP route needs no Node.js at all ([🔌 Connecting Clients](Connecting-Clients)).
- [ ] **Check Node.js.** The stdio server needs 20.19 or later; Node 18 is no longer supported.
- [ ] **Remove settings that no longer exist** ([table below](#settings-that-no-longer-exist)). They're ignored, so nothing breaks, but they mislead the next reader.
- [ ] **Update your own scripts, clients and prompts** that name the old tools. For a model, one line usually does it: *"use the unreal tool: search, then describe, then execute"*.
- [ ] **Add the token header to native HTTP clients**: tokens are required by default since 0.6.0-beta-a, and were off by default in 0.5.30 and earlier ([🔐 Security](Security#capability-tokens)).

> [!WARNING]
> Don't mix versions. A 0.5.30 server with a 0.6 plugin, or the other way round, is not supported.

## Calls: before and after

**❌ 0.5.x:** a direct call to a tool

```json
{
  "name": "control_actor",
  "arguments": {
    "action": "spawn",
    "classPath": "/Script/Engine.PointLight",
    "actorName": "KeyLight"
  }
}
```

**✅ 0.6:** the same call through `unreal`

```json
{
  "name": "unreal",
  "arguments": {
    "operation": "execute",
    "tool": "control_actor",
    "action": "spawn",
    "params": {
      "classPath": "/Script/Engine.PointLight",
      "actorName": "KeyLight"
    }
  }
}
```

- The parameters move into `params`, and `action` never goes inside `params`.
- `tool` and `action` keep their old values, so existing action names carry over. Both routes also accept the capability id instead, as `"capability": "control_actor.spawn"`.

An old-style call isn't executed. It answers with a migration receipt whose `nextCall` is the converted request, ready to send:

```json
{
  "success": false,
  "errorCode": "DIRECT_TOOL_CALL_REMOVED",
  "message": "Direct tool calls are removed. Call the 'unreal' gateway with operation 'execute' to run 'manage_asset.list'.",
  "nextCall": { "operation": "execute", "tool": "manage_asset", "action": "list", "params": { "path": "/Game" } }
}
```

An unknown tool name gets `nextCall: { "operation": "search" }`, and a known tool without an action gets a `describe` of that tool. There is no switch to bring the 23-tool listing back.

## Behavior you'll notice

| | 0.5.x | 0.6 |
| :---: | --- | --- |
| 🧾 | Unknown or misspelled parameters were often ignored | Refused with `UNDECLARED_PARAMETER`, listing the allowed names. Names must match `describe` exactly. |
| ✋ | Deletes ran on request | 69 capabilities need a `consent` grant in the call ([🔐 Security](Security#consent)) |
| ⏳ | A long call ran until the client gave up, and its result was lost | A call still running after 27 seconds answers with a task, and `get_task_result` reads its result later ([🧭 Long calls](Using-the-Gateway#long-calls)) |
| 🗂️ | Hundreds of separate actions | Related actions are folded into families with a selector (`kind`, `edit`, …). Old names still resolve and fill in the selector for you ([🧰 Tools Reference](Tools-Reference#folded-families)). |
| 🎯 | Some actions reported success without doing the work | Those actions were fixed or removed. A removed action answers `UNKNOWN_ACTION` with a suggestion. |
| 📋 | Partial work could report success | Partial results are failures that list what happened (`DELETE_PARTIAL`, `PARTIAL_FAILURE`). `spawn` with a missing mesh fails with `MESH_NOT_FOUND` instead of spawning an empty actor. |
| 🧰 | Tools could be listed and hidden per client | The listing is always the one `unreal` tool. `configure` still enables or disables internal tools, and all 23 start enabled. |

Individual parameter renames (for example `sublevelPath` to `subLevelPath` on `manage_level`) are listed per release in the changelog. `describe` always shows the current names.

## Settings that no longer exist

| Setting | Removed in | Notes |
| --- | --- | --- |
| `MCP_GATEWAY_MODE` (env) | 0.6.0-beta-a | The gateway is permanent |
| **Enable Native Gateway** (`bEnableNativeGateway`) | 0.6.0-beta-a | Same |
| `WASM_ENABLED` (env) | 0.5.19 | WebAssembly support was removed |
| `ASSET_LIST_TTL_MS`, `MCP_DEFAULT_CATEGORIES`, `MCP_ROUTE_STDOUT_LOGS` (env) | 0.6.0-beta-c | Logs always go to stderr; all tool categories start enabled |
| `MCP_METRICS_PORT` and the Prometheus endpoint | 0.6.0-beta-c | Diagnostics are in the `ue://health` resource |
| `MCP_AUTOMATION_CLIENT_MODE`, `MCP_AUTOMATION_WS_PORTS`, `MCP_AUTOMATION_SERVER_LEGACY`, `MCP_AUTOMATION_MAX_AUTOMATION_REQUESTS_PER_MINUTE` (env) | 0.6.0-beta-c | The plugin always listens |
| Plugin: `LogVerbosity`, `bApplyLogVerbosityToAll`, `bEnableSocketTelemetry`, `HeartbeatIntervalMs`, `EndpointUrl`, `ClientPort` | 0.6.0-beta-c | The plugin's WebSocket client mode is gone |
| `MCP_AUTOMATION_HOST`, `MCP_AUTOMATION_PORT`, `MCP_AUTOMATION_USE_TLS`, `MCP_ADDITIONAL_PATH_PREFIXES`, `MCP_CONNECTION_TIMEOUT_MS`, `MCP_REQUEST_TIMEOUT_MS` and the other stdio server settings (env), `.env` files, the `proxy` argument | 0.6.0 | The stdio server is a relay to the plugin's native server. It reads `UE_PROJECT_PATH`, `MCP_AUTOMATION_CAPABILITY_TOKEN`, `UNREAL_MCP_URL`, `UNREAL_MCP_PROXY_CACHE` and `LOG_LEVEL`; a `proxy` argument is ignored. |

## From MCP Automation Bridge to EngineWire

Since 0.6.0-beta-f the editor plugin is called **EngineWire**; it was MCP Automation Bridge. Releases up to `0.6.0-beta-e` use the old name. Only the plugin's own names changed:

| | Before | Now |
| --- | --- | --- |
| **Folder** | `Plugins/McpAutomationBridge/` with `McpAutomationBridge.uplugin` | `Plugins/EngineWire/` with `EngineWire.uplugin` |
| **Release archive** | `McpAutomationBridge-plugin-<version>.zip` | `EngineWire-plugin-<version>.zip` |
| **Settings page** | **Project Settings › Plugins › MCP Automation Bridge** | **Project Settings › Plugins › EngineWire** |
| **ini section** | `[/Script/McpAutomationBridge.McpAutomationBridgeSettings]` | `[/Script/EngineWire.EngineWireSettings]` |
| **Modules and logs** | `McpAutomationBridge`, `McpAutomationBridgeFab`; `LogMcpAutomationBridgeSubsystem` | `EngineWire`, `EngineWireFab`; `LogEngineWireSubsystem` |

**Unchanged:** the `unreal` tool and every capability, the npm package `unreal-engine-mcp-server`, the MCP Registry entry, `MCP_AUTOMATION_CAPABILITY_TOKEN`, the ports, and the capability token in `Saved/MCP/`. Clients need no change.

1. Close the editor.
2. Delete `Plugins/McpAutomationBridge/` and put `Plugins/EngineWire/` in its place. A clone referenced through `AdditionalPluginDirectories` picks up the new folder with `git pull`; the sync script (`npm run automation:sync`) now copies `EngineWire` and removes a `McpAutomationBridge` folder left beside it.
3. If your `.uproject` lists the plugin under `"Plugins"`, rename that entry's `"Name"` from `McpAutomationBridge` to `EngineWire`.
4. In `Config/DefaultGame.ini`, rename the section header to `[/Script/EngineWire.EngineWireSettings]`. Until you do, the old section keeps working: the plugin reads it while the new section is empty.
5. Open the project and let it build.

> [!WARNING]
> Don't keep both folders. Two copies of the plugin would both start listeners on the same ports.

## Ports and defaults

| | Now |
| --- | --- |
| **WebSocket listener** | Still `8090` and `8091`. Since 0.6.0 neither route uses it: the stdio server relays to `/mcp`. |
| **Native HTTP server** | On by default since 0.6.0, on port `3000`; the 0.6.0 Fab build ships with it off |
| **Capability token** | Required by default since 0.6.0-beta-a (off by default in 0.5.x) |

---

<div align="center">

[← 💬 FAQ](FAQ) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [🛠️ Development →](Development)

</div>
