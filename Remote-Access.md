<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/remote-night.webp"><source type="video/mp4" srcset="assets/pages/remote-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/remote-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/remote-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/remote-day.avif"><source type="image/avif" srcset="assets/pages/remote-day.avif"><img src="assets/pages/remote-day.webp" alt="LET IT IN. A cloud hangs over an open trapdoor in the page. The plug that comes down from it into the door is marked CHATGPT; another, CLAUDE.AI, still hangs outside." width="100%"></picture></p>

At the end of this page ChatGPT, claude.ai or another AI app in the cloud works in your editor, and does there only what you allowed. Those apps cannot reach a server on your machine, so remote access gives your editor an address on the internet and a sign-in for each app: the ones you invite get in, and nobody else. It is **off by default**, and new in 0.6.1-beta-c: the stable 0.6.0 does not have it.

Claude Code, Cursor, VS Code and Claude Desktop run on your machine and don't need any of this: [Connecting Clients](Connecting-Clients).

<p><a href="#1-in-the-editor-make-a-link"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/remote-1-night.avif"><img src="assets/streets/remote-1-day.avif" alt="Link: make one in the editor" width="25%" align="top"></picture></a><a href="#chatgpt-and-codex"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/remote-2-night.avif"><img src="assets/streets/remote-2-day.avif" alt="ChatGPT and Codex" width="25%" align="top"></picture></a><a href="#claude"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/remote-3-night.avif"><img src="assets/streets/remote-3-day.avif" alt="Claude" width="25%" align="top"></picture></a><a href="#what-a-cloud-app-can-and-cannot-do"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/remote-4-night.avif"><img src="assets/streets/remote-4-day.avif" alt="Limits: what a cloud app can and cannot do" width="25%" align="top"></picture></a></p>

