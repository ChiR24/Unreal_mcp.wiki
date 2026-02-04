# FAQ & Troubleshooting

Frequently asked questions and common issues.

---

## ❓ General Questions

### What is Unreal MCP?

Unreal MCP is a **Model Context Protocol (MCP) server** that lets AI assistants like Claude control Unreal Engine through a native C++ plugin. It exposes 37 tools with 2,578 actions for automation.

---

### Which Unreal Engine versions are supported?

| Version | Status |
|---------|--------|
| UE 5.7 | ✅ Fully supported & tested |
| UE 5.6 | ⚠️ Experimental support |
| UE 5.5 | ⚠️ May work, not tested |
| UE 5.0-5.4 | ⚠️ Compatibility not guaranteed |

**Recommendation:** Use UE 5.7 for best results.

---

### Do I need to know C++ to use this?

**No!** The MCP server handles all C++ communication. You interact through natural language with your AI assistant.

---

### Is this free to use?

**Yes!** Unreal MCP is open-source under the MIT License. Free for personal and commercial use.

---

## 🚀 Installation Issues

### "Connection refused" error

**Problem:** Server can't connect to Unreal Editor.

**Solutions:**
1. ✅ Ensure Unreal Editor is running
2. ✅ Enable the MCP Automation Bridge plugin
3. ✅ Check Windows Firewall isn't blocking port 8091
4. ✅ Verify `UE_PROJECT_PATH` is correct

```bash
# Test connection manually
telnet localhost 8091
```

---

### "Port already in use" error

**Problem:** Another process is using the default port.

**Solution:** Change the port in your config:

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["unreal-engine-mcp-server"],
      "env": {
        "UE_PROJECT_PATH": "C:/Projects/MyGame",
        "MCP_AUTOMATION_PORT": "8092"
      }
    }
  }
}
```

---

### Plugin build errors

**Problem:** C++ compilation fails.

**Solutions:**
1. Delete `Intermediate` and `Binaries` folders
2. Regenerate project files
3. Ensure you're using UE 5.7
4. Check that all required plugins are enabled

```bash
# Clean rebuild steps
rm -rf Intermediate Binaries
# Right-click .uproject → Generate Visual Studio files
```

---

### "Module not found" errors

**Problem:** Node.js can't find modules.

**Solution:**

```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
npm run build
```

---

## 🔧 Configuration Issues

### Environment variables not working

**Problem:** Settings aren't being applied.

**Solutions:**
- Ensure variables are set **before** starting the MCP server
- On Windows, use `set` not `export`
- Restart your MCP client (Claude Desktop/Cursor) after changes

```bash
# Windows
set UE_PROJECT_PATH=C:\Projects\MyGame
set LOG_LEVEL=debug

# Linux/Mac  
export UE_PROJECT_PATH=/home/user/projects/MyGame
export LOG_LEVEL=debug
```

---

### Wrong project path

**Problem:** Commands affect wrong project.

**Solution:** Always set `UE_PROJECT_PATH` to your **.uproject** folder:

```bash
# ✅ Correct
UE_PROJECT_PATH=C:\Projects\MyGame

# ❌ Wrong
UE_PROJECT_PATH=C:\Projects\MyGame\Content
```

---

## 🐛 Runtime Issues

### "Tool not found" error

**Problem:** AI tries to use a tool that doesn't exist.

**Solutions:**
1. Check tool name spelling
2. Verify the tool is enabled in your config
3. Update to latest MCP version

---

### "Action not found" error

**Problem:** Tool exists but action doesn't.

**Solutions:**
1. Check action name in [[Tools Reference]]
2. Some actions require specific plugins to be enabled
3. Verify you're using the correct tool (e.g., `manage_asset` not `manage_assets`)

---

### Slow response times

**Problem:** Commands take too long.

**Solutions:**

```bash
# Disable WASM if causing issues
set WASM_ENABLED=false

# Increase timeout for large operations
set MCP_AUTOMATION_REQUEST_TIMEOUT_MS=300000

