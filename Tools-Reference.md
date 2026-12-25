<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="video/mp4" srcset="assets/pages/tools-night.webp"><source type="video/mp4" srcset="assets/pages/tools-day.webp"><source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/tools-night.avif"><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/tools-night.avif"><source media="(prefers-reduced-motion: no-preference)" type="image/avif" srcset="assets/moves/tools-day.avif"><source type="image/avif" srcset="assets/pages/tools-day.avif"><img src="assets/pages/tools-day.webp" alt="795 things to ask for. The number is built of 795 small towers, one for each capability." width="100%"></picture></p>

Everything EngineWire can do, and where it sits: **795 capabilities** in 0.6.1-beta-d (the stable 0.6.0 has 453). You never need this page to use it, because your assistant finds a capability from plain words. It is here to show you what you can ask for.

<p><a href="#core"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/tools-1-night.avif"><img src="assets/streets/tools-1-day.avif" alt="Core" width="25%" align="top"></picture></a><a href="#world"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/tools-2-night.avif"><img src="assets/streets/tools-2-day.avif" alt="World" width="25%" align="top"></picture></a><a href="#gameplay"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/tools-3-night.avif"><img src="assets/streets/tools-3-day.avif" alt="Gameplay" width="25%" align="top"></picture></a><a href="#utility"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/streets/tools-4-night.avif"><img src="assets/streets/tools-4-day.avif" alt="Utility" width="25%" align="top"></picture></a></p>

