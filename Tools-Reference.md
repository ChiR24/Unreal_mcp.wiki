# Tools Reference

Complete reference for all **37 consolidated tools** with **2,578 actions**.

---

## 📊 Overview

Tools are organized into 6 categories:

| Category | Tools | Description |
|----------|-------|-------------|
| **Core** | 5 | Essential operations |
| **World Building** | 3 | Environment & level design |
| **Authoring** | 6 | Content creation tools |
| **Gameplay** | 8 | Game systems & mechanics |
| **Utility** | 9 | Performance, plugins, debugging |
| **Meta** | 1 | MCP configuration |

---

## 🎯 Core Tools

### `configure_tools`
MCP meta-tool for filtering visible tools by category.

```json
{
  "action": "configure",
  "categories": ["core", "authoring"]
}
```

---

### `manage_asset`
Asset management and operations.

**Actions:**
| Action | Description |
|--------|-------------|
| `list` | List assets in folder |
| `search_assets` | Search with filters |
| `import` | Import from file |
| `duplicate` | Copy existing asset |
| `rename` | Rename asset |
| `move` | Move to new path |
| `delete` | Delete asset |
| `get_asset` | Get asset details |
| `get_dependencies` | Get reference graph |
| `validate` | Validate asset |
| `fixup_redirectors` | Fix broken references |

**Example:**
```json
{
  "action": "list",
  "path": "/Game/Blueprints"
}
```

---

### `control_actor`
Actor spawning and manipulation.

**Actions:**
| Action | Description |
|--------|-------------|
| `spawn` | Spawn actor by class |
| `destroy` | Remove actor |
| `set_transform` | Update position/rotation/scale |
| `get_transform` | Read transform |
| `set_physics` | Enable/disable physics |
| `add_component` | Attach component |
| `set_tag` | Add/remove tags |
| `get_all_actors` | List actors in level |

**Example:**
```json
{
  "action": "spawn",
  "class": "/Game/Blueprints/BP_Character",
  "location": {"x": 0, "y": 0, "z": 100}
}
```

---

### `control_editor`
Editor control and utilities.

**Actions:**
| Action | Description |
|--------|-------------|
| `play_in_editor` | Start PIE session |
| `stop_play_in_editor` | Stop PIE |
| `take_screenshot` | Capture viewport |
| `set_viewport_location` | Move camera |
| `execute_console_command` | Run console command |
| `set_cvar` | Set console variable |

---

### `manage_level`
Level management and streaming.

**Actions:**
| Action | Description |
|--------|-------------|
| `load_level` | Load level |
| `save_level` | Save current level |
| `create_level` | Create new level |
| `stream_level` | Load sublevel |
| `unload_stream_level` | Unload sublevel |
| `set_world_partition` | Configure WP |

---

## 🌍 World Building

### `manage_lighting`
Lighting and post-processing.

**Actions:**
| Action | Description |
|--------|-------------|
| `spawn_light` | Create light actor |
| `set_light_intensity` | Adjust brightness |
| `set_light_color` | Change color |
| `build_lighting` | Bake lighting |
| `set_post_process` | Configure PP volume |
| `list_light_types` | Get available light types |

---

### `build_environment`
Environment and terrain.

**Actions:**
| Action | Description |
|--------|-------------|
| `sculpt_landscape` | Sculpt terrain |
| `paint_landscape_layer` | Paint layers |
| `spawn_foliage` | Place foliage |
| `create_water_body` | Add water |
| `set_weather` | Configure weather |
| `sky_atmosphere` | Setup sky |

---

### `manage_volumes`
Volumes and boundaries.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_trigger_volume` | Add trigger |
| `create_blocking_volume` | Collision blocker |
| `create_audio_volume` | Audio zone |
| `create_nav_modifier` | Navigation modifier |

---

## 🎨 Authoring Tools

### `manage_material_authoring`
Material creation and editing.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_material` | New material |
| `add_material_expression` | Add node |
| `connect_expression` | Link nodes |
| `set_material_property` | Edit property |
| `create_layer` | Landscape layer |

---

### `manage_geometry`
Procedural mesh creation.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_box` | Box mesh |
| `create_sphere` | Sphere mesh |
| `boolean_union` | CSG union |
| `extrude` | Extrude faces |
| `subdivide` | Subdivide mesh |
| `generate_collision` | Add collision |
| `generate_lods` | Create LODs |

---

### `manage_skeleton`
Skeletal mesh & rigging.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_skeleton` | New skeleton |
| `add_bone` | Add bone |
| `create_socket` | Add socket |
| `auto_skin_weights` | Auto-weight vertices |
| `create_physics_asset` | Physics setup |

---

### `manage_audio`
Audio systems.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_sound_cue` | Sound cue asset |
| `play_sound` | Play at location |
| `set_sound_mix` | Configure mix |
| `create_metasound` | MetaSound patch |
| `mw_wwise_event` | Wwise event |
| `mw_fmod_event` | FMOD event |

---

### `manage_sequence`
Sequencer cinematics.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_sequence` | New sequence |
| `add_track` | Add track |
| `add_keyframe` | Set key |
| `play_sequence` | Play cinematic |
| `mrq_render` | Movie render |
| `list_track_types` | Available tracks |