# Reduce cache TTL for fresher data
set ASSET_LIST_TTL_MS=5000
```

---

### Assets not appearing

**Problem:** `list` or `search` returns empty.

**Solutions:**
1. Wait for Asset Registry to finish scanning
2. Use correct path format: `/Game/` not `/Content/`
3. Clear cache: restart MCP server
4. Check `UE_PROJECT_PATH` points to correct project

---

## 🎮 Unreal Editor Issues

### Plugin not showing in Editor

**Problem:** MCP Automation Bridge not in plugin list.

**Solutions:**
1. Ensure plugin is in correct folder: `YourProject/Plugins/McpAutomationBridge/`
2. Delete `Intermediate` folder
3. Regenerate project files
4. Restart Unreal Editor

---

### "Failed to load module" error

**Problem:** Plugin compiled for wrong UE version.

**Solution:**

```bash
# Clean and rebuild
rm -rf Plugins/McpAutomationBridge/Intermediate
rm -rf Plugins/McpAutomationBridge/Binaries
# Regenerate project files
# Build in Visual Studio/Rider
```

---

### Commands work in PIE but not in Editor

**Problem:** Some actions require specific context.

**Solution:** Check if the action requires:
- A level to be loaded
- PIE session to be active
- Specific plugin to be enabled

---

## 💡 Usage Questions

### How do I spawn an actor?

```
AI: Spawn a cube at location 0,0,100
```

Or manually:
```json
{
  "tool": "control_actor",
  "action": "spawn",
  "class": "/Script/Engine.StaticMeshActor",
  "location": {"x": 0, "y": 0, "z": 100}
}
```

---

### How do I import assets?

```
AI: Import the FBX file at C:/Models/character.fbx into /Game/Characters
```

---

### How do I create a Blueprint?

```
AI: Create a new Actor Blueprint called BP_MyActor in /Game/Blueprints
```

---

### Can I use this in a packaged game?

**Not currently.** The MCP plugin requires the Unreal Editor. It's designed for:
- Editor automation
- Content creation workflows
- Development tools
- Not runtime/production use

---

## 🔐 Security Questions

### Is it safe to use?

**Yes, with caveats:**
- ✅ Only runs on localhost by default
- ✅ Dangerous commands are blocked
- ✅ Path traversal is prevented
- ⚠️ Don't expose WebSocket to internet
- ⚠️ Review AI actions before confirming

---

### What commands are blocked?

Dangerous console commands are filtered:
- `quit`, `exit` — Editor shutdown
- `crash` — Force crash
- Shell execution attempts
- File system escape attempts

See `src/utils/command-validator.ts` for full list.

---

## 📊 Performance Questions

### Why is it slow?

Common causes:
1. Large asset libraries
2. First-time Asset Registry scan
3. Complex Blueprint compilation
4. Network latency (if remote)

**Optimization tips:**
- Enable asset caching
- Use WASM acceleration
- Limit search scopes
- Increase timeout for heavy operations

---

### Memory usage is high

**Normal:** The MCP server caches:
- Asset lists (10s TTL)
- Tool schemas
- Connection state

**If excessive:**
```bash
# Reduce cache duration
set ASSET_LIST_TTL_MS=5000

# Disable GraphQL if not needed
set GRAPHQL_ENABLED=false
```

---

## 🔄 Update Questions

### How do I update?

**NPX users:** Automatic with `npx`

**Clone users:**
```bash
git pull origin main
npm install
npm run build
```

**Plugin users:**
1. Download latest release
2. Copy new plugin files
3. Regenerate project files
4. Rebuild

---

### Breaking changes?

Check [CHANGELOG](https://github.com/ChiR24/Unreal_mcp/blob/main/CHANGELOG.md) before updating.

Major versions (0.x → 0.y) may have breaking changes.

---

## 🆘 Still Need Help?

1. 📚 Check [[Documentation]]
2. 💬 Ask in [Discussions](https://github.com/ChiR24/Unreal_mcp/discussions)
3. 🐛 Report [Issues](https://github.com/ChiR24/Unreal_mcp/issues)
4. 🗺️ Check [Project Board](https://github.com/users/ChiR24/projects/3)

---

## 📋 Quick Diagnostic Commands

```bash
# Check Node version
node --version  # Should be 18+

# Check installation
npx unreal-engine-mcp-server --version

# Test connection
curl http://localhost:8091/health

# View logs
tail -f ~/.mcp/unreal-engine.log
```

---

## 🔗 Related Pages

- [[Installation]] — Setup guide
- [[Configuration]] — Environment variables
- [[Tools Reference]] — All available tools
- [[Troubleshooting]] — Advanced debugging
