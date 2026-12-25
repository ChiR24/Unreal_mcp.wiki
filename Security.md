<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/security-night.webp"><source type="video/mp4" srcset="assets/pages/security-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/security-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/security-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/security-day.avif"><source type="image/avif" srcset="assets/pages/security-day.avif"><img src="assets/pages/security-day.webp" alt="ASK FIRST. Three calls come down the red wire: LOOK and SPAWN move along, DELETE waits at a closed barrier. The full stop is a big red button marked YES." width="100%"></picture></p>

EngineWire can create, change and delete assets, run console commands and execute Python. By default the editor listens locally and requires a token. Scopes limit what a caller may do; some actions and parameters also require consent. This page describes 0.6.1-beta-d.

<p><a href="#capability-tokens"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/security-1-night.avif"><img src="assets/streets/security-1-day.avif" alt="Tokens" width="25%" align="top"></picture></a><a href="#scopes-and-scoped-tokens"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/security-2-night.avif"><img src="assets/streets/security-2-day.avif" alt="Scopes" width="25%" align="top"></picture></a><a href="#consent"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/security-3-night.avif"><img src="assets/streets/security-3-day.avif" alt="Consent" width="25%" align="top"></picture></a><a href="#refusal-codes"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/security-4-night.avif"><img src="assets/streets/security-4-day.avif" alt="Refusals" width="25%" align="top"></picture></a></p>

