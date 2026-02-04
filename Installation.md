# Installation Guide

Complete setup guide for Unreal Engine MCP Server. ⏱️ *Takes ~10 minutes*

---

## 📋 Prerequisites

| Requirement | Version | Notes |
|------------|---------|-------|
| **Node.js** | 18+ | LTS recommended |
| **Unreal Engine** | 5.0 - 5.7 | 5.7 fully tested |
| **Git** | Any | For cloning |

---

## 🚀 Installation Methods

### Method 1: NPX (Recommended) ⚡

Fastest way to get started — no cloning required.

```bash
# Install and run
npx unreal-engine-mcp-server
```

**Pros:**
- Always latest version
- No build step
- Automatic updates

**Cons:**
- Requires internet connection
- Less control over source

---

### Method 2: Clone & Build 🔧

Full source access for customization and development.

```bash
# 1. Clone repository
git clone https://github.com/ChiR24/Unreal_mcp.git
cd Unreal_mcp

# 2. Install dependencies
npm install

# 3. Build TypeScript + optional WASM
npm run build

# 4. Start server
node dist/cli.js
```

**Pros:**
- Full source access
- Can modify and extend
- Offline capability

**Cons:**
- Requires build step
- Manual updates

---

## 🔌 Step 2: Install Unreal Plugin

The MCP Automation Bridge plugin is included in the repository.

### Option A: Copy Plugin Folder

```
Source: Unreal_mcp/plugins/McpAutomationBridge/
Target: YourUnrealProject/Plugins/McpAutomationBridge/
```

Then regenerate project files:
- **Windows:** Right-click `.uproject` → "Generate Visual Studio project files"
- **Linux/Mac:** Use UnrealBuildTool (UBT)

---

### Option B: Add via Editor

1. Open Unreal Editor
2. Go to **Edit → Plugins**
3. Click **Add** button
4. Browse to `Unreal_mcp/plugins/`
5. Select `McpAutomationBridge` folder
6. Restart Editor

---

## 🔧 Step 3: Enable Required Plugins

Enable these plugins in **Edit → Plugins**, then restart:

### Required
| Plugin | Purpose |
|--------|---------|
| **MCP Automation Bridge** | All MCP operations |
| **Editor Scripting Utilities** | Asset/Actor subsystems |

### Feature-Specific
| Plugin | Required For |
|--------|--------------|
| **Sequencer** | Cinematics tools |
| **Level Sequence Editor** | `manage_sequence` |
| **Control Rig** | `animation_physics` |
| **Subobject Data Interface** | Blueprint components (UE 5.7+) |
| **Geometry Script** | `manage_geometry` |
| **PCG** | Procedural content |

### Optional Plugins
| Plugin | Required For |
|--------|--------------|
| **Water** | Water environments |
| **Live Link** | Motion capture |
| **USD Importer** | USD stage operations |
| **Alembic Importer** | Geometry caches |
| **glTF Exporter** | glTF/GLB export |
| **Datasmith** | CAD import |

---

## ⚙️ Step 4: Configure MCP Client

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

**Config locations:**
- **Windows:** `%APPDATA%/Claude/claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

---

### Cursor

Edit `~/.cursor/mcp.json`:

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

### Using Local Build

If you cloned the repo, use:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "node",
      "args": ["C:/path/to/Unreal_mcp/dist/cli.js"],
      "env": {
        "UE_PROJECT_PATH": "C:/Path/To/YourProject",
        "MCP_AUTOMATION_PORT": "8091"
      }
    }
  }
}
```

---

## ✅ Verification

### 1. Test Server

```bash
# Run server
npx unreal-engine-mcp-server

# Should output:
# [INFO] Unreal MCP Server starting...
# [INFO] Connecting to automation bridge...
```

### 2. Test Connection

In Unreal Editor with plugin enabled:
1. Check **Window → Developer Tools → Output Log**
2. Look for: `[MCP] Automation Bridge listening on port 8091`

### 3. Test Tool

Ask your AI assistant:
```
List all assets in /Game folder
```

Should return asset list from your project.

---

## 🐛 Common Issues

| Issue | Solution |
|-------|----------|
| "Connection refused" | Ensure Unreal Editor is running with plugin enabled |
| "Port already in use" | Change `MCP_AUTOMATION_PORT` in config |
| "Plugin not found" | Regenerate project files after copying plugin |
| "Build errors" | Check UE version compatibility (5.7 recommended) |

See [[Troubleshooting]] for more solutions.

---

## 🎯 Next Steps

- [[Quick Start]] — Your first MCP commands
- [[Tools Reference]] — Explore all available tools
- [[Configuration]] — Customize settings

---

## 📚 Related Pages

- [[Configuration]] — Environment variables
- [[Architecture]] — How it works
- [[FAQ]] — Common questions
