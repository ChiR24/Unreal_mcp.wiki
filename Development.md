<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/development-night.webp"><source type="video/mp4" srcset="assets/pages/development-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/development-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/development-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/development-day.avif"><source type="image/avif" srcset="assets/pages/development-day.avif"><img src="assets/pages/development-day.webp" alt="BUILD IT. The first letters are finished, the next stand behind scaffolding, and the last is only its outline on the ground, with a crane bringing the first piece." width="100%"></picture></p>

For contributors: how the code is organized, how to build and test it, and how a capability is added. The repository's `AGENTS.md` files hold the detailed rules for each area; this page is the map. It follows the `dev` branch, where contributions land; the rest of the wiki describes 0.6.1, which is in beta.

<p><a href="#how-a-call-flows"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/development-1-night.avif"><img src="assets/streets/development-1-day.avif" alt="How a call flows" width="20%" align="top"></picture></a><a href="#repository-layout"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/development-2-night.avif"><img src="assets/streets/development-2-day.avif" alt="Layout of the repository" width="20%" align="top"></picture></a><a href="#build-and-run"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/development-3-night.avif"><img src="assets/streets/development-3-day.avif" alt="Build and run" width="20%" align="top"></picture></a><a href="#tests-and-checks"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/development-4-night.avif"><img src="assets/streets/development-4-day.avif" alt="Tests and checks" width="20%" align="top"></picture></a><a href="#adding-or-changing-a-capability"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/development-5-night.avif"><img src="assets/streets/development-5-day.avif" alt="Add a capability" width="20%" align="top"></picture></a></p>

