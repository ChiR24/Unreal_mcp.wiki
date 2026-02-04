# Core Tools

Essential tools for Unreal Engine automation.

---

## Overview

Core tools provide fundamental operations for:
- Asset management
- Actor control
- Editor operations
- Level management

---

## `manage_asset`

Asset management and operations.

**Common Actions:**
- `list` - List assets in folder
- `import` - Import files
- `duplicate` - Copy assets
- `rename` - Rename assets
- `delete` - Remove assets
- `get_dependencies` - Get reference graph

**Example:**
```json
{
  "action": "list",
  "path": "/Game/Blueprints"
}
```

---

## `control_actor`

Actor spawning and manipulation.

**Common Actions:**
- `spawn` - Create actor
- `destroy` - Remove actor
- `set_transform` - Update position/rotation/scale
- `add_component` - Attach components
- `set_tag` - Manage tags

**Example:**
```json
{
  "action": "spawn",
  "class": "/Script/Engine.StaticMeshActor",
  "location": {"x": 0, "y": 0, "z": 100}
}
```

---

## `control_editor`

Editor control and utilities.

**Common Actions:**
- `play_in_editor` - Start PIE
- `stop_play_in_editor` - Stop PIE
- `take_screenshot` - Capture viewport
- `execute_console_command` - Run commands

---

## `manage_level`

Level management and streaming.

**Common Actions:**
- `load_level` - Load level
- `save_level` - Save current level
- `create_level` - Create new level
- `stream_level` - Load sublevel

---

## See Also

- [[Tools Reference]] - Complete tool list
- [[Installation]] - Setup guide
- [[Quick Start]] - Get started in 5 minutes
