<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/upgrading-night.webp"><source type="video/mp4" srcset="assets/pages/upgrading-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/upgrading-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/upgrading-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/upgrading-day.avif"><source type="image/avif" srcset="assets/pages/upgrading-day.avif"><img src="assets/pages/upgrading-day.webp" alt="STEP UP. The letters are steps that rise from left to right, marked 0.5.30, 0.6.0 and 0.6.1 beta. People climb across the roofs to the highest one." width="100%"></picture></p>

You will be on the version this wiki describes, with your settings and your token still in place. From 0.6.0, the stable release, to 0.6.1, which is in beta, it is a short list. From 0.5.x your old action names keep working, but go through a single tool. On an early 0.6 beta, the plugin still has its [old name](#from-mcp-automation-bridge-to-enginewire).

<p><a href="#from-060-to-061"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/upgrading-1-night.avif"><img src="assets/streets/upgrading-1-day.avif" alt="From 0.6.0 to 0.6.1" width="25%" align="top"></picture></a><a href="#from-05x-to-06"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/upgrading-2-night.avif"><img src="assets/streets/upgrading-2-day.avif" alt="From 0.5.x to 0.6" width="25%" align="top"></picture></a><a href="#from-mcp-automation-bridge-to-enginewire"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/upgrading-3-night.avif"><img src="assets/streets/upgrading-3-day.avif" alt="The rename to EngineWire" width="25%" align="top"></picture></a><a href="#ports-and-defaults"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/upgrading-4-night.avif"><img src="assets/streets/upgrading-4-day.avif" alt="Ports and defaults" width="25%" align="top"></picture></a></p>

**On this page** · [From 0.6.0 to 0.6.1](#from-060-to-061) · [From 0.5.x to 0.6](#from-05x-to-06) · [The rename](#from-mcp-automation-bridge-to-enginewire) · [Ports and defaults](#ports-and-defaults)

## From 0.6.0 to 0.6.1

0.6.1 is in beta. Its newest build is [0.6.1-beta-d](https://github.com/ChiR24/Unreal_mcp/releases/tag/v0.6.1-beta-d), a pre-release on GitHub; 0.6.0 stays the stable release until 0.6.1 is final. [What's new](https://enginewire.dev/whats-new) says what the beta brings, and whether to wait. Replace the plugin ([Installation](Installation#updating)) and you're done, unless one of these is yours:

| If you… | Then |
| --- | --- |
| installed 0.6.0 from Fab | The MCP server now runs from the first start; there is nothing to switch on |
| reached the editor from another machine | The native server no longer binds a LAN address. Use an SSH tunnel (`ssh -L 3000:127.0.0.1:3000 you@workstation`) and keep the client on `http://127.0.0.1:3000/mcp` ([Security](Security#other-machines)) |
| use the stdio route | `unreal-engine-mcp-server` keeps working on port `3000`. `unreal-engine-mcp-server@beta` adds the `init` and `doctor` commands |
| used the plugin's WebSocket listener | It is off by default. Turn on **Always Listen** and restart the editor. A LAN address also requires **Allow Non Loopback**, **Require Capability Token** and **Enable TLS** |
| used DMX, Groom, USD, Mutable, nDisplay, Live Link or another optional engine plugin through EngineWire | Those actions live in [bridge plugins](Installation#bridge-plugins): copy their folders beside `EngineWire`, and run `enable_plugin` on the engine plugin |
| used Epic's editor toolsets | Turn on **Use Epic's Unreal MCP** ([Configuration](Configuration#epics-unreal-mcp)) |
| build from a clone | Run `npm ci` for the proxy and `npm run ortools:fetch` for the plugin. The editor plugin release archive includes the solver libraries |
| turned off Movie Render Queue, Takes or MetaSound | Enabling EngineWire turns them on again: it needs them to load |
| hand out [scoped tokens](Security#scopes-and-scoped-tokens) | A token without `write` no longer runs `export_level`, nor `screenshot` with a `path` or `export_mesh` with an `outputPath`. `execute_python` needs `destructive` as well as `write`. A token held to folders cannot run it at all, nor anything else that acts on the whole project, such as builds, settings and plugins |
| call the server with `curl` or a client of your own | Send `Content-Type: application/json` with every `POST`. Without it the answer is `415` |
| delete folders through the tool | A folder that something outside it uses is kept. `force: true` deletes it anyway |
| read `inspect_class` or property values in a script | A default is the `defaultValue` of its property's row, inherited properties come with `inherited` or `propertyNames`, an engine struct is an object of its fields, and a whole number past 2^53 is text |
| match error codes in a script | Expect `MISSING_PARAMETER`, `PIE_ACTIVE`, `PIE_NOT_RUNNING`, `INVALID_SEQUENCE` and `INVALID_ARGUMENT` where several spellings were in use, and `FEATURE_UNAVAILABLE` or `SWITCHED_OFF` instead of `ENGINE_VERSION_UNSUPPORTED` |

Calls are stricter in a few places: stop Play before editing the level (or send `options.afterPlay`), copy an engine material into `/Game` before changing it, and send long text only in the parameters that take it. `describe` shows each contract as it is now, and the [changelog](https://github.com/ChiR24/Unreal_mcp/blob/dev/CHANGELOG.md) lists every change under **Migration**.

**From an earlier 0.6.1 beta:** if cloud apps use your editor, switch remote access on once on each machine, in **Tools › Connect AI Apps**. The project's own setting, which source control shares, lets no app in by itself any more. A machine whose apps have signed in before counts as switched on.

## From 0.5.x to 0.6

Three things are different:

- **One tool.** The 23 tools (`manage_asset`, `control_actor`, …) became internal. Clients see one tool, `unreal`, and call the old actions through it.
- **Strict parameters.** Parameter names must match the contract exactly. Unknown ones are refused with a list of the allowed names.
- **Consent for deletes.** Deletes, and some other writes, need a consent grant in each call.

The full list of changes is in the [changelog](https://github.com/ChiR24/Unreal_mcp/blob/dev/CHANGELOG.md), under the **Migration** sections of the 0.6.0 betas (the 0.6.0 entry itself sums them up under Changed and Removed).

### Checklist

- [ ] **Update the plugin.** Install the current release from [Fab](https://www.fab.com/listings/9407137f-14b3-44a8-af0e-e9c6a9c9f6fc), or close the editor, replace `Plugins/McpAutomationBridge/` with the plugin from a release, reopen and let it rebuild ([Installation](Installation#updating)). The plugin is now `EngineWire`: follow [the rename steps](#from-mcp-automation-bridge-to-enginewire).
- [ ] **Update the server, or drop it.** On the stdio route, use the current `unreal-engine-mcp-server` (if `npx` still runs a cached 0.5.30, use `unreal-engine-mcp-server@latest` once). It relays to the plugin's native server, so turn **Enable Native MCP Server** on if your project has it off. The native HTTP route needs no Node.js at all ([Connecting Clients](Connecting-Clients)).
- [ ] **Check Node.js.** The stdio server needs 20.19 or later; Node 18 is no longer supported.
- [ ] **Remove settings that no longer exist** ([table below](#settings-that-no-longer-exist)). They're ignored, so nothing breaks, but they mislead the next reader.
- [ ] **Update your own scripts, clients and prompts** that name the old tools. For a model, one line usually does it: *"use the unreal tool: search, then describe, then execute"*.
- [ ] **Add the token header to native HTTP clients**: tokens are required by default since 0.6.0-beta-a, and were off by default in 0.5.30 and earlier ([Security](Security#capability-tokens)).

> [!WARNING]
> Don't mix versions. A 0.5.30 server with a 0.6 plugin, or the other way round, is not supported.

### Calls: before and after

**0.5.x:** a direct call to a tool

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

**0.6:** the same call through `unreal`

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
  "message": "Direct tool calls are removed. Call the 'unreal' gateway with ...",
  "nextCall": { "operation": "execute", "tool": "manage_asset", "action": "list", "params": { "path": "/Game" } }
}
```

An unknown tool name gets `nextCall: { "operation": "search" }`, and a known tool without an action gets a `describe` of that tool. There is no switch to bring the 23-tool listing back.

### Behavior you'll notice

| 0.5.x | 0.6 |
| --- | --- |
| Unknown or misspelled parameters were often ignored | Refused with `UNDECLARED_PARAMETER`, listing the allowed names. Names must match `describe`; only a close neighbour of one, such as `mesh` for `meshPath`, is taken. |
| Deletes ran on request | 66 capabilities need a consent grant in each call, and 13 more when a parameter makes them risky ([Security](Security#consent)) |
| A long call ran until the client gave up, and its result was lost | A call still running after 27 seconds answers with a task, and `get_task_result` reads its result later ([Long calls](Using-the-Gateway#long-calls)) |
| Hundreds of separate actions | Related actions are folded into families with a selector (`kind`, `edit`, …). Old names still resolve and fill in the selector for you ([Tools Reference](Tools-Reference#folded-families)). |
| Some actions reported success without doing the work | Those actions were fixed or removed. A removed action answers `UNKNOWN_ACTION` with a suggestion. |
| Partial work could report success | Partial results are failures that list what happened (`DELETE_PARTIAL`, `PARTIAL_FAILURE`). `spawn` with a missing mesh fails with `MESH_NOT_FOUND` instead of spawning an empty actor. |
| Tools could be listed and hidden per client | Local clients see `unreal`; remote access also lists `unreal_look`. `configure` enables or disables internal tools without changing the listing. |

Individual parameter renames (for example `sublevelPath` to `subLevelPath` on `manage_level`) are listed per release in the changelog. `describe` always shows the current names.

### Settings that no longer exist

| Setting | Removed in | Notes |
| --- | --- | --- |
| `MCP_GATEWAY_MODE` (env) | 0.6.0-beta-a | The gateway is permanent |
| **Enable Native Gateway** (`bEnableNativeGateway`) | 0.6.0-beta-a | Same |
| `WASM_ENABLED` (env) | 0.5.19 | WebAssembly support was removed |
| `ASSET_LIST_TTL_MS`, `MCP_DEFAULT_CATEGORIES`, `MCP_ROUTE_STDOUT_LOGS` (env) | 0.6.0-beta-c | Logs always go to stderr; all tool categories start enabled |
| `MCP_METRICS_PORT` and the Prometheus endpoint | 0.6.0-beta-c | Diagnostics are in the `ue://health` resource |
| `MCP_AUTOMATION_CLIENT_MODE`, `MCP_AUTOMATION_WS_PORTS`, `MCP_AUTOMATION_SERVER_LEGACY`, `MCP_AUTOMATION_MAX_AUTOMATION_REQUESTS_PER_MINUTE` (env) | 0.6.0-beta-c | The plugin listens; the server never does |
| Plugin: `LogVerbosity`, `bApplyLogVerbosityToAll`, `bEnableSocketTelemetry`, `HeartbeatIntervalMs`, `EndpointUrl`, `ClientPort` | 0.6.0-beta-c | The plugin's WebSocket client mode is gone |
| `MCP_AUTOMATION_HOST`, `MCP_AUTOMATION_PORT`, `MCP_AUTOMATION_USE_TLS`, `MCP_ADDITIONAL_PATH_PREFIXES`, `MCP_CONNECTION_TIMEOUT_MS`, `MCP_REQUEST_TIMEOUT_MS` and the other stdio server settings (env), `.env` files, the `proxy` argument | 0.6.0 | The stdio server is a relay to the plugin's native server. It reads the few variables on [Configuration](Configuration#environment-variables-stdio-server); a `proxy` argument is ignored. |

## From MCP Automation Bridge to EngineWire

Since 0.6.0-beta-f the editor plugin is called **EngineWire**; it was MCP Automation Bridge. Releases up to `0.6.0-beta-e` use the old name. Only the plugin's own names changed:

|  | Before | Now |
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

|  | Now |
| --- | --- |
| **Native HTTP server** | On by default, on port `3000`; `0` gives each project a port of its own. Loopback only since 0.6.1. |
| **WebSocket listener** | Off by default since 0.6.1 (**Always Listen**); `8090` and `8091` when on. Neither route uses it: the stdio server relays to `/mcp`. |
| **Remote access** | New in 0.6.1, off by default: [Remote Access](Remote-Access) |
| **Capability token** | Required by default since 0.6.0-beta-a (off by default in 0.5.x) |

<p align="center"><a href="Development"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/development-night.avif"><source type="image/avif" srcset="assets/pages/development-day.avif"><img src="assets/pages/development-day.webp" alt="Next: Development" width="56%"></picture></a></p>

<p align="center"><a href="FAQ">← FAQ</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Development">Development →</a></p>
