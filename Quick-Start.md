# Quick Start Guide

Get up and running with Unreal MCP in **5 minutes**! 🚀

---

## ⚡ One-Line Install

```bash
npx unreal-engine-mcp-server
```

That's it! The server will start and wait for Unreal Engine connection.

---

## 🎯 3-Step Quick Setup

### Step 1: Install Plugin (2 min)

1. Download the [latest release](https://github.com/ChiR24/Unreal_mcp/releases)
2. Copy `plugins/McpAutomationBridge` to your project's `Plugins/` folder
3. Regenerate project files (right-click `.uproject` → Generate files)

---

### Step 2: Enable Plugin (1 min)

1. Open Unreal Editor
2. Go to **Edit → Plugins**
3. Find **MCP Automation Bridge** and enable it
4. Restart Editor when prompted

---

### Step 3: Configure MCP Client (2 min)

**Claude Desktop:**

Edit `%APPDATA%/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["unreal-engine-mcp-server"],
      "env": {
        "UE_PROJECT_PATH": "C:/Path/To/YourProject"
      }
    }
  }
}
```

Restart Claude Desktop.

---

## ✅ Verify Installation

### 1. Check Server

You should see in terminal:
```
[INFO] Unreal MCP Server starting...
[INFO] Connecting to automation bridge...
[INFO] Connected to Unreal Editor
```

---

### 2. Test with AI

Ask your AI assistant:
```
List all assets in the /Game folder
```

Expected response:
```
Here are the assets in /Game:
- BP_Player (Blueprint)
- SM_Cube (Static Mesh)
- T_Ground (Texture)
...
```

---

### 3. Test Editor Control

Try:
```
Take a screenshot of the current viewport
```

Should save a screenshot to your project folder.

---

## 🎮 Your First Commands

### Spawn an Actor

```
Spawn a point light at location 0, 0, 500
```

---

### Create a Blueprint

```
Create a new Actor Blueprint called BP_MyActor in /Game/Blueprints
```

---

### Import an Asset

```
Import the FBX file at C:/Models/character.fbx to /Game/Characters
```

---

### Control the Editor

```
Start Play in Editor mode
```

---

## 📚 Next Steps

Now that you're set up:

1. [[Tools Reference]] — Explore all 37 tools
2. [[Configuration]] — Customize settings
3. [[FAQ]] — Common questions
4. [[Architecture]] — How it works

---

## 🆘 Need Help?

- 📖 Full guide: [[Installation]]
- 💬 [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions)
- 🐛 [Issues](https://github.com/ChiR24/Unreal_mcp/issues)

---

<div align="center">

**Happy Automating!** 🎉

</div>
