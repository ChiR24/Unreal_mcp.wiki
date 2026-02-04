# Installation Guide

Complete setup guide for Unreal Engine MCP Server.

---

## Prerequisites

- **Node.js** 18+
- **Unreal Engine** 5.0 - 5.7
- **Git**

---

## Installation Methods

### Method 1: NPX (Recommended)

```bash
npx unreal-engine-mcp-server
```

### Method 2: Clone & Build

```bash
git clone https://github.com/ChiR24/Unreal_mcp.git
cd Unreal_mcp
npm install
npm run build
node dist/cli.js
```

---

## Plugin Setup

1. Copy `plugins/McpAutomationBridge` to your project's `Plugins/` folder
2. Regenerate project files
3. Enable the plugin in Unreal Editor
4. Restart Editor

---

## MCP Client Configuration

### Claude Desktop

Edit `claude_desktop_config.json`:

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

### Cursor

Edit `~/.cursor/mcp.json` with similar configuration.

---

## Verification

1. Start Unreal Editor with plugin enabled
2. Run MCP server
3. Ask AI: "List assets in /Game folder"

---

## See Also

- [[Tools Reference]] - Available tools
- [[Configuration]] - Settings
- [[Troubleshooting]] - Common issues