**On this page** · [How a call flows](#how-a-call-flows) · [Layout](#repository-layout) · [Build and run](#build-and-run) · [Tests](#tests-and-checks) · [Adding a capability](#adding-or-changing-a-capability) · [Rules](#rules-the-checks-enforce) · [Contributing](#contributing)

## How a call flows

A client sends `execute`, over HTTP or relayed by the stdio server. Inside the plugin it goes through three hands:

1. **The gateway** validates the call against the capability's generated record: parameters, options, scope and consent. It runs in C++ inside the plugin, for both routes; the stdio server only relays.
2. **The plugin** checks scope, consent, paths, console policy and quota, then queues the request as `{ action, ...params }` for the record's internal tool. The game thread drains the queue, up to 16 requests per tick.
3. **A domain handler** does the work. The reply is projected onto the capability's declared output schema and returned with a receipt.

## Repository layout

**TypeScript**, in `src/`: the stdio server, plus the records every contract is generated from:

| Folder | Holds |
| --- | --- |
| `cli.ts`, `proxy/` | The stdio server: a relay in front of the plugin's `/mcp` |
| `tools/catalog/capabilities/records/` | **Capability records**, the contract source of truth |
| `tools/catalog/capabilities/generated/`, `gateway/` | The generated registry and tool definitions, and the gateway manifest beside its types. The generated files are not in git: `npm install` writes them, and `npm run generate` again after a record change |
| `utils/commands/` | Console command policy rules, generated into a plugin header |
| `utils/` | Config, logging, ordering and validation helpers |

**Unreal plugin**, in `plugins/EngineWire/Source/EngineWire/Private/`:

| Folder | Holds |
| --- | --- |
| `Core/` | Request queue, game-thread drain, handler table, security gate |
| `Domains/` | The editor work, one folder per domain |
| `MCP/` | Native MCP server and gateway. `MCP/Generated/` is generated. |
| `Foundation/` | Shared helpers: reflection, paths, auth predicates, responses |
| `Safety/` | Wrappers for hazardous editor operations: save, load, delete |
| `Transport/` | WebSocket listener, TLS, token auth, rate limits |
| `Tests/` | The plugin's own automation tests (`EngineWire.*`) |
| `UI/` | The status bar indicator and the remote-access panel |

That is the core module; its public headers (the subsystem, the settings) are in `Public/` beside `Private/`. Beside it, `plugins/EngineWire/Source/` holds the **domain packs** (`EngineWireWorld`, `EngineWireGameplayAI`, `EngineWirePhysics` and others: actions that need an optional engine plugin, most reached by reflection; `EngineWirePCG`, `EngineWireOnlineSessions` and the Character pack's two rig solver modules link theirs and load only where it is on), the optional Fab adapter (`EngineWireFab`), the Blueprint lint validator (`EngineWireValidation`) and the solver modules over vendored clingo and Manifold. Other actions whose code must link an engine plugin live in **bridge plugins**, folders of their own beside the plugin (`plugins/EngineWire<Name>/`, off by default; `enable_plugin` turns one on with its engine plugin, from the next editor start), and `plugins/EngineWireRuntime/` is the opt-in plugin that reads a running game. Also at the root: `scripts/` (generators, plugin packaging and sync, smoke test), `tests/` (unit, integration, search-ranking eval) and `docs/` (protocol, security, gateway guide, generated action reference).

## Build and run

```bash
git clone https://github.com/ChiR24/Unreal_mcp.git
cd Unreal_mcp
npm install           # also generates the registry and the gateway manifest
npm run build         # clean + tsc to dist/
npm run dev           # run from source with ts-node, no build
```

Point a client at `node <repo>/dist/cli.js` ([Connecting Clients](Connecting-Clients#from-a-clone)). For the plugin, fetch the OR-Tools libraries its layout engine loads (a clone does not carry them), sync it into a test project, then build that project's editor target:

```bash
npm run ortools:fetch
node scripts/sync-mcp-plugin.js --project "C:/Path/To/TestProject/Plugins" --clean-project
```

The sync script copies `EngineWire` alone. To work on a bridge plugin, reference the repository's `plugins` folder from the test project's `.uproject` instead ([Installation](Installation#option-d-from-a-clone-of-the-repository)).

> [!WARNING]
> Live Coding patches don't survive an editor restart and don't update generated parameter tables. Any change to a capability's schema needs a full build.

## Tests and checks

| Command | Editor? | Checks |
| --- | :---: | --- |
| `npm run lint` | — | ESLint. CI runs it with `--max-warnings=0`. |
| `npm run type-check` | — | TypeScript, sources and tests |
| `npm run test:unit` | — | Vitest unit and contract tests, including source-contract tests that read the C++ |
| `npm run test:params` | — | Every declared parameter is covered by a test case, and no case sends an undeclared one |
| `npm run eval:check` | — | Search-ranking corpus: plain requests must find the intended capability |
| `npm run registry:check` `manifest:check` `headers:check` | — | Generated files match their sources |
| `npm run tiers:check` | — | Module rules: no domain pack depends on another, and none links an optional engine plugin unguarded |
| `npm run caps:check` `names:check` | — | A reply that cuts a list says how many it left out; a value has one name in every reply |
| `npm run native:check -- -EngineRoots <root>` | engine | Builds the plugin against an engine and runs its automation tests headless (Windows) |
| `npm test` | yes | Integration suite against a live editor (`tests/integration.mjs`) |
| `node tests/mcp-tools/<area>/<suite>.test.mjs` | yes | One integration suite (most drive several internal tools) |

CI runs on pushes and pull requests to `main` and `dev`, in order: lint › type-check › unit tests › `registry:check` › `manifest:check` › `headers:check` › the OR-Tools pins › `tiers:check` › `caps:check` › `test:params` › `eval:check`. A separate job runs `npm audit`, and a Node 20.19 / 26 matrix adds `build`.

> [!NOTE]
> The integration suite isn't in hosted CI, because its runners have no engine (an opt-in job runs it on a self-hosted runner that owns an editor). Run it before submitting anything that changes editor behavior. Its cases use an expectation grammar such as `success`, `error` or `success|not found`: the first token is the intent, the rest are acceptable alternatives (after `success`, only the narrow ones on the runner's list, such as `not found` or `already exists`).

## Adding or changing a capability

The capability **records** are the single source of truth. Everything a client or the plugin sees is generated from them:

<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/factory-night.avif"><source type="image/avif" srcset="assets/pages/factory-day.avif"><img src="assets/pages/factory-day.webp" alt="RECORDS, which you write, go into GENERATE, npm run generate, and four things come out: the TypeScript definitions, the gateway manifest, the plugin registry and the action reference in the docs." width="100%"></picture></p>

1. **Write the record** in `src/tools/catalog/capabilities/records/<tool>/` (the gameplay tools under `records/gameplay/`, the three world tools as files under `records/world/`), usually through `buildCoreRecord()` or that tool's builder. Declare exactly the parameters the C++ handler reads and the fields it returns (the gateway refuses anything undeclared), plus effect, scope, consent, cost, and 3 to 6 search topics phrased the way people ask ("spawn actor", "place actor").
2. **If it belongs to a family**, add it to `records/folds/<tool>.folds.ts` as a new selector value instead of a separate capability.
3. **Regenerate**: `npm run generate` (the registry, then the gateway manifest built from it), then `registry:check` and `manifest:check`.
4. **Implement the handler** in C++ under `Private/Domains/<Domain>/`, reachable from its tool's registration in `Private/Core/Subsystem/`. Use the `Foundation` helpers and `Safety` wrappers. An action that needs an optional engine plugin goes in a domain pack or a bridge plugin instead ([`docs/editor-plugin-extension.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/editor-plugin-extension.md)).
5. **Test it**: a case under `tests/mcp-tools/` so `test:params` passes, a search phrasing in the eval corpus if it's hard to find, and a live run in the editor.

> [!CAUTION]
> Never hand-edit a `*.generated.*` file or anything in `MCP/Generated/`, and never change the asserted record count just to make a mismatch go away. The rules for records, folding and search ranking are in `src/tools/catalog/AGENTS.md`.

## Rules the checks enforce

Most of these fail a test or the linter when broken; the SCS rule, the `ANY_PACKAGE` rule, where security checks live, the npm package's contents and the sort rule are conventions no check holds yet.

<table>
<tr>
<th width="50%">Unreal side</th>
<th width="50%">TypeScript side</th>
</tr>
<tr>
<td valign="top">

- Save and load only through `McpSafeAssetSave`, `McpSafeLevelSave` and `McpSafeLoadMap`. A direct `UPackage::SavePackage()` fails a source-contract test.
- Blueprint components must be owned by SCS nodes (`SCS->CreateNode()`, then `SCS->AddNode()` for a root or the parent node's `AddChildNode()` for a child).
- No new `ANY_PACKAGE` (it stays only in the fallbacks for engines without the newer lookups). Detect, don't compare versions: a feature an engine may lack is an `MCP_HAS_*` macro the build decides from the engine's own files (`FeatureDetection.json`), and a signature difference is a shim in `Core/Compatibility/`, so the plugin builds on every minor from 5.0 to 5.9.
- At most 250 lines of code per file under `plugins/EngineWire/Source` and 25 source files per folder of the core module. Split into a subfolder before adding to a full one.
- Keep file paths short: every file the plugin ships stays within 127 characters of the plugin folder, so the Fab package fits Fab's 170-character limit.
- Security checks belong in the plugin, the only authority. The stdio server only relays.
- A search or solve longer than a frame or two runs off the game thread (`McpAnytime`), and comes back to it in short hops for engine work.

</td>
<td valign="top">

- Strict types: no `as any`, no `@ts-ignore`.
- No `console.log` at runtime: stdout carries the JSON-RPC stream. Log through `Logger`, which writes to stderr.
- The npm package has no runtime dependencies and ships only the stdio server's files. Keep it that way.
- Sort with the byte-order helpers in `src/utils/serialization/ordering.ts`, not `localeCompare`, so generated files are identical on every machine.

</td>
</tr>
</table>

## Contributing

- Keep pull requests small and focused, with a [Conventional Commits](https://www.conventionalcommits.org/) title (`feat: …`, `fix: …`, `docs: …`).
- Add a line to `CHANGELOG.md` under `[Unreleased]` that describes the change from a user's point of view. Plugin changes also go in `plugins/EngineWire/CHANGELOG.md`.
- Run the checks above before pushing, plus a live test for anything that touches the editor.
- Questions and ideas: [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions). Bugs and feature requests: [Issues](https://github.com/ChiR24/Unreal_mcp/issues).

### Deeper documentation in the repository

| Document | Covers |
| --- | --- |
| [`docs/gateway-client-guide.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/gateway-client-guide.md) | The gateway contract, with the source file behind each claim |
| [`docs/protocol.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/protocol.md) | Transports, protocol negotiation, cancellation, version sources |
| [`docs/security-and-receipts.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/security-and-receipts.md) | Scopes, consent, path gating, idempotency ledger, refusal codes |
| [`docs/mcp-primitives.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/mcp-primitives.md) | Resources, prompts, completions, progress |
| [`docs/testing-guide.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/testing-guide.md) | Test suites and how to add cases |
| [`docs/editor-plugin-extension.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/editor-plugin-extension.md) | Adding an editor action: record, handler, route and tests, plus the rules for plugin code |
| [`docs/remote-access.md`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/remote-access.md) | Cloud AI apps: the tunnel, the OAuth sign-in and what a remote app may do |
| `AGENTS.md` (root and per folder) | Area-by-area rules for contributors and coding agents |

<p align="center"><a href="Upgrading">← Upgrading</a> &nbsp;·&nbsp; <a href="Home">Home</a></p>