---

### `manage_widget_authoring`
UMG UI creation.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_widget` | New widget |
| `add_widget_component` | Add UI element |
| `set_binding` | Data binding |
| `create_animation` | Widget animation |

---

## 🎮 Gameplay Systems

### `animation_physics`
Animation and physics.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_anim_blueprint` | Animation BP |
| `set_ik_target` | IK target |
| `retarget_animation` | Retarget to skeleton |
| `chaos_destruction` | Destruction sim |
| `create_vehicle` | Vehicle setup |

---

### `manage_effect`
VFX and particles.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_niagara_system` | Niagara FX |
| `add_emitter` | Add emitter |
| `set_parameter` | Set Niagara param |
| `spawn_debug_shape` | Debug visualization |

---

### `manage_character`
Character systems.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_character` | Character BP |
| `set_movement_mode` | Walk/fly/swim |
| `inv_add_item` | Add inventory item |
| `inv_equip` | Equip item |

---

### `manage_combat`
Combat & weapons.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_weapon` | Weapon BP |
| `fire_projectile` | Spawn projectile |
| `apply_damage` | Deal damage |
| `melee_attack` | Melee hit |

---

### `manage_ai`
AI systems.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_ai_controller` | AI controller |
| `run_behavior_tree` | Execute BT |
| `run_eqs_query` | Environment query |
| `set_perception` | Configure senses |
| `nav_build` | Build NavMesh |

---

### `manage_networking`
Multiplayer networking.

**Actions:**
| Action | Description |
|--------|-------------|
| `replicate_actor` | Set replication |
| `call_rpc` | Remote procedure |
| `session_create` | Create game session |
| `session_join` | Join session |

---

### `manage_gameplay_systems`
Gameplay mechanics.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_checkpoint` | Save point |
| `set_objective` | Mission objective |
| `dialogue_start` | Start dialogue |

---

### `manage_gameplay_primitives`
Reusable gameplay systems.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_state_machine` | State system |
| `define_faction` | Faction setup |
| `create_zone` | Gameplay zone |
| `create_spawner` | Actor spawner |

---

## 🛠️ Utility Tools

### `manage_data`
Data management.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_data_table` | Data table |
| `create_data_asset` | Data asset |
| `save_game` | Save game state |
| `load_mod` | Load mod/UGC |

---

### `manage_build`
Build & packaging.

**Actions:**
| Action | Description |
|--------|-------------|
| `ubt_build` | Build project |
| `cook_content` | Cook for platform |
| `package_project` | Create package |
| `run_tests` | Execute tests |

---

### `manage_performance`
Profiling & optimization.

**Actions:**
| Action | Description |
|--------|-------------|
| `start_profiling` | Begin capture |
| `set_scalability` | Quality settings |
| `analyze_nanite` | Nanite stats |

---

### `manage_editor_utilities`
Editor helpers.

**Actions:**
| Action | Description |
|--------|-------------|
| `open_content_browser` | Focus CB |
| `select_actors` | Select in editor |
| `run_blueprint_util` | Execute BP tool |

---

### `manage_character_avatar`
Avatar systems.

**Actions:**
| Action | Description |
|--------|-------------|
| `create_metahuman` | MetaHuman DNA |
| `setup_groom` | Hair simulation |
| `mutable_customize` | Mutable avatar |

---

### `manage_asset_plugins`
Import plugins.

**Actions:**
| Action | Description |
|--------|-------------|
| `usd_import` | Import USD stage |
| `alembic_import` | Import ABC cache |
| `gltf_export` | Export glTF |
| `datasmith_import` | CAD import |

---

### `manage_livelink`
Motion capture.

**Actions:**
| Action | Description |
|--------|-------------|
| `add_source` | Connect source |
| `track_subject` | Track mocap |
| `face_tracking` | Face capture |

---

### `manage_xr`
XR & virtual production.

**Actions:**
| Action | Description |
|--------|-------------|
| `setup_vr` | VR configuration |
| `setup_ndisplay` | nDisplay cluster |
| `configure_dmx` | DMX lighting |

---

### `manage_accessibility`
Accessibility features.

**Actions:**
| Action | Description |
|--------|-------------|
| `set_colorblind` | Colorblind mode |
| `configure_subtitles` | Subtitle settings |
| `motor_assist` | Input assistance |

---

## 📖 Action Prefix Guide

Some tools use prefixes for categorization:

| Prefix | Meaning | Example |
|--------|---------|---------|
| `inv_` | Inventory | `inv_add_item` |
| `nav_` | Navigation | `nav_build` |
| `mrq_` | Movie Render Queue | `mrq_render` |
| `mw_` | Middleware | `mw_wwise_event` |
| `session_` | Session | `session_create` |
| `water_` | Water | `water_create_ocean` |
| `weather_` | Weather | `weather_set_rain` |

---

## 🔗 Related Pages

- [[Core Tools]] — Detailed core tool docs
- [[Authoring Tools]] — Content creation guide
- [[Gameplay Systems]] — Game mechanics reference
- [[API Documentation]] — Schema definitions
