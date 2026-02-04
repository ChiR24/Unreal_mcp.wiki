# Unreal MCP Wiki

Welcome to the **Unreal Engine MCP Server** documentation wiki! 🎮

## What is Unreal MCP?

A comprehensive **Model Context Protocol (MCP) server** that enables AI assistants to control Unreal Engine through a native C++ Automation Bridge plugin.

**Built with:** TypeScript • C++ • Rust (WebAssembly)

---

## 🚀 Quick Links

| Link | Description |
|------|-------------|
| [[Installation]] | Get started in 5 minutes |
| [[Tools Reference]] | Browse all 37 tools & 2,578 actions |
| [[Configuration]] | Environment variables & settings |
| [[Architecture]] | How it works under the hood |
| [[Contributing]] | Join the development |
| [[FAQ]] | Common questions & solutions |

---

## ✨ Key Features

### 🎯 Core Capabilities
- **Asset Management** — Import, create, organize assets
- **Actor Control** — Spawn, transform, physics simulation
- **Blueprint Editing** — Graph manipulation, SCS, nodes
- **Level Management** — Streaming, World Partition, HLOD

### 🎨 Content Creation
- **Animation & Physics** — Animation BPs, Control Rig, IK
- **Visual Effects** — Niagara particles, GPU simulations
- **Sequencer** — Cinematics, keyframes, MRQ renders
- **Audio** — MetaSounds, Wwise/FMOD middleware

### 🎮 Gameplay Systems
- **AI** — Behavior Trees, EQS, State Trees
- **GAS** — Gameplay Ability System
- **Networking** — Replication, RPCs, sessions
- **UI** — UMG widgets, HUDs, bindings

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| **Tools** | 37 consolidated |
| **Actions** | 2,578 total |
| **Engine Support** | UE 5.0 - 5.7 |
| **Languages** | TypeScript, C++, Rust |
| **License** | MIT |

---

## 🏗️ Architecture Overview

```
┌─────────────────┐     WebSocket      ┌──────────────────┐
│   MCP Client    │ ◄────────────────► │   UE5 Plugin     │
│  (Claude/Cursor)│    (JSON-RPC)      │ (C++ Automation) │
└─────────────────┘                    └──────────────────┘
         │                                      │
         ▼                                      ▼
┌─────────────────┐                    ┌──────────────────┐
│  TypeScript     │                    │  Unreal Engine   │
│  MCP Server     │                    │  Editor / Game   │
└─────────────────┘                    └──────────────────┘
```

---

## 🎬 Getting Started

### 1-Line Install (NPX)
```bash
npx unreal-engine-mcp-server
```

### Or Clone & Build
```bash
git clone https://github.com/ChiR24/Unreal_mcp.git
cd Unreal_mcp
npm install && npm run build
```

👉 See [[Installation]] for full setup guide.

---

## 📚 Documentation Structure

- **[[Installation]]** — Prerequisites, setup, configuration
- **[[Tools Reference]]** — Complete API documentation
- **[[Configuration]]** — Environment variables, ports, settings
- **[[Architecture]]** — Technical deep-dive
- **[[Contributing]]** — Development guide, coding standards
- **[[FAQ]]** — Troubleshooting & common issues
- **[[Roadmap]]** — Development phases & future plans

---

## 🤝 Community

- 💬 [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions) — Ask questions, share ideas
- 🐛 [Issues](https://github.com/ChiR24/Unreal_mcp/issues) — Report bugs
- 🗺️ [Project Board](https://github.com/users/ChiR24/projects/3) — Track development

---

## 📦 Latest Release

**v0.5.13** — February 2, 2026

See [CHANGELOG](https://github.com/ChiR24/Unreal_mcp/blob/main/CHANGELOG.md) for details.

---

<div align="center">

**[Get Started →](Installation)**

</div>