**On this page** · [How it works](#how-it-works) · [Connect an app](#connect-an-app) · [What it can and cannot do](#what-a-cloud-app-can-and-cannot-do) · [If it does not connect](#if-an-app-does-not-connect) · [How it is secured](#how-it-is-secured) · [Settings](#settings)

## How it works

<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/tunnel-night.avif"><source type="image/avif" srcset="assets/pages/tunnel-day.avif"><img src="assets/pages/tunnel-day.webp" alt="The way in for a cloud app. A red wire leaves a cloud, the app, and runs through a pipe marked OPENTUNNEL, which carries what it cannot read, to a red box marked DOOR, WHO IS THERE? on port 3001, and from there into the word PROJECT: only what you allowed." width="100%"></picture></p>

You let an app in with a **one-time link**:

1. You tick what the app may do, and the editor makes a link: its public address and a random code. The link stands for exactly what you ticked and works for 10 minutes. The editor itself keeps only a hash of the code.
2. You paste the link into the app as its server address, and the app starts its sign-in with it.
3. The first app to do so is approved at once, and the link is used up. Anyone who tries it later gets a page that asks for your approval instead.
4. The app now holds a sign-in of its own and no longer needs the link. It renews that by itself, and stays signed in for 30 days after its last use, or until you sign it out.

From then on each call the app makes comes through the tunnel to your editor, which checks it against what you allowed and runs it in the open project. So the editor has to be open, and each project has an address and sign-ins of its own.

The address runs over [OpenTunnel](https://opentunnel.xyz), a free, open-source tunnel ([source](https://github.com/anomalyco/opentunnel), MIT). The plugin has its own client for it, so there is nothing to install and no account to make.

## Connect an app

### 1. In the editor: make a link

1. Open **Tools › Connect AI Apps**.
2. Tick what the next app may do (look, make changes, delete things) and, if you like, type the one folder it may touch, such as `/Game/Levels`.
3. Click **Switch on and make a one-time link** (**Make a one-time link** once remote access is on). Within a few seconds the editor has its address and the link shows, with the minutes it has left. Click **Copy**.

<p align="center"><img src="assets/screenshots/remote-link.png" alt="Connect AI apps with a one-time link, a Copy button, the minutes left and a sentence that says what the link allows" width="760"></p>

The text below the link says what it allows, and that is fixed when you make it: a box you tick or clear afterwards counts for the next link. Give the link to nobody else: whoever uses it first is let in.

> [!NOTE]
> **Still on 0.6.1-beta-c?** The window has other names there: switch on **Let AI apps in the cloud use this editor** first, then click **Make a connect link**. Everything after that is the same.

<details>
<summary>The same panel is also on the settings page</summary>

<br>

Click the **MCP** item in the status bar: Project Settings opens at **Plugins › EngineWire**, which starts with **Connect AI apps**. It is on the **EngineWire Remote Access** page as well.

<p align="center"><img src="assets/screenshots/remote-page.png" alt="Project Settings, Plugins, EngineWire: Connect AI apps comes first, with the boxes Look, Make changes and Delete things and the button Switch on and make a one-time link" width="100%"></p>

</details>

### 2. In the app: paste the link

You have 10 minutes. Whatever the app, it needs the same two things from you: the **server address**, which is the link, and the **sign-in method**, which is OAuth.

#### ChatGPT and Codex

1. On [chatgpt.com/plugins](https://chatgpt.com/plugins), click **Add** (a **+** in some accounts), then **Add custom MCP server**.

<p align="center"><img src="assets/screenshots/remote-chatgpt-add.png" alt="ChatGPT's Plugins page with the Add menu open and Add custom MCP server chosen" width="620"></p>

2. Fill in the form and click **Create as a plugin**:

   | Field | What goes in |
   | --- | --- |
   | **Name** | `EngineWire`, or any name you will know it by |
   | **Connection** | Keep **Server URL** and paste the link. The **Tunnel** tab is OpenAI's own tunnel, not the one your editor uses |
   | **Authentication** | **OAuth**; leave the advanced settings as they are |
   | **I understand and want to continue** | Tick it |

<p align="center"><img src="assets/screenshots/remote-chatgpt-form.png" alt="ChatGPT's Add custom MCP server form: name EngineWire, the one-time link as Server URL, OAuth as authentication, the risk box ticked" width="400"></p>

3. The sign-in window opens and closes by itself. Install the plugin that was made, start a **new** conversation, type `@`, pick the plugin and ask for editor work.

An installed plugin can be used in Codex as well ([OpenAI on plugins](https://developers.openai.com/codex/plugins)).

> [!NOTE]
> Use that form in ChatGPT. A plugin it writes when you ask for one in a chat is files in its own sandbox, and never reaches your editor. Which plans may add a custom MCP server is the app's own rule ([OpenAI's page](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)).

#### Claude

Custom connectors work in claude.ai, Claude Desktop and the mobile app, and all of them connect from the cloud.

1. Open **Customize › Connectors**, click **+ Add**, then **Add custom connector**.
2. Paste the link as the server URL and click **Continue**. Leave the sign-in method on **OAuth**, with Claude's own OAuth client, then click **Add** and **Connect**. The sign-in window opens and closes by itself.
3. In a chat, click **+**, **Connectors**, turn it on and ask for editor work.

More on [Anthropic's page](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp). Claude Desktop also has a way in without remote access: the stdio server, in [Connecting Clients](Connecting-Clients).

#### Any other cloud agent

An app that can add a **remote MCP server** (Streamable HTTP) and sign in with **OAuth** works the same way: paste the link where it asks for the server's address. An agent that takes only an API key can use a [scoped token](Security#scopes-and-scoped-tokens) as its Bearer key, with the plain address, `https://<your address>/mcp`.

### 3. Check that it worked

The panel names the app that connected and lists it, and the status bar's **MCP** item reads **remote on**. As a first request, try *"List the actors in the current level."*

<p align="center"><img src="assets/screenshots/remote-connected.png" alt="Connect AI apps after ChatGPT signed in: it is listed with what it may do, when it was last used and a Sign out button" width="760"></p>

- **Another app** needs a link of its own.
- **To disconnect an app**, click **Sign out** beside it. What it has open ends within a second, and its next request is refused.
- **To shut the door for every app**, switch remote access off in the same panel. A saved allowance can persist across restarts. A run-only allowance is not saved; setting `ENGINEWIRE_REMOTE_URL` again at launch allows that run.

## What a cloud app can and cannot do

| Limit | What it means |
| --- | --- |
| **The scopes you chose** | `read`, `write` and `destructive`, each only if you ticked it. Never `admin`. Anything else is refused with `SCOPE_NOT_GRANTED`. |
| **The folder you chose** | With a folder set, the plugin restricts paths and filters replies. If an edit spreads outside the folder it attempts to undo the change and reports `PATH_NOT_PERMITTED`. Check `fullyUndone` rather than assuming rollback succeeded. What acts on the whole project is refused. |
| **Consent** | Deletes and other risky actions need the same [consent grant](Security#consent) as for any client. |
| **Never, whatever its scopes** | Python, the C++ class tools, project builds and packaging, console commands that compile or load native code, and Blueprint nodes that would run code of its choosing. Each would run code on your computer with your rights (`REMOTE_NOT_PERMITTED`). |
| **Owner's work** | It cannot make links, list or sign out apps, or change settings. |

A cloud app sees `unreal` and `unreal_look`. The latter permits search, describe and execution of capabilities classified as `read`. Some reads affect the viewport, and some parameters require additional scopes or consent. `readOnlyHint` is advice to the client, not a promise about when it will ask you. The editor enforces permissions.

Cloud apps hold at most half of the editor's 16 sessions, so they never lock out the clients on your machine.

## If an app does not connect

| You see | Do this |
| --- | --- |
| A sign-in page instead of a connection | The link was used already, or it is older than its 10 minutes: make a new one. Or approve the page itself, with **Approve** on the editor notification that shows the same code as the page or, through the built-in tunnel, with your project's capability token. |
| The app says it cannot reach the server | The editor must be open on that project, and **Tools › Connect AI Apps** must show an address. While the tunnel connects or fails, it says so there, with the reason. |
| The panel says remote access was not switched on on this machine | The project came with the setting on, from a teammate or another computer. Click **Switch on and make a one-time link** to let apps into this one. |
| It is connected, but the chat does not use it | ChatGPT: start a new conversation and pick the plugin with `@`. Claude: **+**, **Connectors**, turn it on. |
| `SCOPE_NOT_GRANTED` or `PATH_NOT_PERMITTED` | The app asked for more than its link allowed. Sign it out and connect it again with a new link that allows more. |
| `REMOTE_NOT_PERMITTED` | The app asked for something no cloud app may do: [see above](#what-a-cloud-app-can-and-cannot-do) |
| `READ_ONLY_TOOL` | The app sent a change to `unreal_look`. The reply holds the same call for `unreal`. |

This is the notification an app without a working link brings up in the editor:

<p align="center"><img src="assets/screenshots/remote-approve.png" alt="Editor notification: ChatGPT wants to use this editor: look. Code NSE-3HV: approve only if your browser shows the same code, with Approve and Deny" width="352"></p>

The sign-in page itself never names your project, and leaves deleting for you to tick.

**Nothing of that?** The Output Log, filtered by `LogMcpRemoteAccess`, has one line for each request from the internet and shows how far an app got. None at all means the app never reached your editor.

## How it is secured

- **A door of its own.** The tunnel forwards only to a second loopback port (3001). Everything that arrives there counts as the internet: it needs an OAuth access token or a scoped token, and the capability token is refused.
- **One machine at a time.** The switch is remembered on the machine where you set it, outside source control. A teammate who gets your project gets it closed.
- **Encrypted to your editor.** TLS ends inside the editor. The tunnel service relays bytes it cannot read, and the address is a random name that appears in no certificate transparency log.
- **OAuth 2.1**, with PKCE and tokens bound to the address they were issued for. Refresh tokens work once: one that is presented again ends that app's sign-in. Every secret the editor hands out is stored only as its SHA-256.
- **Links** work once, for 10 minutes, and at most 4 are open at a time. While one is on screen, a client that may see the editor's windows can read it too.
- **The log** has a line for each request, with the app's name, the call and the answer, and never a parameter, a token or a search's words.

**A tunnel of your own** (Cloudflare Tunnel, ngrok, or your own OpenTunnel server) works too: set **Public URL** to its https address and forward it to the **Remote Access Port**. Never point a tunnel at the native MCP port.

**Your address** stays the same when the editor restarts. For a new one, delete `Saved/MCP/tunnel` while the editor is closed; connected apps then sign in again.

## Settings

**Edit › Project Settings › Plugins › EngineWire Remote Access.** These are yours alone: no automation call reads or writes them.

| Setting | Default | Meaning |
| --- | --- | --- |
| **Allow Remote Clients** | off | The switch in the window. The project carries the setting, but it lets apps in only on a machine where it was switched on. Switching it off ends what the apps have open, and every link not used yet. |
| **Use Built-In Tunnel** | on | Used while **Public URL** is empty |
| **Tunnel Server** | `https://opentunnel.xyz` | The free hosted OpenTunnel server, or your own (https only) |
| **Public URL** | empty | Your own tunnel's https address, forwarding to the port below |
| **Remote Access Port** | `3001` | Loopback only |
| **Allow OAuth Sign-In** | on | ChatGPT needs it |
| **Allow Self-Registered Apps** | on | Off, an app that registered itself can neither sign in nor renew |
| **Accept Scoped Tokens** | on | A [scoped token](Security#scopes-and-scoped-tokens) as `Authorization: Bearer`, for claude.ai's API key option and API agents |
| **Access Token Minutes** · **Sign-In Days** | `60` · `30` | The days count from each use |

`ENGINEWIRE_REMOTE_URL`, set to your tunnel's https address where the editor is launched, turns remote access on for that run alone, with that address.

The same through the tool, for the owner's token only: `manage_tools` `get_remote_access`, `create_connect_link`, `list_remote_apps` and `revoke_remote_app`. The full document, with the standards behind each part, is [remote-access.md](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/remote-access.md).

<p align="center"><a href="Using-the-Gateway"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/gateway-night.avif"><source type="image/avif" srcset="assets/pages/gateway-day.avif"><img src="assets/pages/gateway-day.webp" alt="Next: Using the Gateway" width="56%"></picture></a></p>

<p align="center"><a href="Connecting-Clients">← Connecting Clients</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Using-the-Gateway">Using the Gateway →</a></p>
