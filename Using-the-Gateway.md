<p align="center"><img src="assets/headers/Using-the-Gateway.svg" alt="Use it · Using the Gateway: search, describe, execute" width="100%"></p>

The server exposes exactly one MCP tool, **`unreal`**. Everything the editor can do sits behind it, reached through four operations:

<table>
<tr>
<td width="25%" valign="top">

**🔎 `search`**<br>
Find capabilities from a few plain words.

</td>
<td width="25%" valign="top">

**📄 `describe`**<br>
Read one capability's exact contract, or browse the catalog.

</td>
<td width="25%" valign="top">

**▶️ `execute`**<br>
Run one capability with validated parameters.

</td>
<td width="25%" valign="top">

**⚙️ `configure`**<br>
Enable or disable groups of internal tools. Never touches the editor.

</td>
</tr>
</table>

Your assistant drives all of this by itself; the tool description and the server's instructions tell it the order. This page is for understanding what it does, writing better prompts, debugging a failed call, or building your own client. The replies shown are real, trimmed for length.

**On this page** · [Workflow](#the-workflow) · [search](#search) · [describe](#describe) · [execute](#execute) · [configure](#configure) · [Errors](#when-a-call-fails) · [Old direct calls](#old-direct-tool-calls) · [Tips](#getting-good-results)

> [!NOTE]
> **Why only one tool?** Listing about 400 actions with full schemas would fill a model's context before it did anything. With one tool, the model loads only the contract it is about to use.

## The workflow

```mermaid
sequenceDiagram
    autonumber
    participant M as AI model
    participant G as unreal tool
    participant E as Unreal Editor
    M->>G: search · "spawn actor"
    G-->>M: matching rows, each with a nextCall
    M->>G: describe · the chosen row's nextCall
    G-->>M: exact contract + nextCall for execute
    M->>G: execute · nextCall with params filled in
    G->>E: validated request
    E-->>G: result
    G-->>M: data + receipt
```

1. **search** with 2-4 words naming a verb and an object.
2. **describe** the row that fits, by sending that row's `nextCall` unchanged.
3. **execute** by sending describe's `nextCall` with `params` filled in, using only the parameter names describe listed.

> [!TIP]
> Every reply carries a **`nextCall`**, a ready-to-send request for the next step. Errors carry one too, so a model that follows `nextCall` rarely gets lost.

## search

```json
{ "operation": "search", "query": "spawn actor", "limit": 3 }
```

<details>
<summary><b>Reply</b> (first two rows)</summary>

```json
{
  "success": true,
  "operation": "search",
  "catalogRevision": "bb9099d0d0217b0c",
  "results": [
    {
      "capability": "control_actor.spawn",
      "parentTool": "control_actor",
      "action": "spawn",
      "domain": "actor",
      "family": "spawn",
      "summary": "Spawn an actor from a class or mesh path, or from a Blueprint, or many actors in one batch.",
      "effect": "write",
      "availability": { "status": "available", "requiredPlugins": [], "editorStates": ["edit"] },
      "policy": { "requiredScope": "write", "consent": "none" },
      "runnable": true,
      "nextCall": { "operation": "describe", "capability": "control_actor.spawn" }
    },
    {
      "capability": "control_actor.delete",
      "summary": "Delete actors by name, or every actor carrying a tag.",
      "effect": "destructive",
      "policy": { "requiredScope": "destructive", "consent": "explicit" },
      "nextCall": { "operation": "describe", "capability": "control_actor.delete" }
    }
  ]
}
```

</details>

Each row says whether the capability reads, writes or destroys (`effect`), which scope and consent it needs (`policy`), and which engine plugins and editor states it expects (`availability`).

| Field | Use |
| --- | --- |
| `query` | 2-4 plain words: `spawn actor`, `add variable blueprint`, `save level`, `set light intensity`. Full sentences and filler words rank worse. |
| `domain` · `family` · `tool` | Narrow to one area, for example `"domain": "widget"` or `"tool": "manage_sequence"` |
| `effect` | `read`, `write` or `destructive`. `"effect": "read"` is handy for "look, don't touch". |
| `limit` · `offset` · `cursor` | Paging. `limit` defaults to 12 and caps at 25; pass `nextCursor` back as `cursor` to continue. |
| `maxBytes` | Byte ceiling for the reply (512 to 262,144). Rows drop from the end until it fits, and `truncated` says so. |

## describe

Send the row's `nextCall`:

```json
{ "operation": "describe", "capability": "control_actor.spawn" }
```

<details>
<summary><b>Reply</b> (trimmed)</summary>

```json
{
  "success": true,
  "operation": "describe",
  "capability": "control_actor.spawn",
  "summary": "Spawn an actor from a class or mesh path, or from a Blueprint, or many actors in one batch.",
  "parameters": [
    { "name": "classPath", "type": "string", "required": false, "description": "Unreal class path (e.g. /Script/Engine.PointLight) for the actor to spawn.", "variants": ["class"] },
    { "name": "blueprintPath", "type": "string", "required": false, "description": "Canonical /Game Blueprint asset path to spawn from.", "variants": ["blueprint"] },
    { "name": "actors", "type": "array", "required": false, "description": "Actors to spawn, 1-500. ...", "variants": ["batch"] }
  ],
  "parameterCount": 12,
  "inputSchema": { "...": "JSON Schema of exactly these parameters" },
  "outputSchema": { "...": "what a successful reply contains" },
  "examples": [ { "title": "...", "input": { "...": "..." }, "output": { "...": "..." } } ],
  "policy": { "requiredScope": "write", "consent": "none" },
  "nextCall": { "operation": "execute", "capability": "control_actor.spawn", "tool": "control_actor", "action": "spawn", "params": {} }
}
```

</details>

The reply is the whole contract for that one capability and nothing else: parameters, input and output schemas, a worked example, policy, and the `nextCall` for execute.

`variants` shows up when a capability is a **family**: one capability whose selector parameter picks the variant. Here `spawnKind` is `class` (the default), `blueprint` or `batch`, and `actors` is only read by the batch variant. More in [🧰 Tools Reference](Tools-Reference#folded-families).

### Browsing instead of searching

`describe` with fewer selectors walks the catalog one level per call:

| Request | Returns |
| --- | --- |
| `{ "operation": "describe" }` | The 40 domains, each with a capability count and a `nextCall` |
| `{ "operation": "describe", "domain": "actor" }` | That domain's families |
| `{ "operation": "describe", "domain": "actor", "family": "spawn" }` | The capabilities in one family |
| `{ "operation": "describe", "capability": "control_actor.spawn" }` | One exact contract |
| `{ "operation": "describe", "capability": "control_actor.spawn", "param": "actors" }` | One parameter's full schema |
| `{ "operation": "describe", "tool": "manage_asset" }` | One internal tool's action names, plus a `browse` call that searches inside it |
| `{ "operation": "describe", "tool": "manage_asset", "action": "create_noise_texture" }` | The contract an old name resolves to. Here that is the `texture.create_texture` family with `kind: "noise"`, and `migratedFrom` shows the old name. |

## execute

```json
{
  "operation": "execute",
  "capability": "control_actor.spawn",
  "params": {
    "classPath": "/Script/Engine.PointLight",
    "actorName": "KeyLight",
    "location": [0, 0, 300]
  }
}
```

The gateway checks four things before anything reaches the editor:

| Rule | Detail |
| --- | --- |
| ✅ **Only declared parameters** | An unknown name is refused with `UNDECLARED_PARAMETER`, the allowed list, and the closest matches. Casing matters. |
| ✅ **Types as described** | Use the shapes `describe` lists. `control_actor.spawn` takes `location` as `[x, y, z]`, for example. |
| ✅ **No control fields in `params`** | `action`, `subAction`, `operation` and `consent` are envelope fields, not parameters. |
| ✅ **One target** | `"capability": "control_actor.spawn"` is preferred. The older `"tool": "control_actor", "action": "spawn"` pair also works; sending both is fine only if they agree, otherwise the call gets `FORM_CONFLICT`. |

### What comes back

A successful reply has `success: true`, the payload in `data` (checked against the capability's output schema), and a **receipt**:

| Receipt field | Meaning |
| --- | --- |
| `status` | `success` or `error` |
| `capabilityId` | The capability that actually ran |
| `changes` | What the call changed: assets, actors, levels |
| `handles` | Typed references to what it created or touched, for follow-up calls |
| `warnings` | Things that worked but deserve a look |
| `timingMs` | How long the editor took |
| `catalogRevision` · `capabilityRevision` · `schemaRevision` | Which contract version validated the call |
| `correlationId` · `requestId` | For matching the call to log lines |
| `error` | On failure: `kind`, `code`, `message`, `retryable` |

Replies report what actually happened. A partial result is a failure (`DELETE_PARTIAL`, `PARTIAL_FAILURE`) that lists what did and didn't happen, rather than a quiet success.

### Consent

62 capabilities require a consent grant: all 29 destructive ones, plus 33 writes such as duplicating an asset. `describe` returns the exact grant:

**① `describe` returns it:**

```json
{
  "policy": { "requiredScope": "destructive", "consent": "explicit" },
  "consentGrant": { "capability": "control_actor.delete", "acknowledge": "explicit" }
}
```

**② `execute` sends it back as `consent`:**

```json
{
  "operation": "execute",
  "capability": "control_actor.delete",
  "params": { "actorName": "OldLight" },
  "consent": { "capability": "control_actor.delete", "acknowledge": "explicit" }
}
```

Without it, the call is refused with `CONSENT_REQUIRED`. A grant covers one call to one capability. It is never inferred from earlier calls or from running on localhost, and the plugin checks it itself whatever the client sends. More in [🔐 Security](Security#consent).

### Execution options

Optional controls go in a top-level `options` object, never inside `params`:

| Option | Effect |
| --- | --- |
| `idempotencyKey` | 1-128 characters. Repeating an execute with the same key and parameters returns the first receipt instead of running again, so retries are safe. |
| `expectedCatalogRevision` | Refuse with `STALE_STATE` if the catalog changed since you read it |
| `expectedRevisions` | `{ selection, level, assetRegistry, package }` counters from the `ue://state/revisions` resource. Refuse with `STALE_STATE` if any moved. |
| `timeoutMs` | Deadline for this call, 1 to 600,000 ms |

Anything else is refused with `UNSUPPORTED_OPTION`. Without `timeoutMs`, each capability gets a budget from its declared cost, from 15 seconds for quick reads to several minutes for long jobs. [⚙️ Configuration › Timeouts](Configuration#timeouts) has the details, including the 5-minute ceiling per call.

## configure

`configure` runs one `manage_tools` action. It changes which internal tools `execute` may use. The visible tool list never changes: it is always just `unreal`.

```json
{ "operation": "configure", "action": "disable_category", "params": { "category": "gameplay" } }
```

| Action | Params |
| --- | --- |
| `get_status` · `list_tools` · `list_categories` | none |
| `enable_tools` · `disable_tools` | `tools`: array of internal tool names |
| `enable_category` · `disable_category` | `category`: `core`, `world`, `gameplay`, `utility` or `all` |
| `reset` | none. Re-enables everything. |

All 23 tools start enabled. `inspect` and `manage_tools` can't be disabled, so the `core` category can't be switched off as a whole. A disabled tool's capabilities still show up in `search` with `availability.status: "disabled"`, and `execute` refuses them with `TOOL_DISABLED`. On the native route, turning off **Load All Tools on Start** starts with only the `core` tools enabled.

## When a call fails

Every failure carries `errorCode`, `message`, usually `suggestions`, and an executable `nextCall`. Validation errors add `pointer` (the offending field) and `allowedParameters`. A misspelled parameter, for example:

```json
{
  "success": false,
  "errorCode": "UNDECLARED_PARAMETER",
  "message": "Undeclared parameter 'colour' (allowed: actorClass, actorName, actors, blueprintPath, classPath, defaults, location, meshPath, report, rotation, scale, spawnKind) for control_actor.spawn. Call describe before execution.",
  "pointer": "/colour",
  "nextCall": { "operation": "describe", "tool": "control_actor", "action": "spawn", "param": "actors" }
}
```

| | Code | Meaning | What to do |
| :---: | --- | --- | --- |
| 🔤 | `UNKNOWN_CAPABILITY` · `UNKNOWN_TOOL` · `UNKNOWN_ACTION` | A name was guessed | `search` again |
| 🧾 | `UNDECLARED_PARAMETER` · `MISSING_REQUIRED_PARAMETER` · `MISSING_REQUIRED_ONEOF` · `INVALID_PARAMETER_VALUE` · `INVALID_PARAMETER_TYPE` | Parameters don't match the contract | Read `pointer` and `allowedParameters`, or `describe` again |
| ✋ | `CONSENT_REQUIRED` | The capability needs a consent grant | Send the grant from `describe` |
| 🔌 | `NOT_CONNECTED` | The editor isn't reachable | Start the editor; see [🩺 Troubleshooting](Troubleshooting) |
| 🚫 | `TOOL_DISABLED` | Switched off with `configure` | `configure` › `enable_tools` or `reset` |
| 🔐 | `SCOPE_NOT_GRANTED` · `PATH_NOT_PERMITTED` · `PROJECT_NOT_PERMITTED` · `COMMAND_BLOCKED` · `QUOTA_EXCEEDED` | Refused by the security policy | See [🔐 Security](Security#refusal-codes) |
| ⏳ | `STALE_STATE` | A revision pin in `options` no longer matches | Re-read, then retry |
| 📏 | `RESULT_TOO_LARGE` | The reply would exceed 100,000 characters (6,000,000 for images) | Narrow the request with filters or limits |
| ⚙️ | `UNSUPPORTED_OPTION` | Unknown key in `options` | Use only the four options above |
| 🪟 | `EDITOR_BLOCKED` | The editor's game thread stalled for over 15 s, usually a modal dialog | Dismiss the dialog in the editor |
| 🎮 | Handler codes: `ASSET_NOT_FOUND`, `MESH_NOT_FOUND`, `DELETE_PARTIAL`, … | The editor refused, or only partly did, the work | Read `message`; it names the cause |

## Old direct tool calls

Before 0.6, clients called `manage_asset`, `control_actor` and the rest directly. Such a call is no longer executed. It returns a receipt whose `nextCall` is the same request through the gateway:

```json
{
  "success": false,
  "errorCode": "DIRECT_TOOL_CALL_REMOVED",
  "tool": "manage_asset",
  "message": "Direct tool calls are removed. Call the 'unreal' gateway with operation 'execute' to run 'manage_asset.list'.",
  "nextCall": { "operation": "execute", "tool": "manage_asset", "action": "list", "params": { "path": "/Game" } }
}
```

More in [⬆️ Upgrading](Upgrading).

## Getting good results

| | Tip |
| :---: | --- |
| 🎯 | **Ask for outcomes, not tool calls.** "Add a red point light above the door and make it flicker" works better than naming capabilities; the assistant searches for each step itself. |
| 📁 | **Give real paths.** Assets live under `/Game/...` (not `/Content/...`), and classes look like `/Script/Engine.PointLight`. |
| 🔍 | **Ask it to check its work.** A screenshot (`control_editor.screenshot`), a property read (`inspect`), or `control_actor.audit_placement` for actors sunk into the floor or floating catch mistakes that a successful reply won't. |
| 📦 | **Batch big jobs.** Spawning hundreds of actors, or building a whole Blueprint event graph (`manage_blueprint.build_graph`), is one call rather than hundreds. |
| ↩️ | **Undo exists.** `control_editor.undo` and `redo` step through the editor's transaction history, like <kbd>Ctrl</kbd>+<kbd>Z</kbd>. |
| 🧭 | **If the model keeps inventing names**, tell it once: *"search first, then describe, then execute, and copy each nextCall."* The server's instructions say the same, but not every client passes them on. |

---

<div align="center">

[← 🔌 Connecting Clients](Connecting-Clients) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [🧰 Tools Reference →](Tools-Reference)

</div>
