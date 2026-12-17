<p align="center"><img src="assets/headers/Tools-Reference.svg" alt="Use it · Tools Reference: everything the editor can do" width="100%"></p>

What the server can do, and how it's organized. You never need this page to use it, because `search` finds capabilities from plain words. It's here to show what exists and where.

The catalog holds **453 capabilities** (in 0.6.0), organized three ways:

| | Layer | Example | Used for |
| :---: | --- | --- | --- |
| 🧰 | **Internal tools**: 23 of them | `manage_asset`, `control_actor` | Routing requests to the plugin. Old `{tool, action}` names still resolve through them. |
| 🗂️ | **Domains and families**: 41 domains | `actor`, `widget`, `material` | How `describe` browses the catalog |
| 🔹 | **Capabilities**: 453 | `control_actor.spawn`, `texture.create_texture` | What you search for, describe and execute |

> [!TIP]
> The full list, with each capability's effect, required scope and consent, is the generated **[Action Reference](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.0/docs/action-reference.generated.md)** of the 0.6.0 release. It is rebuilt from the same records the gateway validates against, so it matches its release exactly; [`dev`'s copy](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/action-reference.generated.md) lists what the next release adds.

```mermaid
mindmap
  root((unreal))
    Core
      manage_asset
      manage_blueprint
      control_actor
      control_editor
      manage_level
      system_control
      inspect
      manage_tools
    World
      build_environment
      manage_level_structure
      manage_geometry
      manage_pcg
    Gameplay
      animation_physics
      manage_character
      manage_combat
      manage_effect
      manage_gas
      manage_ai
      manage_inventory
      manage_interaction
    Utility
      manage_audio
      manage_sequence
      manage_networking
```

## 🧱 Core

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `manage_asset` | 50 | Assets and folders: import, export, move, rename, duplicate, delete. Materials, material graphs and instances; procedural textures and render targets; data tables, structs, enums; metadata, dependencies, source control, Fab. | `import` `move` `create_material` `add_material_node` `create_material_instance` `create_data_table` `source_control_checkout` |
| `manage_blueprint` | 37 | Blueprints, components, variables, functions, event graphs (node by node or a whole graph in one batch), compiling. UMG widgets: layout, fonts, bindings, animations, previews. | `create` `add_variable` `add_scs_component` `build_graph` `edit_graph` `compile` `create_widget_blueprint` `bind_text` `preview_widget` |
| `control_actor` | 29 | Spawning (single, batch, rows and grids), transforms, attachment, components, materials, tags, outliner folders, collision, visibility, calling actor functions, placement audits | `spawn` `set_transform` `attach` `add_component` `set_material` `find_by_tag` `audit_placement` `call_actor_function` |
| `control_editor` | 26 | Play-In-Editor, synthetic input, game speed, screenshots, viewport camera and view modes, bookmarks, opening assets, saving, undo and redo, editor preferences, restarting the editor; Epic's editor toolsets on UE 5.8 | `play` `simulate_input` `set_game_speed` `screenshot` `set_camera` `open_asset` `save_all` `undo` `restart_editor` `call_editor_tool` |
| `manage_level` | 19 | Create, load, save, duplicate, import and export levels; sublevels and streaming; world settings; lighting builds; validation | `load` `save` `create_level` `add_sublevel` `stream` `get_summary` `validate_level` |
| `system_control` | 33 | Console commands, logs, project settings, rendering methods, plugins, profiling and Insights, scalability, builds and packaging, tests, asset validation, new C++ classes, SaveGame slots, Python, scripts and saved recipes of calls | `console_command` `read_log` `set_project_setting` `profile_performance` `run_build` `package_project` `create_cpp_class` `execute_python` |
| `inspect` | 27 | Read and write any UObject's properties; components, class info, Blueprint details, editor state, runtime reports; what the viewport sees, as text or as id, depth and normal passes; ray traces; mesh soundness checks | `inspect_object` `get_property` `set_property` `inspect_class` `get_components` `get_editor_state` `describe_view` `raycast_world` |
| `manage_tools` | 9 | Which internal tools are enabled, and the results of calls that answered "still running". The tool switches are also reached through `configure`; `get_task_result` goes through `execute`. | `get_status` `enable_tools` `disable_category` `reset` `get_task_result` |

## 🌍 World

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `build_environment` | 43 | Landscapes (create, sculpt, paint, heightmaps), foliage, lights and sky, atmosphere, shadows and Lightmass, water, weather, splines, procedural terrain, scene captures | `create_landscape` `sculpt_landscape` `add_foliage` `create_light` `configure_sky_atmosphere` `create_spline_actor` `create_water_body_ocean` |
| `manage_level_structure` | 8 | Levels and sublevels, World Partition, streaming, data layers, HLOD, level instances; volumes (trigger, blocking, physics, audio, post process, nav bounds) | `create_level` `configure_level_streaming` `create_volume` `set_volume_properties` |
| `manage_geometry` | 16 | Geometry Script meshes: primitives, SDF shapes, booleans, deformers, UVs, simplification, collision, LODs, splitting into parts, Nanite and static-mesh conversion | `create_box` `boolean_union` `extrude` `bend` `auto_uv` `generate_collision` `convert_to_static_mesh` |
| `manage_pcg` | 3 | PCG graphs: create, add and connect nodes, configure, execute | `create_pcg_graph` `add_pcg_node` `execute_pcg_graph` |

