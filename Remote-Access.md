<p align="center"><img src="assets/headers/Remote-Access.svg" alt="Get started · Remote Access: ChatGPT and claude.ai in your editor" width="100%"></p>

ChatGPT and claude.ai run in the cloud, so they cannot reach a server on your machine. Remote access gives your editor an address on the internet and a sign-in for each app, so the ones you invite can work in it, and nobody else can. It is **off by default**, and new in 0.6.1-beta-c: the stable 0.6.0 does not have it.

Claude Code, Cursor, VS Code and Claude Desktop run on your machine and don't need any of this: [🔌 Connecting Clients](Connecting-Clients).

**On this page** · [Connect an app](#connect-an-app) · [What it can and cannot do](#what-a-cloud-app-can-and-cannot-do) · [If it does not connect](#if-an-app-does-not-connect) · [How it is secured](#how-it-is-secured) · [Settings](#settings)

## Connect an app

1. In the editor, open **Tools › Connect AI Apps** and switch on **Let AI apps in the cloud use this editor**. Within a few seconds the window shows your editor's address.
2. Choose what the app may do (look, make changes, delete things) and, if you like, the one folder it may touch. Click **Make a connect link**, then **Copy**.
3. Paste the link into the app within 10 minutes:

   | App | Where the link goes |
   | --- | --- |
   | **ChatGPT** (web) | **Plugins**, **+**, **Add custom MCP server**. Paste the link as the **Server URL**, choose **OAuth** as the authentication, confirm, then **Create as a plugin** and install it. |
   | **claude.ai** | **Customize**, **Connectors**, **Add custom connector**. Paste the link as the server URL, keep the sign-in on, then **Add** and **Connect**. |

4. The app's sign-in window opens and closes by itself. In a chat, turn on the plugin (ChatGPT) or the connector (claude.ai: **+**, **Connectors**) and ask for editor work.

The link approves the first app that uses it, and then works for no one else. The app stays signed in for 30 days after its last use.

> [!NOTE]
> Use that form in ChatGPT. A plugin it writes when you ask for one in a chat is files in its own sandbox, and never reaches your editor. Which plans may add a custom MCP server is the app's own rule ([OpenAI's page](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)).

**To disconnect an app**, click **Sign out** beside it in the same window: its next request is refused. Switching remote access off shuts the door for every app.

## What a cloud app can and cannot do

| | |
| --- | --- |
| ✅ **The scopes you chose** | `read`, `write` and `destructive`, each only if you ticked it. Never `admin`. Anything else is refused with `SCOPE_NOT_GRANTED`. |
| 📁 **The folder you chose** | With a folder set, it sees and changes only what lies inside; a change that reaches further is undone and refused (`PATH_NOT_PERMITTED`) |
| ✋ **Consent** | Deletes and other risky actions need the same [consent grant](Security#consent) as for any client |
| ⛔ **Never, whatever its scopes** | Python, the C++ class tools, project builds and packaging, console commands that compile or load native code, and Blueprint nodes that would run code of its choosing. Each would run code on your computer with your rights (`REMOTE_NOT_PERMITTED`). |
| 🔑 **Owner's work** | It cannot make links, list or sign out apps, or change settings |

A cloud app is given two tools: `unreal`, and `unreal_look`, its read-only twin, which runs only capabilities that look. ChatGPT runs `unreal_look` without asking and, by default, asks you to confirm a call of `unreal`. That question is ChatGPT's own, and it can be told to stop asking. The scopes and the folder are what the editor itself enforces.

Cloud apps hold at most half of the editor's 16 sessions, so they never lock out the clients on your machine.

## If an app does not connect

| You see | Do this |
| --- | --- |
| A sign-in page instead of a connection | The link was used already, or it is older than its 10 minutes. Make a new one. Or approve the page itself: with your project's capability token, or with **Approve** on the editor notification that shows the same code. |
| The app says it cannot reach the server | Check that the editor is open and **Tools › Connect AI Apps** shows an address. The Output Log, filtered by `LogMcpRemoteAccess`, has one line for each request from the internet. None at all means the app never reached your editor. |
| `REMOTE_NOT_PERMITTED` | The app asked for something no cloud app may do; see above |
| `READ_ONLY_TOOL` | The app sent a change to `unreal_look`. The reply holds the same call for `unreal`. |

## How it is secured

- **A door of its own.** The tunnel forwards only to a second loopback port (3001). Everything that arrives there counts as the internet: it needs an OAuth access token or a scoped token, and the capability token is refused.
- **Encrypted to your editor.** TLS ends inside the editor. The tunnel service relays bytes it cannot read, and the address is a random name that appears in no certificate transparency log.
- **OAuth 2.1**, with PKCE and tokens bound to the address they were issued for. Refresh tokens work once: one that is presented again ends that app's sign-in. Every secret the editor hands out is stored only as its SHA-256.
- **Links** work once, for 10 minutes, and at most 4 are open at a time.
- **The log** has a line for each request, with the app's name, the call and the answer, and never a parameter, a token or a search's words.

The tunnel client is part of the plugin and speaks to the free hosted [OpenTunnel](https://opentunnel.xyz) server. To use a tunnel of your own (Cloudflare Tunnel, ngrok, or your own OpenTunnel server), set **Public URL** to its https address and forward it to the **Remote Access Port**. Never point a tunnel at the native MCP port.

## Settings

**Edit › Project Settings › Plugins › EngineWire Remote Access.** These are yours alone: no automation call reads or writes them.

| Setting | Default | Meaning |
| --- | --- | --- |
| **Allow Remote Clients** | off | The switch in the window. Switching it off ends every connect link not used yet. |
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

---

<div align="center">

[← 🔌 Connecting Clients](Connecting-Clients) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [🧭 Using the Gateway →](Using-the-Gateway)

</div>
