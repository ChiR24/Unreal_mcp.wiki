<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/gateway-night.webp"><source type="video/mp4" srcset="assets/pages/gateway-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/gateway-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/gateway-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/gateway-day.avif"><source type="image/avif" srcset="assets/pages/gateway-day.avif"><img src="assets/pages/gateway-day.webp" alt="ONE TOOL. The red wire runs through three stops, SEARCH, DESCRIBE and EXECUTE, and then into the full stop." width="100%"></picture></p>

A local client sees one tool, **`unreal`**, for the editor capabilities. Remote access also lists `unreal_look`. Read this page to know what it does, to write better requests, to find out why a call failed, or to build a client of your own.

<p><a href="#search"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/gateway-1-night.avif"><img src="assets/streets/gateway-1-day.avif" alt="Search" width="25%" align="top"></picture></a><a href="#describe"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/gateway-2-night.avif"><img src="assets/streets/gateway-2-day.avif" alt="Describe" width="25%" align="top"></picture></a><a href="#execute"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/gateway-3-night.avif"><img src="assets/streets/gateway-3-day.avif" alt="Execute" width="25%" align="top"></picture></a><a href="#when-a-call-fails"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/gateway-4-night.avif"><img src="assets/streets/gateway-4-day.avif" alt="Errors: when a call fails" width="25%" align="top"></picture></a></p>

