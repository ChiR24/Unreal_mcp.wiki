# Gameplay Systems

Tools for game mechanics and systems.

---

## Overview

Gameplay tools cover:
- Animation and physics
- Visual effects
- Character systems
- Combat and weapons
- AI systems
- Networking

---

## `animation_physics`

Animation and physics systems.

**Common Actions:**
- `create_anim_blueprint` - Animation Blueprints
- `set_ik_target` - IK targeting
- `retarget_animation` - Retarget to skeleton
- `chaos_destruction` - Destruction simulation
- `create_vehicle` - Vehicle setup

---

## `manage_effect`

VFX and particles.

**Common Actions:**
- `create_niagara_system` - Niagara FX
- `add_emitter` - Add emitters
- `set_parameter` - Set Niagara parameters
- `spawn_debug_shape` - Debug visualization

---

## `manage_character`

Character systems.

**Common Actions:**
- `create_character` - Character Blueprint
- `set_movement_mode` - Walk/fly/swim
- `inv_add_item` - Add inventory items
- `inv_equip` - Equip items

---

## `manage_combat`

Combat and weapons.

**Common Actions:**
- `create_weapon` - Weapon Blueprint
- `fire_projectile` - Spawn projectiles
- `apply_damage` - Deal damage
- `melee_attack` - Melee attacks

---

## `manage_ai`

AI systems.

**Common Actions:**
- `create_ai_controller` - AI controllers
- `run_behavior_tree` - Execute behavior trees
- `run_eqs_query` - Environment queries
- `set_perception` - Configure senses
- `nav_build` - Build NavMesh

---

## `manage_networking`

Multiplayer networking.

**Common Actions:**
- `replicate_actor` - Set replication
- `call_rpc` - Remote procedures
- `session_create` - Create game sessions
- `session_join` - Join sessions

---

## See Also

- [[Tools Reference]] - Complete tool list
- [[Core Tools]] - Essential operations
- [[Configuration]] - Network settings