**On this page** · [Defaults](#defaults) · [How a request is checked](#how-a-request-is-checked) · [Capability tokens](#capability-tokens) · [Other machines](#other-machines) · [Cloud apps](#cloud-apps) · [Scopes](#scopes-and-scoped-tokens) · [Consent](#consent) · [Other safeguards](#other-safeguards) · [Refusal codes](#refusal-codes) · [Reporting](#reporting-a-vulnerability)

## Defaults

| Area | Default |
| --- | --- |
| **Network** | The plugin listens on `127.0.0.1` only. Both routes reach its native HTTP server on port `3000`, on by default. The WebSocket listener, which neither route uses, is off. |
| **Cloud apps** | Shut out. ChatGPT, claude.ai and others get in only through [remote access](Remote-Access), off until you switch it on, on each machine, with a sign-in per app |
| **Capability token** | Required on both routes |
| **Consent** | 43 destructive capabilities and 23 writes need consent in each call. 13 more need it when a [parameter](#consent) makes them risky |
| **Console commands** | Filtered: no command chaining, no quit or crash commands |
| **Asset paths** | `/Game`, `/Engine`, `/Script`, `/Temp`, `/Niagara`, the content mounts the editor reports (plugin and Fab content) |
| **Record** | The native receipt ledger records editor executions and policy refusals in `Saved/EngineWire/Ledger/receipts.log`, without the parameter values. It is not a log of discovery or every request |
| **The plugin's own settings** | Automation can't change them, so an assistant can't lift its own limits |

## How a request is checked

The plugin is the authority. Both local routes use the same pre-queue checks. A refusal there means the handler did not run. A later failure, such as a failed save or an out-of-scope change, can occur after work has begun; check the receipt before retrying.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/checks-night.avif"><source type="image/avif" srcset="assets/pages/checks-day.avif"><img src="assets/pages/checks-day.webp" alt="The four checks on the wire before the editor. TOKEN: who is it? SCOPE: may it? CONSENT: is it sure? RULES: where to? Then the word EDITOR." width="100%"></picture></p>

| The check | It asks | If not |
| --- | --- | --- |
| **1. Token** | Does the caller hold this project's token? | `401 Invalid capability token` |
| **2. Scope** | Does that token cover what the capability does? | `SCOPE_NOT_GRANTED` |
| **3. Consent** | Does it delete or risk something, and was that agreed to in this call? | `CONSENT_REQUIRED` |
| **4. Rules** | Are the project, the paths, the console command, the leases and the quota all within bounds? | `PATH_NOT_PERMITTED` `COMMAND_BLOCKED` `LEASE_HELD` `QUOTA_EXCEEDED` |

Only then does it join the editor's queue and run on the game thread.

## Capability tokens

The first time the editor starts with the plugin, it generates a random 32-byte token and writes it, as 64 hex characters, to:

```text
<YourProject>/Saved/MCP/capability-token
```

| Who | How the token is presented |
| --- | --- |
| **Native HTTP clients** | In the `X-MCP-Capability-Token` header. Without it they get `401 Invalid capability token`. |
| **The stdio server** | Reads the file itself (it finds the project through `UE_PROJECT_PATH`) and sends the token in the `X-MCP-Capability-Token` header, reading the file again on every request. `MCP_AUTOMATION_CAPABILITY_TOKEN` overrides the file, for when the server can't read the project folder. |
| **Your own token** | A value typed into **Capability Token** takes precedence over the file. Set the corresponding client token separately |

- Tokens are compared in constant time, and never written to logs, receipts or health output.
- A client whose token no longer matches its session needs to open a new session.
- The file is readable by your OS user, like the rest of the project. If `Saved/` sits on a shared drive, tighten its permissions. `Saved/` is normally not committed; keep it that way.

**To rotate a generated token**, close the editor, remove `Saved/MCP/capability-token`, then reopen with authentication enabled. Update clients that store the old token. For a manual token, replace it in **Capability Token** and update the clients or `MCP_AUTOMATION_CAPABILITY_TOKEN`. Clearing that setting alone is not a file rotation.

### Turning the token off

> [!WARNING]
> Unticking **Require Capability Token** lets any program running on your machine drive the editor through either route, with no credentials. That can be acceptable on a single-user machine where nothing else runs. Keep it on in every other case.

Even with the token off, the native server refuses requests that come from web pages (requests with an `Origin` header). Web pages are only let through while token auth is on, so a website open in your browser can't reach the editor. A request without a token must also name this machine in its `Host` header and come through no proxy (`421`).

<a id="lan-access"></a>

## Other machines

The native server never listens on the network. It speaks plain HTTP, so a token sent to it across a network could be read on the way. Bring its port to your machine instead, and use the client exactly as you would locally:

```bash
ssh -L 3000:127.0.0.1:3000 you@workstation
```

A TLS proxy on the editor's machine that forwards to `127.0.0.1:3000` works too. The stdio server follows the same rule: it sends the token to an endpoint on another machine only with `UNREAL_MCP_ALLOW_REMOTE_TOKEN=1`.

The WebSocket listener, which neither route uses, binds a LAN address only with **Allow Non Loopback**, **Require Capability Token** and **Enable TLS** all on.

## Cloud apps

ChatGPT and claude.ai run in the cloud and cannot reach your machine. [Remote Access](Remote-Access) lets in the ones you invite, through a door of its own:

- off until you switch it on in **Tools › Connect AI Apps**, on each machine; no tool call and no shared project setting can switch it on;
- each app signs in with OAuth through a one-time link, and the capability token is refused at that door;
- an app gets the scopes and the folder you chose, never `Admin`, and never Python, C++, builds or packaging;
- TLS ends inside the editor, so the tunnel in between carries bytes it cannot read.

## Scopes and scoped tokens

Every capability requires one of four scopes:

| Scope | Covers |
| --- | --- |
| `Read` | Capabilities that only look |
| `Write` | Capabilities that change things |
| `Destructive` | Capabilities that delete |
| `Admin` | Everything |

Membership is **exact**: holding `Write` does *not* grant `Read`; only `Admin` covers everything. An action the catalog doesn't know demands `Admin`, so unknown requests are refused by default. The main token (generated or typed in) is `Admin`.

For anything narrower, add entries under **Security › Scoped Tokens › Scoped Capability Tokens**:

| Field | Meaning |
| --- | --- |
| **Profile** | A label for the token |
| **Token** | The secret the client presents, exactly like the main token |
| **Scopes** | Any of `Read`, `Write`, `Destructive`. `Admin` is not allowed on a scoped token. |
| **Allowed Path Prefixes** | Confine the token to these content roots, e.g. `/Game/Sandbox/` |
| **Allowed Projects** | Limit the token to these projects |
| **Max Requests Per Minute** · **Max Tool Calls Per Minute** | Per-minute quotas for this token, counted across both routes |

<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/folder-night.avif"><source type="image/avif" srcset="assets/pages/folder-day.avif"><img src="assets/pages/folder-day.webp" alt="A token held to one folder. From a red box marked TOKEN, TEAM A the wire runs in a loop round the words TEAM A, each letter with a world of its own, marked held to /Game/TeamA/. Outside the loop stand TEAM B and SHARED, grey, marked [outside this caller's paths]." width="680"></picture></p>

Typical uses: a read-only token for an assistant that should only look, a token confined to one folder for an experimental agent, or a rate-limited token on a shared machine. With a path-limited token, write targets must be named explicitly: when the plugin can't prove that a write stays inside the allowed prefixes, it refuses it, and so it does with what acts on the whole project, such as builds, settings, plugins and Python. It also judges what a call changed, not only what it named: if a change spreads outside those prefixes, the plugin refuses it and attempts to undo it. Check `fullyUndone`. Replies and log lines can omit or mask paths outside the caller's scope.

## Consent

66 capabilities need consent in each call: 43 destructive ones, and 23 writes that can lose work, such as `asset.move`, `asset.rename`, `asset.reimport` and `system_control.execute_python`. 13 more ask only when a parameter makes the call risky:

| Capability | Trigger | Consent |
| --- | --- | --- |
| `asset.import` · `asset.process_asset` · `texture.export_texture` | `overwrite: true` | `explicit` |
| `asset.process_asset` | `replaceImportedLods: true` | `explicit` |
| `asset.share_material_parents` · `asset.simplify_material_graph` · `asset.simplify_blueprint_graph` | `apply: true` | `explicit` |
| `blueprint.write_graph_from_code` · `manage_pcg.decompile_placement` | `replace: true` | `explicit` |
| `asset.open_usd_stage` | `actorName` | `explicit` |
| `enum.edit_enum` | `key` | `explicit` |
| `control_actor.get_transform` (motion sampling) | a nonempty `calls` list | `elevated` |
| `system_control.run_script` · `system_control.save_recipe` | a nonempty `destructive` list: the steps of the script that ask | `elevated` |

For example, this is the `consent` part of an execute request, beside `params`. Replace the placeholder with a fresh nonce:

```json
{
  "consent": {
    "capability": "control_actor.delete",
    "acknowledge": "explicit",
    "nonce": "<from describe>"
  }
}
```

- Copy `capability`, `acknowledge` and `nonce` from `describe`'s `consentGrant`. `onlyWith` lists conditional triggers; do not send it as part of `consent`.
- A grant covers one call to one capability. Its `nonce` is single-use: reusing a spent grant is refused with `CONSENT_REUSED`. An eligible [consent window](#consent-windows) can cover later calls without reusing that nonce.
- It is never inferred from localhost, from earlier calls, or from an idempotency key.
- `elevated` also satisfies an `explicit` requirement, not the other way round.
- Consent is not permission: the caller still needs the capability's scope.
- The plugin checks consent itself, on every route.
- An eligible client that supports form elicitation (MCP `2026-07-28`) can ask you directly for a missing grant. That is separate from any tool approval your client requires.

> [!TIP]
> Consent makes deleting work a deliberate step the model has to take, rather than a side effect of a loosely worded request. To approve such calls yourself, use your client's tool-approval setting for the `unreal` tool.

### Consent windows

Off by default (**Allow Consent Windows**). When on, the consent form offers a second answer: also allow this capability, while every path it names is under the call's folder, for its next few calls or minutes, whichever ends first.

- The form offers a window only when eligible. By default the editor also asks you to press **Allow**.
- It covers one capability and one caller; never elevated consent, never an `Admin` capability, never a whole content root such as `/Game/`.
- `manage_tools list_consent_windows` lists the open ones, `revoke_consent_window` closes them, and an editor restart closes them all.

## Other safeguards

| Safeguard | What it does |
| --- | --- |
| **Paths** | Asset paths must fall under `/Game`, `/Engine`, `/Script`, `/Temp` or `/Niagara`, a content mount the connected editor reports (a plugin's content or a Fab pack). `/Content/...` maps to `/Game/...`. File arguments (`filePath` and the like) are resolved inside the project folder and checked for traversal; most are also checked for symbolic links, and media and render paths again just before use. |
| **Console commands** | Command chaining (`;`, `&&`, `\|\|`, `\|`, backticks, newlines) is refused, as are commands that quit or crash the editor (`quit`, `exit`, `shutdown`, `crash`, `gpucrash`, …) and attempts to reach Python or a shell through the console. |
| **Python** | `system_control.execute_python` exists. It needs `Write` and `Destructive` scope and explicit consent per call, inline code is limited to 1 MB, and it is refused to a token held to folders and to every cloud app. Anything that can run Python can do anything the editor can, so treat that consent as a real decision. |
| **Epic's editor toolsets** (UE 5.8 and later, with **Use Epic's Unreal MCP** on) | `control_editor.call_editor_tool` runs a tool from Epic's Toolset Registry behind the same scopes. A tool named for deleting or resetting is refused with `DESTRUCTIVE_EDITOR_TOOL` and runs only through `call_editor_tool_destructive` (`Destructive` scope, elevated consent). A tool that would run scripts or console code, and every tool of `ConfigSettingsToolset`, which can write any settings section including this plugin's, is never called (`EDITOR_TOOL_BLOCKED`). |
| **Rate limits** | Native HTTP allows 16 sessions and 32 connections, and per client 600 requests and 120 tool calls a minute. One session may have 4 calls open at once, all clients together 16. The WebSocket listener has optional per-client message limits (off by default). |
| **Leases** | With several agents in one editor, `system_control lease` reserves actors, assets or folders for one of them, and another agent's write to them is refused with `LEASE_HELD`. Agents are told apart by their tokens, so give each its own [scoped token](#scopes-and-scoped-tokens). |
| **Receipt ledger** | `system_control read_ledger` reads recorded receipts, `verify_ledger` checks the log against its recorded head, and `prove_ledger` supplies an inclusion proof for an entry. Keep an independent copy of the head for comparison. A failed log write does not fail the call. |

## Refusal codes

| Code | Meaning |
| --- | --- |
| `SCOPE_NOT_GRANTED` | The token doesn't hold the scope this capability requires |
| `CONSENT_REQUIRED` | The capability needs a consent grant, and no matching one was sent |
| `CONSENT_REUSED` | A single-use grant was sent a second time |
| `CONSENT_NOT_ISSUED` | The grant's nonce was not minted by `describe` for this capability, or has expired (native route). Run `describe` again for a fresh grant |
| `PATH_NOT_PERMITTED` | A path is outside the allowed prefixes, or couldn't be proven to be inside them, or the action works on the whole project |
| `PROJECT_NOT_PERMITTED` | The token isn't allowed on this project |
| `QUOTA_EXCEEDED` | The token's per-minute quota is used up. The one refusal worth retrying later. |
| `COMMAND_BLOCKED` | A console command matched the block list |
| `LEASE_HELD` | Another agent holds a lease on what the write names. Worth retrying once it is done. |
| `REMOTE_NOT_PERMITTED` | A cloud app asked for something no cloud app may do, such as Python or a build |

## Reporting a vulnerability

> [!IMPORTANT]
> Please report security problems privately, through GitHub's [private vulnerability reporting](https://github.com/ChiR24/Unreal_mcp/security/advisories/new), not in a public issue. Published advisories are listed under the repository's [Security tab](https://github.com/ChiR24/Unreal_mcp/security).

<p align="center"><a href="Troubleshooting"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/troubleshooting-night.avif"><source type="image/avif" srcset="assets/pages/troubleshooting-day.avif"><img src="assets/pages/troubleshooting-day.webp" alt="Next: Troubleshooting" width="56%"></picture></a></p>

<p align="center"><a href="Configuration">← Configuration</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Troubleshooting">Troubleshooting →</a></p>