**On this page** · [Workflow](#the-workflow) · [search](#search) · [describe](#describe) · [execute](#execute) · [Say what should be true](#say-what-should-be-true) · [Consent](#consent) · [Options](#execution-options) · [Long calls](#long-calls) · [configure](#configure) · [Errors](#when-a-call-fails) · [Old direct calls](#old-direct-tool-calls) · [Tips](#getting-good-results)

## The workflow

| | The model sends | The tool answers |
| :---: | --- | --- |
| **1** | **`search`**, with 2 to 4 words that name a verb and an object: `spawn actor` | Matching capabilities with a summary and a `nextCall`. A confident first hit can include the full summary |
| **2** | **`describe`**: the `nextCall` of the row that fits, unchanged | The exact contract of that one capability, and the `nextCall` to run it |
| **3** | **`execute`**: that `nextCall`, with `params` filled in from the names `describe` listed | The request is checked, runs in the editor, and comes back as data with a receipt of what it changed |

Use [**`configure`**](#configure) to inspect and switch internal tools. Through [remote access](Remote-Access), `unreal_look` allows discovery and execution of actions classified as `read`, not `configure`.

> [!TIP]
> Search rows, describe replies and most refusals carry a **`nextCall`**, a ready-to-send request for the next step. A model that follows `nextCall` rarely gets lost. Nothing is built from guessed names.

The trimmed examples show the replies of 0.6.1-beta-d. Results, counts and ordering vary by project and ranking mode. Use the values returned by your editor, not the example IDs or nonces.

## search

```json
{ "operation": "search", "query": "spawn actor", "limit": 1 }
```

<details open>
<summary><b>Reply</b> (trimmed)</summary>

```json
{
  "success": true,
  "catalogRevision": "5c24d53f17cff2c1",
  "results": [
    {
      "capability": "control_actor.spawn",
      "summary": "Place actors in the level, or in the running game ...",
      "effect": "write",
      "nextCall": { "operation": "describe", "capability": "control_actor.spawn" },
      "signature": {
        "required": {},
        "oneOf": ["classPath", "actorClass", "meshPath", "blueprintPath", "actors"],
        "selector": { "name": "spawnKind", "values": ["class", "blueprint", "batch"], "default": "class" },
        "example": {
          "classPath": "/Script/Engine.PointLight", "actorName": "MyLight",
          "location": [0, 0, 100], "spawnKind": "class"
        }
      },
      "executeCall": {
        "operation": "execute", "tool": "control_actor", "action": "spawn",
        "capability": "control_actor.spawn", "params": {}
      }
    }
  ],
  "limit": 1,
  "hasMore": true,
  "truncationReason": "limit",
  "nextCursor": "c:1"
}
```

</details>

A row names the capability, says in a line what it does and gives its `effect` and `nextCall`. When your words name one member of a [family](Tools-Reference#folded-families), its `nextCall` describes that member. If it cannot run here, `runnable: false` and `availability` explain why. Use `describe` for the output fields. The `policy` block appears for base consent; a parameter can still require a grant when that block is absent.

A clear first hit with no base consent can include `signature` and `executeCall` if they fit the budget. `total`, `hasMore` and `nextCursor` describe paging. `planners` can suggest a larger job. `ranking` distinguishes word matching (`lexical`) from hybrid ranking. An unfiltered first page can also list matching saved `recipes` if the caller may read this project.

When nothing clearly answers the request, the reply opens with `noClearMatch`: the rows are only the nearest. Take one if its summary does the job, or ask in other words. What was asked in vain is kept in the project, and `system_control list_capability_gaps` lists it.

| Field | Use |
| --- | --- |
| `query` | Try 2–4 plain words such as `spawn actor`, `add variable blueprint`, `save level` or `set light intensity`. `corrected` lists spelling changes when the server makes them. |
| `goal` | The user's wider task. `forGoal` can suggest capabilities that handle more of it in one operation. |
| `intent` | One of 12 verbs a request can be, such as `world.compile`, `verify.prove` or `patch.apply`. The first page of a search groups its matches by them (`intents`). |
| `domain` `family` `tool` `action` `capability` | Narrow to one area, for example `"domain": "widget"` or `"tool": "manage_sequence"`, or to one capability. The reply echoes them as `filters`. |
| `effect` | `read`, `write` or `destructive`. This is the action's classification, not a guarantee that no transient state changes. Check its parameters and policy. |
| `limit` `offset` `cursor` | Paging. `limit` defaults to 12 and caps at 25 (a value outside that is clamped, and `coercions` says so); pass `nextCursor` back as `cursor` to continue. |
| `maxBytes` | Character budget for the serialized rows, not a byte limit on the entire reply (default 24,576; range 512–262,144). The wire reason is still `byte-budget`. If no row fits, `budgetExceeded` is true and there is no `nextCursor`; increase the budget. |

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
  "scope": "capability",
  "capability": "control_actor.spawn",
  "parentTool": "control_actor",
  "action": "spawn",
  "summary": "Place actors in the level, or in the running game ...",
  "parameters": [
    {
      "name": "classPath", "type": "string", "required": false, "variants": ["class"],
      "description": "Unreal class path (e.g. /Script/Engine.PointLight) for the actor to spawn."
    },
    {
      "name": "blueprintPath", "type": "string", "required": false, "variants": ["blueprint"],
      "description": "Canonical /Game Blueprint asset path to spawn from."
    },
    {
      "name": "actors", "type": "array", "required": false, "variants": ["batch"],
      "description": "Actors to spawn, 1-500. ..."
    }
  ],
  "inputSchema": { "...": "JSON Schema of exactly these parameters" },
  "outputSchema": { "...": "what a successful reply contains" },
  "examples": [ { "input": { "...": "..." }, "output": { "...": "..." } } ],
  "policy": { "requiredScope": "write", "consent": "none", "dataAccess": "project-write" },
  "availability": {
    "status": "available", "reasons": [], "requiredPlugins": [],
    "editorStates": ["edit", "pie", "simulate"]
  },
  "whenToUse": ["..."],
  "whenNotToUse": ["..."],
  "nextCall": {
    "operation": "execute", "tool": "control_actor", "action": "spawn",
    "capability": "control_actor.spawn", "params": {}
  }
}
```

</details>

The reply is the whole contract for that one capability and nothing else: parameters, input and output schemas (the output schema is left out where a capability returns only the stock `success`, `message` and `details`), a worked example, policy, availability, when to use it or not, and the `nextCall` to execute it with `params` filled in. `availability.editorStates` says where it runs: `edit` is the level editor, `pie` and `simulate` a running game.

`variants` shows up when a capability is a **family**: one capability whose selector parameter picks the variant. Here `spawnKind` is `class` (the default), `blueprint` or `batch`, and `actors` is only read by the batch variant. More in [Tools Reference](Tools-Reference#folded-families).

A family with many members answers with an index instead of one long contract: what every member takes, then a row for each `member` with the `nextCall` that describes it. `wholeFamily` is the call for everything at once.

### Browsing instead of searching

`describe` with fewer selectors walks the catalog:

| Request | Returns |
| --- | --- |
| `{ "operation": "describe" }` | The 12 intents, then the 44 domains, each with its counts and a `nextCall` |
| `{ "operation": "describe", "intent": "verify.prove" }` | The capabilities of that intent, with a count per domain |
| `{ "operation": "describe", "domain": "actor" }` | That domain's families |
| `{ "operation": "describe", "domain": "actor", "family": "spawn" }` | The capabilities in that family, each with a `nextCall` to its contract. `domain` can be left out when the family's name is used by one domain only; 16 names are shared (`lifecycle` is one), and without `domain` the first domain in name order answers. |
| `{ "operation": "describe", "tool": "control_actor" }` | That tool's action names (all of them unless `limit` is set), a `drillDown` call and a `browse` call: a search filtered to the tool |
| `{ "operation": "describe", "capability": "control_actor.spawn" }` | One exact contract; `tool` + `action` work too |
| `{ "operation": "describe", "capability": "control_actor.spawn", "param": "actors" }` | One parameter's full schema, plus the consent grant when the capability needs one |
| `{ "operation": "describe", "tool": "manage_asset", "action": "create_noise_texture" }` | That member of the `texture.create_texture` family alone: its parameters, what it needs and an example. `member` names the others and the call for the whole family. Executing the old name fills in `kind: "noise"` for you. |
| `{ "operation": "describe", "capability": "control_actor.spawn", "grammar": "gbnf" }` | A grammar of that capability's execute call, for a local model (llama.cpp, XGrammar; `json-schema` for Outlines or vLLM). A model held to it cannot name an undeclared parameter or send a value of the wrong type. |

Browse listings default to 50 rows. A tool summary lists its actions without that limit unless you request a page. Use `offset` for the next page.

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
| **Only declared parameters** | An unknown name is refused with `UNDECLARED_PARAMETER` and the list of allowed names. Only a close neighbour of a declared one, such as `mesh` for `meshPath`, is taken. |
| **Types as described** | Use the shapes `describe` lists. `control_actor.spawn` takes `location` as `[x, y, z]`, for example. |
| **No control fields in `params`** | `subAction`, an `action` other than the one being run, and the `options` keys (`idempotencyKey`, `timeoutMs`, `expect` and the rest) are refused inside `params`. `consent` goes beside `params`, never in it. (`operation` is a real parameter of a few capabilities, such as `material.add_material_node`.) |
| **Name the target as describe did** | By `capability`, or `tool` + `action`, exactly as describe's `nextCall` gives them. That `nextCall` carries both; sending both is fine when they agree, otherwise the call gets `FORM_CONFLICT`. |

### What comes back

A successful reply has `success: true`, the payload in `data` (checked against the capability's output schema), and a **receipt** that says what the call did.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/receipt-night.avif"><source type="image/avif" srcset="assets/pages/receipt-day.avif"><img src="assets/pages/receipt-day.webp" alt="A red box marked EXECUTE, it runs, prints a receipt. control_actor.spawn: ok. Changes: KeyLight. Handles: 1. Verified: true." width="620"></picture></p>

Each receipt field appears only when it has something in it:

| Receipt field | Meaning |
| --- | --- |
| `changes` | What the call changed, named once each: assets, actors, levels |
| `handles` | Typed references to what it created or touched, where the rest of the reply doesn't name it already |
| `warnings` | Things that worked but deserve a look |
| `task` | A call that is still running: its `taskId` and `state` ([Long calls](#long-calls)) |
| `verified` | A write whose reply reads back what it wrote: `true` when every field matches what was sent, `false` with `mismatches` |
| `playTest` | The expectations of this call, kept as a test of the running game ([Say what should be true](#say-what-should-be-true)) |
| `typedError` | On failure, beside the reply's own `errorCode` and `message`: the error's `kind` (validation, option, range, capability, dispatch, execution, authorization, consent, quota and more) and what goes with it, such as `pointer`, `option`, `supported` or `retryable` |

Replies leave out bookkeeping that only logs use (revision hashes, correlation ids, timings) and anything that repeats another field. When a call named its target differently, an alias or an old action name, the reply also names the `capabilityId`, `tool` and `action` that ran.

`undo`, in the payload of a write, says whether `control_editor.undo` takes the call back, and why not when it doesn't: `NO_UNDO_STEP` for a new asset, for example. One undo takes back everything that call did.

Replies report what actually happened. A partial result is a failure (`DELETE_PARTIAL`, `PARTIAL_FAILURE`) that lists what did and didn't happen, rather than a quiet success.

### Say what should be true

`options.expect` lists up to 16 statements to judge once the call is done, in plain terms:

```json
{
  "operation": "execute",
  "tool": "control_actor",
  "action": "spawn",
  "params": { "meshPath": "/Game/Props/SM_Lamp", "actorName": "Lamp", "location": [0, 0, 80] },
  "options": { "expect": ["Lamp on Table", "Lamp.location.z in 60..100", "noWarnings"] }
}
```

The reply's `expectations` gives each one's verdict (`ok`, `failed`, `unknown`, or `deferred` to a play test) with what was found and, for a failure, the call that fixes it when one is known. A failed expectation leaves the call a success: nothing is undone.

- **Relations:** `A on B`, `A inside B`, `A nextTo B`, `A against B`, `A facing B`, `A near B within 50`
- **Values:** `Cube.location.z in 0..10`, `Lamp.LightComponent.Intensity > 1000`
- **States:** `A exists`, `A hidden`, `/Game/BP_Door compiles`, `logged "Ready"`, `noWarnings`
- Combine them with `not`, `and`, `or` and parentheses.

When every expectation of a change holds, it is kept as a **play test** of the level: `control_editor run_play_tests` runs it in the running game, and Unreal's own Automation window lists it. `options.generateTest: false` keeps none. `options.require` takes the same statements and must hold *before* the call: when one doesn't, nothing runs (`PRECONDITION_FAILED`).

### Consent

66 capabilities need consent in each call (43 destructive ones and 23 writes), and 13 more only when a [parameter](Security#consent) makes the call risky. Copy `capability`, `acknowledge` and `nonce` from `consentGrant`; `onlyWith`, if present, explains the triggers. For example, describe `{ "operation": "describe", "tool": "control_actor", "action": "delete", "param": "actorName" }` to get a fresh grant:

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
  "consent": {
    "capability": "control_actor.delete",
    "acknowledge": "explicit",
    "nonce": "62A12661-4F6A-1C97-339E-69921EE9E2A7"
  }
}
```

- Without a grant, the call is refused with `CONSENT_REQUIRED`. (A client on the `2026-07-28` revision that declared `elicitation` is asked with a yes/no form instead, and your yes runs the call once.)
- The `nonce` makes a grant single-use: sending it a second time is refused with `CONSENT_REUSED`, so run `describe` again for the next call.
- A grant is never inferred from earlier calls or from running on localhost, and the plugin checks it itself whatever the client sends. More in [Security](Security#consent).

### Execution options

Optional controls go in a top-level `options` object, never inside `params`:

| Option | Effect |
| --- | --- |
| `idempotencyKey` | 1–128 characters. A matching completed request can replay its receipt for the same caller while the editor retains the entry. The ledger does not survive an editor restart. |
| `expectedCatalogRevision` | Refuse with `STALE_STATE` if the catalog changed since you read it |
| `expectedRevisions` | `{ selection, level, assetRegistry, package }` counters, as the `ue://state/revisions` resource reports them. Refuse with `STALE_STATE` if any moved. |
| `timeoutMs` | Accepted (1 to 600,000 ms) but not applied yet: a call runs under the server's own limits |
| `pageCursor` | Continues a long list. A list over about 5,000 characters comes in pages by itself: the reply carries `page` (`offset`, `returned`, `total`) with a `nextCall` that reads the next one. Nothing runs again. To filter, sort, group or count all rows at once, send `page.queryCall` (`system_control query_result`) instead. |
| `expect` `require` `generateTest` | [Say what should be true](#say-what-should-be-true) |
| `aggregate` | Count a long list instead of reading it: `{ "groupBy": "class" }` answers how many of each, with a few by name |
| `select` `omit` | Keep or drop fields of the reply, by dotted path (`actors.label`) |
| `maxReplyChars` | Keep the reply under this many characters (1,000 to 100,000), for a model with a small context. Details go first, then long lists come in pages; `cuts` names each step. |
| `verify` | `false` skips comparing a write's read-back with what was sent |
| `afterPlay` | `true` lets an edit wait while somebody plays in the editor, and runs it the moment Play has ended. It is answered at once with a [task](#long-calls) |

Anything else is refused with `UNSUPPORTED_OPTION`. [Configuration › Timeouts](Configuration#timeouts) has the limits a call runs under.

## Long calls

Clients commonly give up on a tool call after 30 seconds, while a lighting build, an import or a render can take minutes. So a call that is still open after **27 seconds** answers anyway, with a success receipt whose `task` is still running:

```json
{ "success": true, "receipt": { "task": { "taskId": "8F0C2B7E4D1A4C3B9E6F0A1B2C3D4E5F", "state": "running" } } }
```

- **The work goes on.** The answer doesn't stop it, and its message says not to send the call again. `state` is `queued` when the editor hasn't started the call yet, and `progress` (0 to 1) shows how far a call that reports progress has got.
- **Read the result later** with `manage_tools` `get_task_result`, through `execute`. With `waitSeconds` (up to 25) it answers the moment the call ends:

```json
{
  "operation": "execute",
  "tool": "manage_tools",
  "action": "get_task_result",
  "params": { "taskId": "8F0C2B7E4D1A4C3B9E6F0A1B2C3D4E5F", "waitSeconds": 25 }
}
```

```json
{
  "success": true,
  "taskId": "8F0C2B7E4D1A4C3B9E6F0A1B2C3D4E5F",
  "state": "done",
  "outcome": { "success": true, "message": "Render finished" }
}
```

- `outcome` is the reply the call would have given. The store normally keeps up to 32 tasks per caller on disk (`Saved/MCP/Tasks`), without evicting a working task to meet that limit. After a restart, retained completed tasks can still return results; interrupted tasks report the loss. An unknown id answers `TASK_NOT_FOUND`.
- **Stop it** with `manage_tools` `cancel_task`. A queued call never runs; a package, a cook, a lighting, HLOD or UBT build is stopped; a step that cannot be interrupted is said to run to its end.
- **MCP task clients** can request a task handle. Use `tasks/get` for its status and `tasks/cancel` to request cancellation. In a `2025-11-25` session, use `tasks/result` to read the completed result.
- For a keyed call, the same caller can recover a completed result by replaying the same request while the editor still holds the key. After a restart or eviction, check what changed before sending another write.

## configure

Use `configure` for the internal tool manager and `execute` for task results and cancellation. Enabling a group does not change the MCP tool listing: local clients see `unreal`, remote apps also see `unreal_look`.

```json
{ "operation": "configure", "action": "disable_category", "params": { "category": "gameplay" } }
```

| Action | Params |
| --- | --- |
| `get_status` `list_tools` `list_categories` | none |
| `enable_tools` `disable_tools` | `tools`: array of internal tool names |
| `enable_category` `disable_category` | `category`: `core`, `world`, `gameplay`, `utility` or `all` |
| `reset` | none. Returns every tool and category to the state the server started with: all 23 on when **Load All Tools on Start** is on, the core ones alone when it is off. |

All 23 tools start enabled. `inspect` and `manage_tools` can't be disabled, so the `core` category can't be switched off as a whole. A disabled tool's capabilities still show up in `search`, with `runnable: false` and a `nextCall` that turns the tool back on (`configure` `enable_tools`, which also re-enables its category). Until then `execute` refuses them with `TOOL_DISABLED` and the same `nextCall`. Turning off **Load All Tools on Start** starts with only the `core` tools enabled.

## When a call fails

Every failure carries `errorCode` and `message`. Where the gateway can name the next step (a guessed name, a refused parameter, a missing consent grant, a disabled tool) it adds an executable `nextCall`, and a failure inside the editor usually carries its code and message alone. Validation errors add `pointer`, naming the offending field, the declared `allowedParameters` and the closest `suggestions`. A misspelled parameter, for example (nothing reaches the editor):

```json
{
  "operation": "execute",
  "tool": "control_actor",
  "action": "spawn",
  "params": { "classPath": "/Script/Engine.StaticMeshActor", "locaton": [0, 0, 0] }
}
```

```json
{
  "success": false,
  "errorCode": "UNDECLARED_PARAMETER",
  "message": "Undeclared parameter 'locaton' (allowed: actorClass, actorName, ...) for control_actor.spawn. ...",
  "pointer": "/locaton",
  "suggestions": ["location", "..."],
  "allowedParameters": ["actorClass", "actorName", "..."],
  "nextCall": { "operation": "describe", "tool": "control_actor", "action": "spawn", "param": "location" }
}
```

| Code | Meaning | What to do |
| --- | --- | --- |
| `UNKNOWN_TOOL` `UNKNOWN_ACTION` `UNKNOWN_CAPABILITY` | A name was guessed | `search` again |
| `REPEATED_FAILURE` | The same call already failed three times in a row, so it was not run | Change its params, or read its contract with `describe` |
| `UNDECLARED_PARAMETER` `MISSING_REQUIRED_PARAMETER` `MISSING_REQUIRED_ONEOF` `INVALID_PARAMETER_VALUE` `INVALID_PARAMETER_TYPE` `OUT_OF_RANGE` | Parameters don't match the contract (`OUT_OF_RANGE`: a number, a text's length or a list's size outside its bounds) | Read `pointer` and `suggestions`, or send the `nextCall` |
| `CONSENT_REQUIRED` `CONSENT_REUSED` `CONSENT_NOT_ISSUED` | The capability or one of its parameters requires a fresh grant, or the supplied nonce was invalid or already spent | `describe` the capability and triggering parameter. Copy `capability`, `acknowledge` and `nonce` into `consent` |
| `NOT_CONNECTED` `TOKEN_REFUSED` | The editor isn't reachable; it runs but refused the token | Start the editor, or fix the token; see [Troubleshooting](Troubleshooting) |
| `FEATURE_UNAVAILABLE` `SWITCHED_OFF` `..._PLUGIN_NOT_ENABLED` `..._NOT_BUILT` | This engine or build lacks what the capability needs, or an engine plugin is off | Enable the plugin it names ([bridge plugins](Installation#bridge-plugins)) |
| `EDITOR_STATE_MISMATCH` | The capability doesn't run in this state, such as an edit while Play runs | Stop Play, then retry, or send it with `options.afterPlay: true` |
| `TOOL_DISABLED` | Switched off with `configure` | Send the `nextCall` (`configure` › `enable_tools`), or `reset` |
| `SCOPE_NOT_GRANTED` `PATH_NOT_PERMITTED` `PROJECT_NOT_PERMITTED` `COMMAND_BLOCKED` `LEASE_HELD` `QUOTA_EXCEEDED` `REMOTE_NOT_PERMITTED` | Refused by the security policy | See [Security](Security#refusal-codes) |
| `STALE_STATE` | A revision pin in `options` no longer matches | Re-read, then retry |
| `CONTRACT_VIOLATED` | A write left something the rules mined from earlier runs say it never does | Read the field it names; the change was made ([write contracts](Configuration#write-contracts)) |
| `PRECONDITION_FAILED` | An `options.require` assertion did not hold, so nothing ran | Read which one failed, fix that, retry |
| `RESULT_TOO_LARGE` | The reply would exceed 100,000 characters, not counting an image of up to 6,000,000, and cannot come in pages | Narrow the request with filters or limits, or keep only the fields you need (`options.select`). After a write, read the result back: the change was made |
| `UNSUPPORTED_OPTION` | Unknown key in `options` | Use only the [options above](#execution-options) |
| `EDITOR_MODAL_ACTIVE` `EDITOR_BLOCKED` | A dialog is open in the editor (the reply names its title), or the game thread has not ticked for over 15 s (a minute while another call holds it) | Close the dialog, or wait for the blocking work to end, then retry |
| `TASK_NOT_FOUND` | `get_task_result` was given an id the server no longer keeps | Read the editor's state instead (`inspect.get_editor_state`, `manage_level.get_summary`) |
| Handler codes: `ASSET_NOT_FOUND`, `MESH_NOT_FOUND`, `DELETE_PARTIAL`, … | The editor refused, or only partly did, the work | Read `message`; it names the cause |

## Old direct tool calls

Before 0.6, clients called `manage_asset`, `control_actor` and the rest directly. Such a call is no longer executed, on either route. It returns a receipt whose `nextCall` is the same request through the gateway:

```json
{
  "success": false,
  "errorCode": "DIRECT_TOOL_CALL_REMOVED",
  "tool": "manage_asset",
  "message": "Direct tool calls are removed. Call the 'unreal' gateway with ...",
  "nextCall": { "operation": "execute", "tool": "manage_asset", "action": "list", "params": { "path": "/Game" } }
}
```

More in [Upgrading](Upgrading).

## Differences between the routes

None in the four operations since 0.6.0: the stdio server relays every call to the plugin's native server, so both routes give the same replies, search ranking and consent grants. `initialize` and `ping` are the stdio server's own answers: its `serverInfo` names the proxy, it offers no resource subscriptions, and its instructions add a line about itself.

## Getting good results

- **Ask for outcomes, not tool calls.** "Add a red point light above the door and make it flicker" works better than naming capabilities; the assistant searches for each step itself.
- **Give real paths.** Assets live under `/Game/...` (not `/Content/...`), and classes look like `/Script/Engine.PointLight`.
- **Say what "done" means.** "The lamp stands on the table and the door Blueprint compiles" becomes `expect` statements the editor judges, instead of the model's own opinion.
- **Ask it to check its work.** A screenshot (`control_editor.screenshot`), a property read (`inspect.get_property`), or `control_actor.audit_placement`, which checks every actor in the level and not only the ones a call touched, catch what a reply's own `warnings` do not.
- **Batch big jobs.** Spawning hundreds of actors, building a whole Blueprint event graph (`manage_blueprint.build_graph`) or running a sequence of calls (`system_control.run_script`) is one call rather than hundreds. A script that worked can be kept as a recipe with `save_recipe`.
- **Undo exists.** `control_editor.undo` takes back the last call as a whole, and `redo` brings it back.
- **If the model keeps inventing names**, tell it once: *"search first, then describe, then execute, and copy each nextCall."* The server's instructions say the same, but not every client passes them on.

<p align="center"><a href="Tools-Reference"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/tools-night.avif"><source type="image/avif" srcset="assets/pages/tools-day.avif"><img src="assets/pages/tools-day.webp" alt="Next: Tools Reference" width="56%"></picture></a></p>

<p align="center"><a href="Remote-Access">← Remote Access</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Tools-Reference">Tools Reference →</a></p>