## 🕹️ Gameplay

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `animation_physics` | 32 | Animation Blueprints and state machines, blend spaces, montages, skeletons and sockets, retargeting, Control Rig graphs and IK, motion analysis of an animation, physics assets, ragdolls, cloth, vehicles | `create_animation_blueprint` `add_blend_sample` `add_montage_notify` `edit_control_rig` `setup_ik` `setup_ragdoll` `configure_vehicle` |
| `manage_character` | 10 | Character Blueprints, movement and locomotion; MetaHuman creation and export where the MetaHuman plugin is available | `create_character_blueprint` `setup_movement` `configure_movement_speeds` `create_metahuman` |
| `manage_combat` | 6 | Weapon Blueprints, meshes, projectiles, hit detection | `create_weapon_blueprint` `configure_projectile` `configure_hit_detection` |
| `manage_effect` | 13 | Niagara systems, emitters and modules; spawning and simulating effects; debug shapes | `create_niagara_system` `add_emitter_to_system` `add_niagara_module` `spawn_niagara` `debug_shape` |
| `manage_gas` | 6 | Gameplay Ability System: abilities, attribute sets, effects, tags, ability system components | `create_gameplay_ability` `add_attribute` `set_effect_duration` `configure_asc` |
| `manage_ai` | 17 | AI controllers, Behavior Trees and Blackboards, EQS, State Trees, Smart Objects, perception, NavMesh and nav links, Mass entity configs | `create_behavior_tree` `add_blackboard_key` `create_eqs_query` `create_state_tree` `setup_perception` |
| `manage_inventory` | 6 | Item data assets, loot tables, crafting recipes, inventory replication | `create_item_data_asset` `add_loot_entry` `add_recipe_ingredient` |
| `manage_interaction` | 3 | Doors and other interactable actors | `create_door_actor` `configure_door_properties` |

## 🎛️ Utility

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `manage_audio` | 17 | Playing, stopping and fading sounds; audio actors and components; Sound Cues and MetaSounds (read and edit their graphs, list their node classes); attenuation, sound classes, mixes | `play_sound` `stop_sound` `create_audio_asset` `edit_metasound` `edit_sound_cue` `configure_sound_attenuation` |
| `manage_sequence` | 22 | Level Sequences, bindings, tracks and keys, cameras; Movie Render Queue; media playback; Take Recorder; replays | `create` `edit_sequence_bindings` `edit_sequence_tracks` `play` |
| `manage_networking` | 21 | Replication, RPCs, prediction, sessions and LAN hosting, voice, split-screen players, game framework classes (game mode, player controller, player start), Enhanced Input actions and mappings | `configure_replication` `configure_rpc` `host_lan_server` `create_framework_class` `configure_game_mode` `configure_input` `get_input_info` |

> [!NOTE]
> Many capabilities need an engine plugin (Sequencer, Control Rig, Geometry Scripting, PCG, MetaSound, …). [📦 Installation](Installation#engine-plugins-it-uses) lists which, and most capabilities say so under `availability.requiredPlugins`. The MetaHuman ones (the MetaHumanCharacter plugin) and the water ones (the Water plugin) leave it empty and look for their plugin when they run.

## Folded families

Nearly half of the capabilities are **families** (220 of 453): one capability whose *selector* parameter picks the variant. That keeps the catalog small without losing any operation. Two of them:

| Capability | Selector | Values |
| --- | --- | --- |
| `control_actor.spawn` | `spawnKind` | `class` (default) · `blueprint` · `batch` |
| `texture.create_texture` | `kind` | `gradient` · `noise` · `pattern` · `text` · `ao_from_mesh` · `normal_from_height` · `resized` · `channel_pack` · `channel_extract` · `combined` |

- `describe` shows the selector with its allowed values. A parameter only some variants read carries `variants`, naming them.
- **Old names keep working.** Before folding, `create_noise_texture` was its own action. `{ "tool": "manage_asset", "action": "create_noise_texture" }` still describes and executes, and it fills in `kind: "noise"` for you. A value you pass yourself is never overridden: one that disagrees with the old name (`create_noise_texture` with `kind: "pattern"`) is refused with `INVALID_PARAMETER_VALUE`.
- Former capability ids are aliases of the family, so a consent grant that names the old id is accepted too.

## Effects, scopes and consent

Every capability declares three things:

| Property | Values | Meaning |
| --- | --- | --- |
| **effect** | `read` · `write` · `destructive` | What it does to your project |
| **scope** | `read` · `write` · `destructive` · `admin` | What the caller's token must hold |
| **consent** | `none` · `explicit` · `elevated` | Whether each call needs a consent grant |

69 capabilities need consent: all 36 destructive ones, plus 33 writes. How scopes and consent work is on [🔐 Security](Security).

## Ids, aliases and legacy names

A capability answers to several names:

| Name | Example | Accepted by |
| --- | --- | --- |
| **Canonical id**: what a search row's `nextCall` uses | `"capability": "control_actor.spawn"` | Both routes |
| **`{tool, action}` pair**: what describe's `nextCall` carries beside the id | `{ "tool": "control_actor", "action": "spawn" }` | Both routes |
| **Legacy pair**: a pre-0.6 or pre-fold action name | `{ "tool": "manage_asset", "action": "create_noise_texture" }` | Both routes |
| **Namespace as tool**: the part of an id before the dot | `{ "tool": "asset", "action": "list" }` | Both routes |
| **Alias**: lets a caller's verb find the right capability when the action name uses another word | declared per capability | Both routes, in search and as an id |

If an alias ever matched two capabilities, `execute` would refuse the call with `ALIAS_CONFLICT` rather than guess, and `describe` would answer `UNKNOWN_CAPABILITY`.

---

<div align="center">

[← 🧭 Using the Gateway](Using-the-Gateway) &nbsp;·&nbsp; [🏠 Home](Home) &nbsp;·&nbsp; [📚 Resources and Prompts →](Resources-and-Prompts)

</div>
