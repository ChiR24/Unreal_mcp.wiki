# Unreal Engine MCP Server

Unreal Engine MCP Server connects AI assistants to a running Unreal Editor through the [Model Context Protocol](https://modelcontextprotocol.io). Claude Code, Claude Desktop, Cursor, VS Code and any other MCP client can then inspect and change your project: place and arrange actors, write Blueprints and their graphs, build UMG widgets, author materials, Niagara systems, sequences and sounds, run Play-In-Editor sessions and take screenshots to check the result.

It comes in two parts:

- **MCP Automation Bridge**: an editor-only C++ plugin that does the work inside Unreal. It can also serve MCP itself over HTTP, with no Node.js involved.
- **`unreal-engine-mcp-server`**: an optional Node.js server for clients that talk to MCP servers over stdio. It forwards every call to the plugin over a local WebSocket.

## Which version this wiki covers

| Release line | Status | Install | What the client sees |
| --- | --- | --- | --- |
| **0.6** (this wiki) | Beta. The `dev` branch, which is the repository's default branch | `unreal-engine-mcp-server@beta` (0.6.0-beta-b) and the matching plugin | One tool, `unreal`, with four operations: `search`, `describe`, `execute`, `configure` |
| 0.5.30 | Previous stable release | `unreal-engine-mcp-server` (npm `latest`) and the v0.5.30 plugin | 23 separate tools (`manage_asset`, `control_actor`, ...) |

Moving from 0.5.x? Read [Upgrading](Upgrading) first. The main change is that direct tool calls now go through the `unreal` tool.

## How it fits together

```mermaid
flowchart LR
    C["AI client<br/>(Claude Code, Cursor, VS Code, ...)"]
    S["unreal-engine-mcp-server<br/>(Node.js, stdio)"]
    subgraph UE["Unreal Editor"]
        P["MCP Automation Bridge plugin"]
        E["Editor APIs<br/>(game thread)"]
        P --> E
    end
    C -- "Streamable HTTP<br/>http://127.0.0.1:3000/mcp" --> P
    C -- "stdio" --> S
    S -- "WebSocket<br/>ws://127.0.0.1:8090" --> P
```

- Both routes reach the same plugin and expose the same single `unreal` tool. Pick one per client; see [Connecting Clients](Connecting-Clients).
- Everything listens on `127.0.0.1` only and requires a capability token unless you change it. See [Security](Security).
- Requests run on the editor's game thread through a queue, so the editor stays in charge of when work happens.

## What the assistant can do

Nearly 400 capabilities, grouped into 23 internal tools. The assistant finds them by searching in plain words ("spawn actor", "add variable blueprint", "save level"), so nobody has to learn the names.

| Area | Examples |
| --- | --- |
| Actors and levels | Spawn one actor or hundreds in one call, transform, attach, tag, audit placement for sunk or floating actors, load and save levels, streaming, World Partition, volumes |
| Blueprints and UI | Create Blueprints, components, variables and functions; build whole event graphs in one batch; create and lay out UMG widgets, bind events, preview a widget as an image |
| Assets | Import, duplicate, rename, move and delete; materials and material instances; procedural textures; data tables, structs and enums; dependency analysis |
| Visuals | Lighting, landscapes, foliage, Niagara systems, post process, Geometry Script meshes, PCG graphs |
| Gameplay | Characters and movement, animation Blueprints and state machines, Gameplay Ability System, AI (Behavior Trees, EQS, State Trees, Smart Objects), inventory, interaction, networking and game framework classes, Enhanced Input |
| Media | Sound Cues, MetaSounds, audio components; Level Sequences, cameras, Movie Render Queue, Take Recorder |
| Editor and system | Play-In-Editor with synthetic input (the real mouse is not touched), screenshots, viewport camera, console commands, CVars, logs, profiling, Python, build tools |

The full, always-current list is the generated [Action Reference](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/action-reference.generated.md). [Tools Reference](Tools-Reference) explains how it is organized.

## Start here

1. [Quick Start](Quick-Start): a first working setup in about ten minutes.
2. [Installation](Installation): every way to install the plugin, required engine plugins, and build problems.
3. [Connecting Clients](Connecting-Clients): configuration for Claude Code, Claude Desktop, Cursor, VS Code and others.
4. [Using the Gateway](Using-the-Gateway): how the `unreal` tool works, with real requests and replies.

## Reference

- [Tools Reference](Tools-Reference): the 23 internal tools, capability families, and which engine plugins each needs.
- [Configuration](Configuration): plugin settings and environment variables.
- [Security](Security): capability tokens, LAN access, scopes, consent, and what is blocked.
- [Resources and Prompts](Resources-and-Prompts): the MCP resources, prompts, completions and protocol versions.
- [Troubleshooting](Troubleshooting) and [FAQ](FAQ).
- [Development](Development): building from source, tests, and adding a capability.

## Links

| | |
| --- | --- |
| Repository | https://github.com/ChiR24/Unreal_mcp |
| Releases | https://github.com/ChiR24/Unreal_mcp/releases |
| npm package | https://www.npmjs.com/package/unreal-engine-mcp-server |
| MCP Registry | `io.github.ChiR24/unreal-engine-mcp` |
| Issues | https://github.com/ChiR24/Unreal_mcp/issues |
| Discussions | https://github.com/ChiR24/Unreal_mcp/discussions |
| Changelog | https://github.com/ChiR24/Unreal_mcp/blob/dev/CHANGELOG.md |

MIT licensed.
