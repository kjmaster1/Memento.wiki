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

## Stat Effects
**Folder:** `stat_effects`

Applies Potion Effects to the user or their target when specific actions occur and stat requirements are met.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat to check. |
| `min_value` | Long | The minimum stat value required to trigger the effect. |
| `effect` | ResourceLocation | The ID of the mob effect to apply (e.g., `minecraft:regeneration`). |
| `duration` | Integer (Optional) | Duration of the effect in ticks. Default: `100` (5 seconds). |
| `amplifier` | Integer (Optional) | The level of the effect (0 = Level 1, 1 = Level 2). Default: `0`. |
| `chance` | Float (Optional) | The probability (0.0 to 1.0) that the effect applies. Default: `1.0`. |
| `target` | String (Optional) | Who receives the effect: `user` or `attack_target`. Default: `attack_target`. |
| `context` | String (Optional) | When to apply: `attack` (on hit), `defend` (when hit), `kill` (on death), `mine` (block break), `passive` (every 20 ticks). Default: `attack`. |
| `slots` | String (Optional) | Slot group restriction: `mainhand`, `offhand`, `feet`, `legs`, `chest`, `head`, `any`. Default: `any`. |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:armors`) to restrict this rule to. |

**Example:**
```json
{
  "stat": "memento:damage_taken",
  "min_value": 1000,
  "effect": "minecraft:resistance",
  "duration": 200,
  "amplifier": 1,
  "context": "defend",
  "target": "user",
  "items": "#minecraft:armors"
}
```

## Stat Enchantments
**Folder:** `stat_enchantments`

Dynamically sets enchantment levels on an item when specific stat thresholds are met.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat to check. |
| `min_value` | Long | The minimum stat value required to apply this enchantment level. |
| `enchantment` | ResourceLocation | The ID of the enchantment to apply (e.g., `minecraft:sharpness`). |
| `level` | Integer | The level of the enchantment to set. |
| `remove_if_below` | Boolean (Optional) | If `true`, the enchantment will be removed (level set to 0) if the stat falls below `min_value`. Default: `false`. |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:swords`) to restrict this rule to. |

**Example:**
```json
{
  "stat": "memento:entities_killed",
  "min_value": 500,
  "enchantment": "minecraft:looting",
  "level": 1,
  "remove_if_below": true,
  "items": "#minecraft:swords"
}
```

## Stat Lore
**Folder:** `stat_lore`

Adds dynamic lore text to item tooltips.

| Field | Type | Description |
|---|---|---|
| `conditions` | List | List of `{ "stat": "...", "min": ... }`. |
| `lore_lines` | List<Text Component> | Lines of text to add. Supports JSON text format. |
| `name_prefix` | Text Component (Optional) | Adds a prefix to the item name. |
| `name_suffix` | Text Component (Optional) | Adds a suffix to the item name. |
| `priority` | Integer (Optional) | Higher priority rules appear first. |
| `hidden` | Boolean (Optional) | If true, shows "???" if conditions aren't met. |
| `items` | Tag/List (Optional) | Restricts this rule to specific items. |

---

## Milestones
**Folder:** `milestones`

One-time rewards or transformations when a stat reaches a target.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat to track. |
| `value` | Long | The target value. |
| `title` | Text Component (Optional) | Title for the Toast notification. |
| `rewards` | List<String> (Optional) | List of commands to run (as server). |
| `transform_into` | ItemStack (Optional) | Item to transform the tool into (e.g. Broken Sword -> Reforged Sword). |
| `keep_stats` | Boolean (Optional) | Whether to preserve stats on transformation. Default: true. |
| `items` | Tag/List (Optional) | Restricts this milestone to specific items. |

---

## Synergies
**Folder:** `stat_synergies`

Rewards for achieving specific values across MULTIPLE stats simultaneously.

| Field | Type | Description |
|---|---|---|
| `id` | ResourceLocation | Unique ID for this synergy. |
| `requirements` | Map<String, Long> | Map of Stat ID -> Minimum Value. |
| `title` | Text Component (Optional) | Title for Toast notification. |
| `rewards` | List<String> (Optional) | Commands to run. |
| `items` | Tag/List (Optional) | Restricts this synergy to specific items. |

**Example:**
```json
{
  "id": "mypack:master_miner",
  "requirements": {
    "memento:blocks_broken": 10000,
    "memento:distance_flown": 5000
  },
  "title": {"text": "Sky Miner", "color": "aqua"},
  "items": "#minecraft:pickaxes"
}