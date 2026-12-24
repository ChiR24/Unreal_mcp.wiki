<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/resources-night.webp"><source type="video/mp4" srcset="assets/pages/resources-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/resources-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/resources-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/resources-day.avif"><source type="image/avif" srcset="assets/pages/resources-day.avif"><img src="assets/pages/resources-day.webp" alt="READ ON. Nine books stand beside the word, one for each playbook: Blueprint logic, input setup, widget UI, Niagara VFX, material authoring, world building, animation setup, cinematics and play testing." width="100%"></picture></p>

Beside its one tool, the server offers what else MCP has: resources a client can attach, prompts it can show as commands, completions and progress. Client support for them varies, and everything the editor can *do* goes through the tool, so none of this is required.

<p><a href="#resources"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/resources-1-night.avif"><img src="assets/streets/resources-1-day.avif" alt="Resources" width="33.33%" align="top"></picture></a><a href="#prompts"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/resources-2-night.avif"><img src="assets/streets/resources-2-day.avif" alt="Prompts" width="33.33%" align="top"></picture></a><a href="#progress"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/resources-3-night.avif"><img src="assets/streets/resources-3-day.avif" alt="Progress" width="33.33%" align="top"></picture></a></p>

**On this page** · [Server instructions](#server-instructions) · [Resources](#resources) · [Prompts](#prompts) · [Completions](#completions) · [Progress](#progress) · [Cancellation](#cancellation) · [Protocol versions](#protocol-versions)

At `initialize` the native route advertises:

```json
{ "tools": {}, "resources": { "subscribe": true }, "prompts": {}, "completions": {} }
```

A `2025-11-25` session is also told `tasks`: a call can be sent as a task, then listed, read and cancelled ([Long calls](Using-the-Gateway#long-calls)). The stdio route passes these on without `subscribe` (it relays no update stream) and adds `tools.listChanged`.

## Server instructions

At `initialize`, beta-c's native server describes the search › describe › execute workflow, recovery and path conventions, then appends the project's **Server Instructions**. The proxy adds its own line to the cached editor text. Without cached instructions it can return just a proxy note ([Configuration](Configuration#native-mcp)).

## Resources

| URI | Contents |
| --- | --- |
| `ue://capability/catalog` | Bounded summary of the capability catalog: its first 50 ids, with the total |
| `ue://project` | Project name (redacted), engine version, content root |
| `ue://state/revisions` | Counters for `selection`, `level`, `assetRegistry` and `package`. Pin them in `options.expectedRevisions` to refuse stale writes. |
| `ue://health` | Server health, readiness and diagnostics |
| `ue://automation-bridge` | Bridge diagnostics and recent activity |
| `ue://changes` | Where the editor's change journal stands (`cursor`); subscribe to hear when something changes, and read what did with `inspect` `changes_since` |

**Templates**:

| Template | Contents |
| --- | --- |
| `ue://capability/{capabilityId}` | A short record for one capability. For the full contract, use `describe`. |
| `ue://knowledge/{topic}` | Stable Unreal reference notes on a topic |
| `ue://asset/{assetPath}` | A normalized handle for the asset at a content path |

The templates are listed, and their variables completed, but a read of one answers `RESOURCE_UNAVAILABLE` in this release: use `describe` for a capability's record. The project name is reduced to its file name.

> [!NOTE]
> There are no live-state resources (assets, actors, editor state, selection): the server answers resource reads on its socket thread, where it can't wait for the editor (`RESOURCE_UNAVAILABLE`). The same information comes through capabilities such as `control_actor.list` and `inspect.get_editor_state`.

## Prompts

`prompts/list` returns fifteen prompts: six workflow templates and nine domain playbooks. Getting a prompt returns text, not an executed call. Check the step with `describe`, supply real values in `params` and obtain any required consent before execution.

| Prompt | Walks through | Arguments (* required) |
| --- | --- | --- |
| `inspect-fix` | Inspecting a UObject and correcting one property, one reviewed call at a time | `objectPath`*, `propertyName`, `newValue` |
| `asset-import` | Checking the destination, importing from a source you supply, validating the result | `destinationPath`*, `sourceFormat` |
| `level-build` | Supply `levelName` at execution. Despite the beta-c prompt's wording, `create_level` saves and opens a new map, or opens an existing one. Check unsaved work first | `levelPath`* |
| `blueprint-edit` | Reading a Blueprint, adding a variable and a component, compiling | `blueprintPath`*, `variableName` |
| `validation` | Project and asset checks. `validate_level` checks existence at `levelPath`, not the map's contents | `assetPath` |
| `sequence-render` | Preparing and running a Movie Render Queue job for a level sequence | `sequencePath`*, `outputFormat` |

Each playbook takes an optional `goal` (what you want to build, in your own words) and lists the traps of its domain, then the capabilities to reach for, in order. A model without prompt support reads the same ones through the tool, with `manage_tools` `get_playbook`:

| Playbook | For |
| --- | --- |
| `blueprint-logic` | Writing gameplay logic in a Blueprint |
| `input-setup` | Making keys and buttons drive a pawn (Enhanced Input) |
| `widget-ui` | Building a HUD or menu (UMG) |
| `niagara-vfx` | Authoring a Niagara effect |
| `material-authoring` | Building a material |
| `world-building` | Shaping terrain and laying out a level |
| `animation-setup` | Making a character animate |
| `cinematics` | Shooting and rendering a sequence |
| `play-testing` | Testing the game in Play |

## Completions

`completion/complete` suggests `sourceFormat` for `asset-import`, `outputFormat` for `sequence-render` and values for the template variables `capabilityId`, `topic` and `assetPath`. It tries prefix, substring and subsequence matches, falling back to one edit only when none match. The limit is 100 values, with an 8 KiB UTF-8 budget for the values after allowing the first result. Prefixes over 128 characters return no suggestions.

In beta-c the render prompt suggests `jpeg` and `custom`, but the action accepts `png`, `jpg`, `bmp`, `exr` or `video`. Some steps also suggest unavailable resources. Use `describe` and the corresponding tool call instead. For an import, supply a project-local `sourcePath` and the required consent; the tagged action has no `sourceData` upload parameter.

## Progress

Send `_meta.progressToken` with a `tools/call`, and you receive `notifications/progress` for that call, driven by the progress the capability itself reports (folder deletes, thumbnails, LODs, Python, tests and benchmarks do). The token is echoed exactly as you sent it.

Progress is sent either way, under the server's own request id when you sent no token. A call that has gone 8 seconds without any also gets a note naming what the editor is busy with.

A call still running after 27 seconds answers early, with a task to read later: [Using the Gateway › Long calls](Using-the-Gateway#long-calls).

## Cancellation

Both routes honor `notifications/cancelled` for a request made in a session (a `2026-07-28` request has no such notification: the native route answers one `202` and does nothing with it, so cancel that call with `tasks/cancel`):

| The request is… | What happens |
| --- | --- |
| Still waiting in the editor's queue | Dropped before it runs |
| Already running in the editor | Finishes, because most editor work can't be interrupted safely; its reply is discarded. A Movie Render Queue render, a take recording and a wait for media or a replay are stopped. |

A session can only cancel its own requests.

## Protocol versions

Both routes support `2025-11-25` (latest) · `2025-06-18` · `2025-03-26`, and negotiate the highest version the client and server share; a client asking for an older one is answered with `2025-11-25`. Over HTTP, a request that leaves out the `MCP-Protocol-Version` header is accepted as it is, and a request that names an unsupported version is refused with HTTP 400.

Both routes also serve the newer `2026-07-28` revision per request, with no `initialize` or session, and answer its `server/discover` with that version, the capabilities, the instructions and the server's identity.

<p align="center"><a href="Configuration"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/configuration-night.avif"><source type="image/avif" srcset="assets/pages/configuration-day.avif"><img src="assets/pages/configuration-day.webp" alt="Next: Configuration" width="56%"></picture></a></p>

<p align="center"><a href="Tools-Reference">← Tools Reference</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Configuration">Configuration →</a></p>
