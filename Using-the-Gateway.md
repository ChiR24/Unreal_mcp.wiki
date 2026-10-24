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

Your assistant drives all of this by itself; the tool description and the server's instructions tell it the order. This page is for understanding what it does, writing better prompts, debugging a failed call, or building your own client.

> [!NOTE]
> The replies on this page come from the **native HTTP** route, trimmed for length. The stdio route answers with the same fields and the same browsing; the few places the two still differ are listed in [Differences between the routes](#differences-between-the-routes).

**On this page** · [Workflow](#the-workflow) · [search](#search) · [describe](#describe) · [execute](#execute) · [Long calls](#long-calls) · [configure](#configure) · [Errors](#when-a-call-fails) · [Old direct calls](#old-direct-tool-calls) · [Route differences](#differences-between-the-routes) · [Tips](#getting-good-results)

## The workflow

```mermaid
sequenceDiagram
    autonumber
    participant M as AI model
    participant G as unreal tool
    participant E as Unreal Editor
    M->>G: search · "spawn actor"
    G-->>M: matching rows, each with a nextCall
    M->>G: describe · the row's nextCall
    G-->>M: the exact contract
    M->>G: execute · describe's nextCall + params
    G->>E: validated request
    E-->>G: result
    G-->>M: data + receipt
```

1. **search** with 2-4 words naming a verb and an object.
2. **describe** the row that fits, by sending that row's `nextCall` unchanged.
3. **execute** by sending describe's `nextCall` with `params` filled in, using only the parameter names describe listed.

> [!TIP]
> Search rows and errors carry a **`nextCall`**, a ready-to-send request for the next step. A model that follows `nextCall` rarely gets lost. Nothing is built from guessed names.

## search

```json
{ "operation": "search", "query": "spawn actor", "limit": 2 }
```

<details open>
<summary><b>Reply</b></summary>

```json
{
  "success": true,
  "operation": "search",
  "catalogRevision": "d3eeec75edd32187",
  "filters": {},
  "results": [
    {
      "capability": "control_actor.spawn",
      "parentTool": "control_actor",
      "action": "spawn",
      "domain": "actor",
      "family": "spawn",
      "summary": "Place actors in the level, or in the running game during Play (gone when Play stops), chosen by spawnKind; ...",
      "effect": "write",
      "availability": { "status": "available", "reasons": [], "requiredPlugins": [], "editorStates": ["edit", "pie", "simulate"] },
      "policy": { "requiredScope": "write", "consent": "none", "dataAccess": "project-write" },
      "outputs": ["success", "message", "details", "name", "undo", "groundZ", "..."],
      "runnable": true,
      "nextCall": { "operation": "describe", "capability": "control_actor.spawn" },
      "signature": {
        "required": {},
        "oneOf": ["classPath", "actorClass", "meshPath", "blueprintPath", "actors"],
        "selector": { "name": "spawnKind", "values": ["class", "blueprint", "batch"], "default": "class" },
        "example": { "classPath": "/Script/Engine.PointLight", "actorName": "MyLight", "location": [0, 0, 100], "spawnKind": "class" }
      },
      "executeCall": { "operation": "execute", "tool": "control_actor", "action": "spawn", "capability": "control_actor.spawn", "params": {} }
    },
    {
      "capability": "sequence.edit_sequence_bindings",
      "parentTool": "manage_sequence",
      "effect": "write",
      "summary": "Bind actors to a Level Sequence at path, chosen by edit; ...",
      "nextCall": { "operation": "describe", "capability": "sequence.edit_sequence_bindings" }
    }
  ],
  "total": 145,
  "offset": 0,
  "limit": 2,
  "maxBytes": 24576,
  "hasMore": true,
  "truncationReason": "limit",
  "nextCursor": "c:2"
}
```

</details>

Each row names the capability and the `parentTool` and `action` that run it, whether it reads, writes or destroys (`effect`), whether it can run right now (`runnable`, with `availability` saying why not and which plugins and editor states it needs), its `policy` (scope and consent), the fields its reply carries (`outputs`) and a one-line summary. A clear first hit that needs no consent also carries `signature` and `executeCall`: fill `params` from the signature and send `executeCall` to skip `describe`. `total` counts every match; `hasMore` and `nextCursor` page through them.

| Field | Use |
| --- | --- |
| `query` | 2-4 plain words: `spawn actor`, `add variable blueprint`, `save level`, `set light intensity`. Full sentences and filler words rank worse. |
| `domain` · `family` · `tool` · `action` · `capability` | Narrow to one area, for example `"domain": "widget"` or `"tool": "manage_sequence"`, or to one capability. The reply echoes them as `filters`. |
| `effect` | `read`, `write` or `destructive`. `"effect": "read"` is handy for "look, don't touch". |
| `limit` · `offset` · `cursor` | Paging. `limit` defaults to 12 and caps at 25 (a value outside that is clamped, and `coercions` says so); pass `nextCursor` back as `cursor` to continue. |
| `maxBytes` | Byte ceiling for the reply (512 to 262,144). Rows drop from the end until it fits, and `truncationReason` says `byte-budget`; when not even one row fits, `budgetExceeded` says so. |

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
  "scope": "capability",
  "capability": "control_actor.spawn",
  "parentTool": "control_actor",
  "action": "spawn",
  "summary": "Place actors in the level, or in the running game during Play (gone when Play stops), chosen by spawnKind; ...",
  "parameters": [
    { "name": "classPath", "type": "string", "required": false, "description": "Unreal class path (e.g. /Script/Engine.PointLight) for the actor to spawn.", "variants": ["class"] },
    { "name": "blueprintPath", "type": "string", "required": false, "description": "Canonical /Game Blueprint asset path to spawn from.", "variants": ["blueprint"] },
    { "name": "actors", "type": "array", "required": false, "description": "Actors to spawn, 1-500. ...", "variants": ["batch"] }
  ],
  "inputSchema": { "...": "JSON Schema of exactly these parameters" },
  "outputSchema": { "...": "what a successful reply contains" },
  "examples": [ { "title": "...", "input": { "...": "..." }, "output": { "...": "..." } } ],
  "policy": { "requiredScope": "write", "consent": "none", "dataAccess": "project-write" },
  "availability": { "status": "available", "reasons": [], "requiredPlugins": [], "editorStates": ["edit", "pie", "simulate"] },
  "whenToUse": ["..."],
  "whenNotToUse": ["..."],
  "nextCall": { "operation": "execute", "tool": "control_actor", "action": "spawn", "capability": "control_actor.spawn", "params": {} }
}
```

</details>

The reply is the whole contract for that one capability and nothing else: parameters, input and output schemas, a worked example, policy, availability, when to use it or not, and the `nextCall` to execute it with `params` filled in. `availability.editorStates` says where it runs: `edit` is the level editor, `pie` and `simulate` a running game.

`variants` shows up when a capability is a **family**: one capability whose selector parameter picks the variant. Here `spawnKind` is `class` (the default), `blueprint` or `batch`, and `actors` is only read by the batch variant. More in [🧰 Tools Reference](Tools-Reference#folded-families).

### Browsing instead of searching

`describe` with fewer selectors walks the catalog:

| Request | Returns |
| --- | --- |
| `{ "operation": "describe" }` | The 40 domains, each with its capability and family counts and a `nextCall` |
| `{ "operation": "describe", "domain": "actor" }` | That domain's families |
| `{ "operation": "describe", "domain": "actor", "family": "spawn" }` | The capabilities in that family, each with a `nextCall` to its contract. `domain` can be left out. |
| `{ "operation": "describe", "tool": "control_actor" }` | That tool's action names (all of them unless `limit` is set), a `drillDown` call and a `browse` call: a search filtered to the tool |
| `{ "operation": "describe", "capability": "control_actor.spawn" }` | One exact contract; `tool` + `action` work too |
| `{ "operation": "describe", "capability": "control_actor.spawn", "param": "actors" }` | One parameter's full schema, plus the consent grant when the capability needs one |
| `{ "operation": "describe", "tool": "manage_asset", "action": "create_noise_texture" }` | The contract an old name resolves to: the `texture.create_texture` family, with `migratedFrom` naming the old pair. Executing the old name fills in `kind: "noise"` for you. |

A listing shows 50 rows unless `limit` is set, and `offset` pages through it.

## execute

```json
{
  "operation": "execute",
  "tool": "control_actor",
  "action": "spawn",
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
| ✅ **Only declared parameters** | An unknown name is refused with `UNDECLARED_PARAMETER` and the list of allowed names. Casing matters. |
| ✅ **Types as described** | Use the shapes `describe` lists. `control_actor.spawn` takes `location` as `[x, y, z]`, for example. |
| ✅ **No control fields in `params`** | `action`, `subAction`, `operation` and `consent` are envelope fields, not parameters. |
| ✅ **Name the target as describe did** | By `capability`, or `tool` + `action`, exactly as describe's `nextCall` gives them. That `nextCall` carries both; sending both is fine when they agree, otherwise the call gets `FORM_CONFLICT`. |

### What comes back

A successful reply has `success: true`, the payload in `data` (checked against the capability's output schema), and a **receipt** that says what the call did. Each receipt field appears only when it has something in it:

| Receipt field | Meaning |
| --- | --- |
| `changes` | What the call changed, named once each: assets, actors, levels |
| `handles` | Typed references to what it created or touched, for follow-up calls |
| `warnings` | Things that worked but deserve a look |
| `nextCalls` | Calls worth making next, ready to send |
| `task` | A call that is still running: its `taskId` and `state` ([Long calls](#long-calls)) |
| `error` | On failure: what kind of error it was, beyond the reply's own `errorCode` and `message` |

Replies leave out bookkeeping that only logs use (revision hashes, correlation ids, timings) and anything that repeats another field. When a call named its target differently, an alias or an old action name, the reply also names the `capability`, `tool` and `action` that ran.

Replies report what actually happened. A partial result is a failure (`DELETE_PARTIAL`, `PARTIAL_FAILURE`) that lists what did and didn't happen, rather than a quiet success.

### Consent

64 capabilities require a consent grant: all 31 destructive ones, plus 33 writes such as duplicating an asset. `describe` returns the exact grant, here from `{ "operation": "describe", "tool": "control_actor", "action": "delete", "param": "actorName" }`:

```json
{
  "consentGrant": {
    "capability": "control_actor.delete",
    "acknowledge": "explicit",
    "nonce": "62A12661-4F6A-1C97-339E-69921EE9E2A7"
  }
}
```

Send it back, unchanged, as a top-level `consent` field next to `params`:

```json
{
  "operation": "execute",
  "tool": "control_actor",
  "action": "delete",
  "params": { "actorName": "OldLight" },
  "consent": { "capability": "control_actor.delete", "acknowledge": "explicit", "nonce": "62A12661-4F6A-1C97-339E-69921EE9E2A7" }
}
```

- Without a grant, the call is refused with `CONSENT_REQUIRED`.
- The `nonce` makes a grant single-use: sending it a second time is refused with `CONSENT_REUSED`, so run `describe` again for the next call. The stdio route issues grants without a nonce.
- A grant is never inferred from earlier calls or from running on localhost, and the plugin checks it itself whatever the client sends. More in [🔐 Security](Security#consent).

### Execution options

Optional controls go in a top-level `options` object, never inside `params`:

| Option | Effect |
| --- | --- |
| `idempotencyKey` | 1-128 characters. Repeating an execute with the same key and parameters returns the first receipt instead of running again, so retries are safe. |
| `expectedCatalogRevision` | Refuse with `STALE_STATE` if the catalog changed since you read it |
| `expectedRevisions` | `{ selection, level, assetRegistry, package }` counters, as the `ue://state/revisions` resource reports them. Refuse with `STALE_STATE` if any moved. |
| `timeoutMs` | Deadline for this call, 1 to 600,000 ms |

Anything else is refused with `UNSUPPORTED_OPTION`. Without `timeoutMs`, each capability gets a budget from its declared cost. [⚙️ Configuration › Timeouts](Configuration#timeouts) has the details, including the 5-minute ceiling per call.

## Long calls

Clients commonly give up on a tool call after 30 seconds, while a lighting build, an import or a render can take minutes. So a call that is still open after **27 seconds** answers anyway, with a success receipt whose `task` is still running:

```json
{ "success": true, "receipt": { "task": { "taskId": "num:12", "state": "running" } } }
```

- **The work goes on.** The answer doesn't stop it, and its message says not to send the call again. On the native route `state` is `queued` when the editor hasn't started the call yet, and `progress` (0 to 1) shows how far a call that reports progress has got.
- **Read the result later** with `get_task_result`, through `configure`, once the editor is done:

```json
{ "operation": "configure", "action": "get_task_result", "params": { "taskId": "num:12" } }
```

```json
{ "success": true, "taskId": "num:12", "state": "done", "outcome": { "success": true, "message": "Render finished" } }
```

- `outcome` is the reply the call would have given. The last 32 such calls are kept, per server (stdio) or per editor session (native); an unknown id answers `TASK_NOT_FOUND`.
- A call sent with an `idempotencyKey` can also be sent again with the same key once it is done: it answers with the real result instead of running twice.
- On the stdio route, a call that sets `options.timeoutMs` waits for its own deadline instead of answering at 27 seconds.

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
| `get_task_result` | `taskId` from a call that answered "still running" ([Long calls](#long-calls)) |

All 23 tools start enabled. `inspect` and `manage_tools` can't be disabled, so the `core` category can't be switched off as a whole. A disabled tool's capabilities still show up in `search`, with `runnable: false` and a `nextCall` that turns the tool back on (`configure` `enable_tools`, which also re-enables its category). Until then `execute` refuses them with `TOOL_DISABLED` and the same `nextCall`. On the native route, turning off **Load All Tools on Start** starts with only the `core` tools enabled.

## When a call fails

Every failure carries `errorCode`, `message` and an executable `nextCall`; validation errors add `pointer`, naming the offending field, the declared `allowedParameters` and the closest `suggestions`. A misspelled parameter, for example (nothing reaches the editor):

```json
{ "operation": "execute", "tool": "control_actor", "action": "spawn", "params": { "classPath": "/Script/Engine.StaticMeshActor", "locaton": [0, 0, 0] } }
```

```json
{
  "success": false,
  "errorCode": "UNDECLARED_PARAMETER",
  "message": "Undeclared parameter 'locaton' (allowed: actorClass, actorName, actors, blueprintPath, classPath, defaults, folder, location, meshPath, report, rotation, scale, spawnKind, tags) for control_actor.spawn. Call describe before execution.",
  "pointer": "/locaton",
  "suggestions": ["location", "rotation", "actors"],
  "allowedParameters": ["actorClass", "actorName", "actors", "blueprintPath", "classPath", "defaults", "folder", "location", "meshPath", "report", "rotation", "scale", "spawnKind", "tags"],
  "nextCall": { "operation": "describe", "tool": "control_actor", "action": "spawn", "param": "location" }
}
```

| | Code | Meaning | What to do |
| :---: | --- | --- | --- |
| 🔤 | `UNKNOWN_TOOL` · `UNKNOWN_ACTION` · `UNKNOWN_CAPABILITY` | A name was guessed | `search` again |
| 🧾 | `UNDECLARED_PARAMETER` · `MISSING_REQUIRED_PARAMETER` · `MISSING_REQUIRED_ONEOF` · `INVALID_PARAMETER_VALUE` · `INVALID_PARAMETER_TYPE` | Parameters don't match the contract | Read `pointer` and `suggestions`, or send the `nextCall` |
| ✋ | `CONSENT_REQUIRED` · `CONSENT_REUSED` | The capability needs a (fresh) consent grant | `describe` for a grant, send it once |
| 🔌 | `NOT_CONNECTED` | The editor isn't reachable | Start the editor; see [🩺 Troubleshooting](Troubleshooting) |
| 🚫 | `TOOL_DISABLED` | Switched off with `configure` | Send the `nextCall` (`configure` › `enable_tools`), or `reset` |
| 🔐 | `SCOPE_NOT_GRANTED` · `PATH_NOT_PERMITTED` · `PROJECT_NOT_PERMITTED` · `COMMAND_BLOCKED` · `QUOTA_EXCEEDED` | Refused by the security policy | See [🔐 Security](Security#refusal-codes) |
| ⏳ | `STALE_STATE` | A revision pin in `options` no longer matches | Re-read, then retry |
| 📏 | `RESULT_TOO_LARGE` | The reply would exceed 100,000 characters (6,000,000 for images) | Narrow the request with filters or limits |
| ⚙️ | `UNSUPPORTED_OPTION` | Unknown key in `options` | Use only the four options above |
| 🪟 | `EDITOR_BLOCKED` | The editor's game thread stalled for over 15 s, usually a modal dialog | Dismiss the dialog in the editor |
| 🕒 | `TASK_NOT_FOUND` | `get_task_result` was given an id the server no longer keeps | Read the editor's state instead (`inspect`, `get_summary`) |
| 🎮 | Handler codes: `ASSET_NOT_FOUND`, `MESH_NOT_FOUND`, `DELETE_PARTIAL`, … | The editor refused, or only partly did, the work | Read `message`; it names the cause |

## Old direct tool calls

Before 0.6, clients called `manage_asset`, `control_actor` and the rest directly. Such a call is no longer executed, on either route. It returns a receipt whose `nextCall` is the same request through the gateway:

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

## Differences between the routes

Both routes serve the same catalog, take the same input schema and answer `search`, `describe` and every guided error with the same fields, so following `nextCall` works the same on both. What still differs is deliberate:

| | 🌐 Native HTTP | 🧩 stdio |
| --- | --- | --- |
| **Consent grant** | Includes a single-use `nonce`; sending the same grant again is refused with `CONSENT_REUSED` | `capability` + `acknowledge`; a grant that carries a `nonce` is refused with `INVALID_CONSENT` |
| **Typed error of a refused call** | `typedError` | `receipt.error` |
| **Search ranking** | Its own rule weights | A BM25 scorer, so one query can order and match capabilities differently |
| **`maxBytes`** | Counts the result rows | Counts the whole reply |
| **Protocol versions** | The three current versions | Also two 2024 versions ([details](Resources-and-Prompts#protocol-versions)) |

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
