# FAQ

Frequently asked questions about Unreal MCP.

---

## General Questions

### What is Unreal MCP?

A Model Context Protocol (MCP) server that lets AI assistants control Unreal Engine through a native C++ plugin.

### Which Unreal Engine versions are supported?

- UE 5.7: Fully supported
- UE 5.6: Experimental
- UE 5.0-5.5: May work, not tested

### Do I need to know C++?

No! The MCP server handles all C++ communication. You interact through natural language.

### Is this free?

Yes! Open-source under MIT License.

---

## Installation Questions

### Where do I set UE_PROJECT_PATH?

Set it as an environment variable pointing to your .uproject folder:

```bash
# Windows
set UE_PROJECT_PATH=C:\Projects\MyGame

# Linux/Mac
export UE_PROJECT_PATH=/home/user/projects/MyGame
```

### Plugin not showing in Editor?

1. Ensure plugin is in `YourProject/Plugins/McpAutomationBridge/`
2. Delete `Intermediate` folder
3. Regenerate project files
4. Restart Unreal Editor

---

## Usage Questions

### How do I spawn an actor?

```
Spawn a point light at location 0, 0, 500
```

### How do I import assets?

```
Import the FBX file at C:/Models/character.fbx into /Game/Characters
```

### Can I use this in a packaged game?

No. The MCP plugin requires the Unreal Editor.

---

## See Also

- [[Installation]] - Setup guide
- [[Troubleshooting]] - Common issues
- [[Tools Reference]] - Available tools