**On this page** · [Core](#core) · [World](#world) · [Gameplay](#gameplay) · [Utility](#utility) · [Compilers and checks](#compilers-and-checks) · [Folded families](#folded-families) · [Effects, scopes and consent](#effects-scopes-and-consent) · [Ids and aliases](#ids-aliases-and-legacy-names)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/districts-night.avif"><source type="image/avif" srcset="assets/pages/districts-day.avif"><img src="assets/pages/districts-day.webp" alt="The 795 capabilities as towers, in 23 blocks, one for each internal tool. Core has 365: asset 77, blueprint 59, actor 38, editor 36, level 20, system 79, inspect 38, tools 18. World has 127: environment 84, structure 13, geometry 24, PCG 6. Utility has 106: audio 36, sequence 36, networking 34. Gameplay has 197: animation 87, character 15, combat 12, effect 22, GAS 9, AI 41, inventory 7, interaction 4." width="100%"></picture></p>

Each tower is one capability, in 23 blocks, one for each internal tool. The same 795 are organized in four ways:

| Layer | Example | Used for |
| --- | --- | --- |
| **Intents**: 12 of them | `world.compile`, `verify.prove`, `patch.apply` | The verb a request is. `search` filters by it, and `describe` lists them first. |
| **Internal tools**: 23 of them | `manage_asset`, `control_actor` | Routing requests to the plugin. Old `{tool, action}` names still resolve through them. |
| **Domains and families**: 44 domains | `actor`, `widget`, `material` | How `describe` browses the catalog |
| **Capabilities**: 795 | `control_actor.spawn`, `texture.create_texture` | What you search for, describe and execute |

> [!TIP]
> The [beta-d action reference](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.1-beta-d/docs/action-reference.generated.md) lists capability IDs, effects and base requirements. Its Action column sometimes shows an internal dispatch name. Use the full ID with `describe`, then follow `nextCall` for the public action and check parameter-specific requirements. The [stable](https://github.com/ChiR24/Unreal_mcp/blob/v0.6.0/docs/action-reference.generated.md) and [`dev`](https://github.com/ChiR24/Unreal_mcp/blob/dev/docs/action-reference.generated.md) catalogs cover different versions.

## Core

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `manage_asset` | 77 | Assets and folders: import, export, move, rename, duplicate, delete. Materials, material graphs and instances, graphs made smaller with the same picture; procedural textures and render targets; data tables, structs, enums, data registries; any node graph as one graph form (export, diff, apply); import and whole-project audits; metadata, dependencies, source control and asset locks, USD, Fab. | `import` `move` `create_material` `add_material_node` `create_material_instance` `create_data_table` `source_control_checkout` `simplify_material_graph` `audit_project` |
| `manage_blueprint` | 59 | Blueprints, components, variables, functions, event graphs (node by node or a whole graph in one batch), compiling; why a function or variable did not run. UMG widgets: layout, fonts, bindings, view models, animations, previews. Whole gameplay systems written as Blueprints and proved: vertical slices, wanted systems, diegetic HUDs, UI themes, digital twins. | `create` `add_variable` `add_scs_component` `build_graph` `edit_graph` `compile` `explain_function` `create_widget_blueprint` `bind_text` `preview_widget` `compile_ui_theme` |
| `control_actor` | 38 | Spawning (single, batch, rows and grids), transforms, aligning and snapping, attachment, components, materials, tags, groups, outliner folders, collision, visibility, calling actor functions, placement audits, arranging by stated relations, a layout style learned from a level | `spawn` `set_transform` `attach` `align_actors` `add_component` `set_material` `find_by_tag` `audit_placement` `arrange_by_relations` `call_actor_function` |
| `control_editor` | 36 | Play-In-Editor, synthetic input, game speed, play tests, Blueprint fuzzing, screenshots and video, viewport camera and view modes, bookmarks, opening assets, saving, undo and redo, editor preferences, reading the editor's own UI, restarting the editor; Epic's editor toolsets on UE 5.8 and later | `play` `simulate_input` `set_game_speed` `run_play_tests` `screenshot` `start_video_capture` `set_camera` `open_asset` `save_all` `undo` `restart_editor` `call_editor_tool` |
| `manage_level` | 20 | Create, load, save, duplicate, import and export levels; sublevels and streaming; the current level and moving actors between levels; world settings; the engine's Map Check; validation | `load` `save` `create_level` `add_sublevel` `stream` `set_current_level` `get_summary` `validate_level` `run_map_check` |
| `system_control` | 79 | Console commands, logs, project settings, rendering methods, plugins and game features, profiling, crash analysis, frame and memory budgets, scalability, builds and packaging, ship readiness and platforms, tests, asset validation, C++ classes, SaveGame systems, Python, scripts and saved recipes of calls; questions to a long result; several agents in one editor (leases, changes, rollback, branches); the receipt ledger and write contracts | `console_command` `read_log` `set_project_setting` `profile_performance` `fit_frame_budget` `run_build` `package_project` `audit_ship_readiness` `create_cpp_class` `execute_python` `query_result` `lease` `read_ledger` |
| `inspect` | 38 | Read and write any UObject's properties; components, class info, Blueprint details, editor state, runtime reports; a spatial memory of the level; what the viewport sees, as text or as id, depth and normal passes; looks kept and compared; screenshots for a store page, chosen and checked; ray traces; mesh, rendering and style audits | `inspect_object` `get_property` `set_property` `inspect_class` `get_components` `query_world` `describe_view` `capture_look` `compile_store_shots` `raycast_world` `audit_rendering` |
| `manage_tools` | 18 | Which internal tools are enabled; the results of calls that answered "still running"; playbooks for a domain; extensions from other plugins; consent windows; remote access. The tool switches are also reached through `configure`; the rest goes through `execute`. | `get_status` `enable_tools` `disable_category` `reset` `get_task_result` `cancel_task` `get_playbook` `get_remote_access` |

## World

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `build_environment` | 84 | Landscapes and terrain, foliage and vegetation, lights, sky and lighting builds, lighting moods and weather cycles, water, rivers and buoyancy, roads, buildings, interiors, floor plans and city blocks, lanes and traffic, decals and weathering, toon looks, glass and materials fitted to measured data, splines, scene captures, streaming prediction; an audit beside most of what it compiles | `create_landscape` `sculpt_landscape` `add_foliage` `create_light` `compile_lighting_mood` `compile_toon_look` `compile_building` `compile_interior` `plan_road_network` `create_water_body_ocean` `predict_streaming` |
| `manage_level_structure` | 13 | Sublevels, World Partition, streaming, data layers, HLOD builds, level instances; volumes (trigger, blocking, physics, audio, post process, nav bounds); dungeons and scenarios generated and proved playable, arena audits | `create_level` `configure_level_streaming` `create_volume` `set_volume_properties` `build_hlods` `generate_dungeon` `audit_world_partition` |
| `manage_geometry` | 24 | Geometry Script meshes: primitives, SDF shapes, booleans, deformers, UVs, simplification, collision, LODs, splitting into parts, Nanite and static-mesh conversion; manifold checks and repair, hard-surface and sculpt passes, baked mesh maps, Texture Graph | `create_box` `boolean_union` `extrude` `bend` `auto_uv` `generate_collision` `convert_to_static_mesh` `compile_hard_surface` `repair_manifold` `bake_mesh_maps` |
| `manage_pcg` | 6 | PCG graphs: create, add and connect nodes, configure, execute; biomes; hand-placed props turned back into rules | `create_pcg_graph` `add_pcg_node` `execute_pcg_graph` `compile_biome` `decompile_placement` |

## Gameplay

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `animation_physics` | 87 | Animation Blueprints and state machines, blend spaces, montages, skeletons and sockets, retargeting, Control Rig graphs and IK, motion analysis, pose search; rigs and skin weights; facial animation and lip sync; ragdolls proved by falling, cloth, vehicles, destruction, Chaos caches and Flesh, grooms, Mutable; flight, orbits, fire spread and physics puzzles solved and checked | `create_animation_blueprint` `add_blend_sample` `add_montage_notify` `edit_control_rig` `setup_ik` `compile_ragdoll` `solve_skin_weights` `make_lipsync` `configure_vehicle` `make_destructible` |
| `manage_character` | 15 | Character Blueprints, movement and locomotion; gameplay cameras tuned and checked; MetaHuman creation, export and audits where the MetaHuman plugin is available | `create_character_blueprint` `setup_movement` `configure_movement_speeds` `tune_gameplay_camera` `create_metahuman` `audit_metahuman` |
| `manage_combat` | 12 | Weapon Blueprints, meshes, projectiles, hit detection; combat feel, weapon handling and boss encounters, compiled and audited | `create_weapon_blueprint` `configure_projectile` `configure_hit_detection` `compile_combat_feel` `compile_boss_encounter` |
| `manage_effect` | 22 | Niagara systems, emitters and modules, HLSL modules; spawning and simulating effects; sparse volumes, vertex animation; hit feedback (juice) compiled and measured; debug shapes | `create_niagara_system` `add_emitter_to_system` `add_niagara_module` `create_niagara_hlsl_module` `spawn_niagara` `make_sparse_volume` `compile_juice` `debug_shape` |
| `manage_gas` | 9 | Gameplay Ability System: abilities, attribute sets, effects, tags, ability system components; live state in Play, audits | `create_gameplay_ability` `add_attribute` `set_effect_duration` `configure_asc` `get_live_gas_state` `audit_gas` |
| `manage_ai` | 41 | AI controllers, Behavior Trees and Blackboards, EQS, State Trees, Smart Objects, perception, NavMesh and nav links, Mass entity configs; reachability and lock-and-key proofs, flow fields, racing lines, crowds, squads, stealth, companions, bot play tests; a running AI's live state | `create_behavior_tree` `add_blackboard_key` `create_eqs_query` `create_state_tree` `setup_perception` `prove_reachable` `compile_squad_tactics` `plan_racing_line` `run_bot_playtest` |
| `manage_inventory` | 7 | Item data assets, loot tables, crafting recipes, inventory replication, economy audits | `create_item_data_asset` `add_loot_entry` `add_recipe_ingredient` `audit_economy` |
| `manage_interaction` | 4 | Doors and other interactable actors; dialogue checks | `create_door_actor` `configure_door_properties` `verify_dialogue` |

## Utility

| Tool | # | Covers | Examples |
| --- | ---: | --- | --- |
| `manage_audio` | 36 | Playing, stopping and fading sounds; audio actors and components; Sound Cues and MetaSounds (read and edit their graphs, list their node classes); attenuation, sound classes, mixes, subtitles; loudness; room acoustics, impulse responses, impact sounds, soundscapes and adaptive music | `play_sound` `stop_sound` `create_audio_asset` `edit_metasound` `edit_sound_cue` `configure_sound_attenuation` `normalize_loudness` `compile_acoustics` `compile_adaptive_music` |
| `manage_sequence` | 36 | Level Sequences, bindings, tracks and keys, cameras, planned shots, a scene covered and cut, a camera move without a cut; Movie Render Queue; media playback; Take Recorder; replays; nDisplay, DMX and Live Link; photo mode checks; an audit of a whole sequence | `create` `edit_sequence_bindings` `edit_sequence_tracks` `frame_shot` `compile_coverage` `create_render_job` `play` `audit_sequence` `patch_dmx_fixtures` |
| `manage_networking` | 34 | Replication, RPCs, prediction, Iris, lag compensation and rollback tests, sessions and LAN hosting, online services, hotfixes, voice, split-screen players, game framework classes (game mode, player controller, player start), Enhanced Input actions and mappings | `configure_replication` `configure_rpc` `configure_iris` `test_rollback` `host_lan_server` `create_framework_class` `configure_game_mode` `configure_input` `get_input_info` |

> [!NOTE]
> Many capabilities need an engine plugin (Sequencer, Control Rig, Geometry Scripting, PCG, MetaSound, …). [Installation](Installation#engine-plugins-it-uses) lists which, and most capabilities say so under `availability.requiredPlugins`. A few look for their plugin when they run and refuse with a code that names it, such as `WATER_PLUGIN_NOT_ENABLED`. Those that link a plugin most projects leave off live in [bridge plugins](Installation#bridge-plugins).

## Compilers and checks

Many of the newer capabilities work in pairs:

| Verb | What it does | Example |
| --- | --- | --- |
| `compile_*` · `make_*` · `generate_*` · `plan_*` | Build a whole piece from a short description, often by solving for it: a room, a lighting mood, a ragdoll, a boss encounter, a crowd schedule | `compile_interior`, `generate_dungeon` |
| `audit_*` · `verify_*` · `prove_*` · `test_*` | Judge what is there, changing nothing, and name what is wrong: a level nobody can finish, a door that blocks a path, a clip whose feet slide | `audit_interior`, `prove_reachable` |

Most compilers run the matching check on what they made and put its verdict in the reply. `search` with `"intent": "verify.prove"` finds only the checks.

## Folded families

242 of the 795 capabilities have several `{tool, action}` pairs. Of those, 220 use a *selector* to pick the variant; the other 22 group aliases. That keeps the catalog small without losing any operation. Two of them:

| Capability | Selector | Values |
| --- | --- | --- |
| `control_actor.spawn` | `spawnKind` | `class` (default) · `blueprint` · `batch` |
| `texture.create_texture` | `kind` | `gradient` · `noise` · `pattern` · `text` · `vector` · `ao_from_mesh` · `normal_from_height` · `resized` · `channel_pack` · `channel_extract` · `combined` · `from_render_target` |

- `describe` shows the selector with its allowed values. A parameter only some variants read carries `variants`, naming them.
- **Old names keep working.** Before folding, `create_noise_texture` was its own action. `{ "tool": "manage_asset", "action": "create_noise_texture" }` still works: `describe` answers with that variant alone, and `execute` fills in `kind: "noise"` for you. A value you pass yourself is never overridden: one that disagrees with the old name (`create_noise_texture` with `kind: "pattern"`) is refused with `INVALID_PARAMETER_VALUE`.
- Former capability ids are aliases of the family, so a consent grant that names the old id is accepted too.

## Effects, scopes and consent

Every capability declares three things:

| Property | Values | Meaning |
| --- | --- | --- |
| **effect** | `read` · `write` · `destructive` | What it does to your project |
| **scope** | `read` · `write` · `destructive` · `admin` | What the caller's token must hold |
| **consent** | `none` · `explicit` · `elevated` | Whether each call needs a consent grant |

66 capabilities need consent in each call: 43 destructive ones and 23 writes. 13 others need it when a [parameter](Security#consent) makes the call risky. Check the installed version with `describe`.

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

<p align="center"><a href="Resources-and-Prompts"><picture><source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/pages/resources-night.avif"><source type="image/avif" srcset="assets/pages/resources-day.avif"><img src="assets/pages/resources-day.webp" alt="Next: Resources and Prompts" width="56%"></picture></a></p>

<p align="center"><a href="Using-the-Gateway">← Using the Gateway</a> &nbsp;·&nbsp; <a href="Home">Home</a> &nbsp;·&nbsp; <a href="Resources-and-Prompts">Resources and Prompts →</a></p>
