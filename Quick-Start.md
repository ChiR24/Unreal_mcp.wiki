# Quick Start

Get up and running with Unreal MCP in 5 minutes!

---

## 1-Line Install

```bash
npx unreal-engine-mcp-server
```

---

## 3-Step Setup

### Step 1: Install Plugin (2 min)

1. Copy `plugins/McpAutomationBridge` to your project's `Plugins/` folder
2. Regenerate project files
3. Enable plugin in Unreal Editor

---

### Step 2: Configure MCP Client (2 min)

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

---

### Step 3: Test (1 min)

Ask your AI assistant:
```
List all assets in the /Game folder
```

---

## First Commands

### Spawn an Actor
```
Spawn a cube at location 0, 0, 100
```

### Create a Blueprint
```
Create a new Actor Blueprint called BP_MyActor in /Game/Blueprints
```

### Import Asset
```
Import the FBX file at C:/Models/character.fbx to /Game/Characters
```

---

## Next Steps

- [[Installation]] - Detailed setup guide
- [[Tools Reference]] - All available tools
- [[Configuration]] - Environment variables
- [[Troubleshooting]] - Common issues
