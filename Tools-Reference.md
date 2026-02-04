# Tools Reference

Available tools in Unreal MCP (Main Branch).

---

## Core Tools

### `manage_pipeline`
Filter and configure visible tool categories.

**Actions:**
- `list_categories` - Show available categories
- `set_categories` - Enable specific categories
- `get_status` - Current configuration

---

### `manage_asset`
Asset management and material editing.

**Actions:**
- `list` - List assets in folder
- `import` - Import files
- `duplicate` - Copy assets
- `rename` - Rename assets
- `delete` - Remove assets
- `create_material` - Create materials
- `add_material_node` - Edit material graphs
- `connect_material_pins` - Link nodes
- `generate_lods` - Create LODs

---

### `control_actor`
Actor spawning and manipulation.

**Actions:**
- `spawn` - Create actors
- `delete` - Remove actors
- `set_transform` - Update position/rotation/scale
- `add_component` - Attach components
- `add_tag` - Manage tags

---

## Authoring Tools

### `manage_blueprint`
Blueprint creation and editing.

**Actions:**
- `create` - Create Blueprints
- `add_component` - Add SCS components
- `add_variable` - Create variables
- `add_function` - Add functions
- `create_node` - Add graph nodes
- `connect_pins` - Link nodes

---

### `manage_sequence`
Sequencer and cinematics.

**Actions:**
- `create` - Create sequences
- `add_track` - Add tracks
- `add_keyframe` - Set keyframes
- `play` - Play sequences

---

## World Tools

### `manage_level`
Level management.

**Actions:**
- `load` - Load levels
- `save` - Save levels
- `create` - Create new levels

---

### `manage_lighting`
Lighting control.

**Actions:**
- `spawn_light` - Create lights
- `set_intensity` - Adjust brightness
- `build` - Bake lighting

---

## Configuration

See [[Configuration]] for environment variables and settings.

---

## Troubleshooting

See [[Troubleshooting]] for common issues.
