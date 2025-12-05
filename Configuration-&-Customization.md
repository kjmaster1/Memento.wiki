# Data Driven Systems

Memento uses a robust data-driven system to control almost every aspect of its mechanics. This allows modpack creators and data pack authors to deeply customize how stats interact with the world.

All JSON files should be placed in `data/<namespace>/memento/<folder>/`.

## Common Fields
Most systems now support the `items` field for efficient filtering.
* **`items`** (Optional): A list of item IDs or a Tag (e.g., `#minecraft:swords`) that this rule applies to. If omitted, it often applies globally or relies on other predicates.

---

## Visual Prestige
**Folder:** `stat_visual_prestige`

Controls the visual appearance of an item (Glint/Rarity) based on its stats.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat ID to check. |
| `min_value` | Long | The minimum value required to trigger this visual. |
| `rarity` | String (Optional) | The rarity to apply (`common`, `uncommon`, `rare`, `epic`). |
| `glint` | Boolean (Optional) | Whether the item should have the enchantment glint. |
| `items` | Tag/List (Optional) | Restricts this rule to specific items. |

**Example:**
```json
{
  "stat": "memento:entities_killed",
  "min_value": 1000,
  "rarity": "epic",
  "glint": true,
  "items": "#minecraft:swords"
}
```

## Attributes
**Folder:** `stat_attributes`

Dynamically adds Attribute Modifiers (like Attack Damage, Speed, Health) to an item as stats increase.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat ID to scale off of. |
| `attribute` | ResourceLocation | The attribute to modify (e.g., `minecraft:generic.attack_damage`). |
| `modifier_id` | UUID/RL | A unique ID for this modifier to prevent stacking conflicts. |
| `operation` | String | Operation type: `add_value`, `add_multiplied_base`, `add_multiplied_total`. |
| `value_per_stat` | Double | How much the attribute increases per 1 stat point. |
| `max_bonus` | Double (Optional) | The hard cap for the bonus. |
| `slots` | String (Optional) | Slot group: `mainhand`, `offhand`, `feet`, `legs`, `chest`, `head`, `any`. Default: `any`. |
| `scaling_function` | String (Optional) | `linear`, `logarithmic`, or `exponential`. Default: `linear`. |
| `exponent` | Double (Optional) | Used only if scaling is `exponential`. |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:pickaxes`) to restrict this rule to. |

**Example:**
```json
{
  "stat": "memento:blocks_broken",
  "attribute": "minecraft:player.block_break_speed",
  "modifier_id": "memento:mining_speed_bonus",
  "operation": "add_multiplied_base",
  "value_per_stat": 0.001,
  "max_bonus": 0.5,
  "items": "#minecraft:pickaxes"
}
```

## Stat Echoes
**Folder:** `stat_echoes`

Triggers active effects (Explosions, Lightning, Particles) when using an item and meeting specific stat conditions.

| Field | Type | Description |
|---|---|---|
| `trigger` | String | The event that triggers this echo: `attack`, `mine`, `jump`, `land`, `block_interact`. |
| `action` | String | The effect to execute: `explosion`, `lightning`, `spawn_entity`, `play_sound`, `particle_burst`. |
| `conditions` | List | A list of objects defined as `{ "stat": "namespace:stat_id", "min": 123 }`. All conditions must be met. |
| `parameters` | Object (Optional) | Specific settings for the chosen action (see below). |
| `cooldown` | Integer (Optional) | Cooldown in ticks before the echo can trigger again. Default: `20`. |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:trident`) to restrict this rule to. |

### Parameters Object
The `parameters` object supports different fields depending on the `action` used:

| Action | Relevant Parameters | Description |
|---|---|---|
| `explosion` | `radius` (double), `causes_fire` (bool), `block_interaction` (string) | `block_interaction` can be `none`, `block`, `mob`. |
| `spawn_entity` | `id` (resource location), `count` (int) | Spawns the specified entity (e.g., `minecraft:zombie`). |
| `play_sound` | `id` (resource location), `volume` (float), `pitch` (float) | Plays the sound at the event location. |
| `particle_burst` | `id` (resource location), `count` (int), `radius` (double), `speed` (double) | Spawns particles. `radius` controls spread. |
| `lightning` | None | Spawns a lightning bolt at the target/location. |

**Example:**
```json
{
  "trigger": "attack",
  "action": "lightning",
  "conditions": [
    { "stat": "memento:damage_taken", "min": 1000 }
  ],
  "cooldown": 100,
  "items": ["minecraft:trident"]
}
```