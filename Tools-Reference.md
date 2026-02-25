# Tools Reference

Complete reference for all **36 MCP tools**.

---

## Quick Overview

| Category | Tools |
|----------|-------|
| **Core** | 8 tools |
| **World Building** | 6 tools |
| **Animation & Physics** | 3 tools |
| **Visuals & Effects** | 6 tools |
| **Audio & Input** | 2 tools |
| **Gameplay Systems** | 8 tools |
| **Networking & Sessions** | 3 tools |

---

## Core Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `manage_asset` | Asset management | `list`, `import`, `duplicate`, `rename`, `delete`, `create_material` |
| `control_actor` | Actor spawning/manipulation | `spawn`, `delete`, `set_transform`, `add_component`, `add_tag` |
| `control_editor` | Editor control | `start_pie`, `stop_pie`, `take_screenshot`, `set_camera` |
| `manage_level` | Level operations | `load`, `save`, `create`, `get_current` |
| `system_control` | Build & system | `run_ubt`, `run_tests`, `get_logs` |
| `inspect` | Object introspection | `get_properties`, `get_details`, `list_actors` |
| `manage_pipeline` | Build automation | `run_ubt`, `list_categories`, `get_status` |
| `manage_tools` | Tool management | `list_tools`, `enable_tools`, `disable_tools` |

---

## World Building Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `manage_lighting` | Lighting control | `spawn_light`, `list_light_types`, `build_lighting` |
| `manage_level_structure` | Level streaming | `create_sublevel`, `add_data_layer`, `set_streaming_state` |
| `manage_volumes` | Volume creation | `spawn_volume`, `list_volume_types` |
| `manage_navigation` | NavMesh control | `build_navmesh`, `add_nav_modifier` |
| `build_environment` | Landscape/foliage | `create_landscape`, `spawn_foliage` |
| `manage_splines` | Spline operations | `create_spline`, `add_spline_point` |

---

## Animation & Physics Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `animation_physics` | Animation systems | `create_animation_bp`, `create_blend_space`, `create_control_rig` |
| `manage_skeleton` | Skeleton/physics assets | `create_socket`, `create_physics_asset` |
| `manage_geometry` | Procedural geometry | `create_box`, `create_sphere`, `create_cylinder`, `export_mesh` |

---

## Visuals & Effects Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `manage_effect` | Niagara/particles | `spawn_niagara`, `create_niagara_system` |
| `manage_material_authoring` | Material creation | `create_material`, `add_material_node`, `connect_material_pins` |
| `manage_texture` | Texture operations | `create_texture`, `import_texture` |
| `manage_blueprint` | Blueprint editing | `create`, `add_component`, `add_variable`, `add_function` |
| `manage_sequence` | Sequencer control | `create`, `add_track`, `add_keyframe`, `play` |
| `manage_performance` | Performance profiling | `start_profiler`, `stop_profiler`, `get_stats` |

---

## Audio & Input Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `manage_audio` | Audio operations | `create_sound_cue`, `create_metasound`, `spawn_audio` |
| `manage_input` | Input system | `create_input_action`, `create_input_context` |

---

## Gameplay Systems Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `manage_behavior_tree` | Behavior Trees | `create_bt`, `add_bt_node` |
| `manage_ai` | AI systems | `create_ai_controller`, `create_eqs_query`, `create_state_tree` |
| `manage_gas` | Gameplay Ability System | `create_ability`, `create_effect`, `create_attribute_set` |
| `manage_character` | Character creation | `create_character`, `configure_movement` |
| `manage_combat` | Combat systems | `create_weapon`, `create_projectile` |
| `manage_inventory` | Inventory systems | `create_item`, `create_inventory_component` |
| `manage_interaction` | Interaction systems | `create_interactable`, `create_trigger` |
| `manage_widget_authoring` | UMG widgets | `create_widget`, `add_widget_component` |

---

## Networking & Sessions Tools

| Tool | Description | Key Actions |
|------|-------------|-------------|
| `manage_networking` | Networking control | `configure_replication`, `create_rpc` |
| `manage_game_framework` | Game framework | `create_game_mode`, `create_player_controller`, `create_game_state` |
| `manage_sessions` | Session management | `create_session`, `find_sessions`, `join_session` |

---

## Example Usage

Ask your AI assistant directly:

| Task | What to Ask |
|------|-------------|
| Spawn actor | "Spawn a cube at 0, 0, 100" |
| Create Blueprint | "Create an Actor Blueprint called BP_Enemy in /Game" |
| Add light | "Spawn a point light at 100, 200, 300" |
| Import asset | "Import C:/Models/hero.fbx to /Game/Characters" |
| Create material | "Create a material called M_Glow in /Game/Materials" |
| Take screenshot | "Take a screenshot of the viewport" |
| List assets | "List all assets in /Game/Characters" |

---

## Required Plugins

Some tools require additional UE plugins:

| Tool | Required Plugin |
|------|-----------------|
| `manage_sequence` | Level Sequence Editor |
| `animation_physics` | Control Rig |
| `manage_geometry` | GeometryScripting |
| `manage_behavior_tree` | Behavior Tree Editor |
| `manage_gas` | Gameplay Abilities |
| `manage_audio` (MetaSounds) | MetaSound |
| `manage_ai` (State Trees) | StateTree |

---

## See Also

- [Quick Start](Quick-Start) - Get started fast
- [Configuration](Configuration) - All settings
- [Troubleshooting](Troubleshooting) - Common issues
