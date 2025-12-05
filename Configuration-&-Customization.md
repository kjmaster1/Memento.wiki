# Data Driven Systems

Memento uses a robust data-driven system to control almost every aspect of its mechanics. This allows modpack creators and data pack authors to deeply customize how stats interact with the world.

All JSON files should be placed in `data/<namespace>/<folder>/`.

## Common Fields
Most systems now support the `items` field for efficient filtering.
* **`items`** (Optional): A list of item IDs or a Tag (e.g., `#minecraft:swords`) that this rule applies to. If omitted, it often applies globally or relies on other predicates.

---

## Stat Behaviors
**Folder:** `stat_behaviors`

Defines how a specific stat behaves when two items are combined (e.g., in an Anvil or via the Stat Transfer recipe). This controls the mathematical logic for merging history.

If no behavior file is defined for a stat, it defaults to `sum`.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat ID to configure. |
| `merge_strategy` | String | How values combine: `sum`, `max`, `min`, `average`. Default: `sum`. |

### Merge Strategies
* **`sum`**: Adds the values together. Used for cumulative stats like "Blocks Broken" or "Damage Taken".
* **`max`**: Takes the higher of the two values. Used for record-keeping stats like "Longest Shot".
* **`min`**: Takes the lower of the two values. Used for "Best Time" records (if 0 is not the default).
* **`average`**: Calculates a weighted average based on the number of events recorded. Used for "Average Damage".

**Example:**
```JSON
{
  "stat": "memento:longest_shot",
  "merge_strategy": "max"
}
```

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
```JSON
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
```JSON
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
```JSON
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
```JSON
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
```JSON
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
```JSON
{
  "id": "mypack:master_miner",
  "requirements": {
    "memento:blocks_broken": 10000,
    "memento:distance_flown": 5000
  },
  "title": {"text": "Sky Miner", "color": "aqua"},
  "items": "#minecraft:pickaxes"
}
```

## Projectile Logic
**Folder:** `stat_projectile_logic`

Modifies arrow/projectile physics and damage calculations based on the stats of the weapon used to fire them.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat ID to check on the weapon. |
| `min_value` | Long | The minimum stat value required to activate these modifiers. |
| `velocity_multiplier` | Double (Optional) | Multiplies the projectile's speed. Default: `1.0`. |
| `inaccuracy_modifier` | Double (Optional) | Multiplies the projectile's spread/inaccuracy. Lower values mean higher accuracy. Default: `1.0`. |
| `damage_multiplier` | Double (Optional) | Multiplies the base damage of the projectile. Default: `1.0`. |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:bows`) to restrict this rule to. |

**Example:**
```JSON
{
  "stat": "memento:shots_fired",
  "min_value": 500,
  "velocity_multiplier": 1.5,
  "inaccuracy_modifier": 0.5,
  "items": "#minecraft:bows"
}
```

## Repair Caps
**Folder:** `stat_repair_caps`

Caps the anvil "Repair Cost" to prevent the "Too Expensive!" message, allowing items to be repaired indefinitely once they reach a certain stat threshold.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat to check. |
| `min_value` | Long | The minimum stat value required to activate the cap. |
| `repair_cost_cap` | Integer (Optional) | The maximum repair cost level allowed. Default: `15`. |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:tools`) to restrict this rule to. |

**Example:**
```JSON
{
  "stat": "memento:blocks_broken",
  "min_value": 2000,
  "repair_cost_cap": 30,
  "items": "#minecraft:pickaxes"
}
```

## Usage Speed
**Folder:** `stat_usage_speeds`

Modifies how fast an item is used (e.g., Bow draw speed, Eating speed) based on its stats.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat ID to check on the item. |
| `min_value` | Long | The minimum stat value required to apply the speed modifier. |
| `multiplier` | Double | The multiplier for the usage duration. Lower values = faster usage (e.g., `0.5` cuts draw time in half). |
| `items` | Tag/List (Optional) | A list of items or a Tag (e.g., `#minecraft:bows`) to restrict this rule to. |

**Example:**
```JSON
{
  "stat": "memento:shots_fired",
  "min_value": 1000,
  "multiplier": 0.75,
  "items": "#minecraft:bows"
}
```

## Stat Decay
**Folder:** `stat_decay`

Reduces stats automatically over time, on death, or on repair.

| Field | Type | Description |
|---|---|---|
| `trigger` | String | `tick`, `death`, `repair`. |
| `stat` | ResourceLocation | The stat to decay. |
| `operation` | String | `subtract` or `multiply`. |
| `value` | Double | Amount to subtract or multiply by. |
| `frequency` | Integer (Optional) | How often to tick (if trigger is `tick`). |
| `items` | Tag/List (Optional) | Restricts to specific items. |

---

## Requirements (Restrictions)
**Folder:** `stat_requirements`

Prevents item usage unless stats are met.

| Field | Type | Description |
|---|---|---|
| `restricted_item` | Item Predicate | The item being restricted. |
| `stat` | ResourceLocation | The required stat. |
| `min` | Long | Minimum value required to use the item. |
| `scope` | String (Optional) | `self` (stat on the item) or `inventory` (stat on *any* item in inv). |
| `failure_message` | String (Optional) | Translation key for error message. |
| `items` | Tag/List (Optional) | Optimization to index rules. Matches `restricted_item`. |

---

## Stat Tiers
**Folder:** `stat_tiers`

Allows items to harvest blocks of higher tiers (e.g., Wood Pickaxe mining Obsidian) if stats are high enough.

| Field | Type | Description |
|---|---|---|
| `item` | Item Predicate | The tool. |
| `stat` | ResourceLocation | The stat to check. |
| `threshold` | Long | Minimum value. |
| `tier_override` | String | Tier name: `wood`, `stone`, `iron`, `diamond`, `netherite`. |
| `items` | Tag/List (Optional) | Optimization to index rules. |

---

## Transfer Filters
**Folder:** `stat_transfer_filters`

Controls which stats are allowed to be siphoned into or applied from Memento Crystals in a crafting grid.

| Field | Type | Description |
|---|---|---|
| `item` | Item Predicate | The tool being interacting with. |
| `allowed_stats` | List<ID> (Optional) | Whitelist of stats. |
| `banned_stats` | List<ID> (Optional) | Blacklist of stats. |
| `items` | Tag/List (Optional) | Optimization to index rules. |

---

## Stat Triggers
**Folder:** `stat_triggers`

Defines custom ways to increment stats beyond the hardcoded defaults.

| Field | Type | Description |
|---|---|---|
| `type` | String | `block_break`, `entity_kill`, `item_use`, `block_place`. |
| `stat` | ResourceLocation | The stat to increment. |
| `amount` | Long (Optional) | Amount to add. Default: 1. |
| `item` | Item Predicate (Optional) | The tool required. |
| `block` | Block Predicate (Optional) | For break/place triggers. |
| `target` | Entity Predicate (Optional) | For kill triggers. |
| `items` | Tag/List (Optional) | Optimization to index rules. Matches `item`. |

---

## Stat Mastery
**Folder:** `stat_mastery`

Prevents durability damage once a stat reaches a certain threshold.

| Field | Type | Description |
|---|---|---|
| `stat` | ResourceLocation | The stat to check. |
| `value` | Long | The threshold required for mastery. |
| `prevent_damage` | Boolean (Optional) | If true, item takes 0 damage. Default: true. |
| `items` | Tag/List (Optional) | Restricts to specific items. |


# Client Configuration (Resource Packs)

Memento allows Resource Pack authors to customize how stats are displayed in tooltips and even change the item model based on stat values (e.g., a sword that gets bloodier the more kills it has).

All JSON files for **Stat Definitions** should be placed in `assets/<namespace>/stat_definitions/`.

---

## Stat Definitions
**Folder:** `assets/<namespace>/stat_definitions`

Controls the formatting, coloring, and display mode (Text vs. Bar) of stats in item tooltips.

| Field | Type | Description |
|---|---|---|
| `type` | String (Optional) | The formatting style: `integer`, `decimal`, or `time`. Default: `integer`. |
| `factor` | Double (Optional) | A multiplier applied to the raw value before display. Useful for converting cm to meters (`0.01`). Default: `1.0`. |
| `suffix` | String (Optional) | Text appended to the value (e.g., `"m"`, `" HP"`). |
| `color` | String (Optional) | The color of the text value. Uses standard Minecraft color names (`red`, `gold`, `aqua`, etc.). |
| `display_mode` | String (Optional) | `text` (standard lines) or `bar` (durability-style bar). Default: `text`. |
| `max_value` | Double (Optional) | Required if `display_mode` is `bar`. Defines what value represents 100% progress. |
| `icon` | ResourceLocation (Optional) | Item ID to use as an icon when the player toggles **Compact Mode** (`Z` key). |

### Example: Decimal (Distance)
Displays "Distance Flown: 150.5m" in Aqua.
```JSON
{
  "type": "decimal",
  "factor": 0.01,
  "suffix": "m",
  "color": "aqua",
  "icon": "minecraft:elytra"
}
```

### Example: Progress Bar
Displays a green progress bar instead of text. Useful for "XP" style stats.

```JSON
{
  "display_mode": "bar",
  "max_value": 1000,
  "color": "green"
}
```

## Item Model Overrides
**File:** `assets/minecraft/models/item/<item_name>.json`

Memento automatically exposes all tracked stats as Item Predicates (Model Overrides). This allows you to change the texture or model of an item dynamically as a stat increases.

### Predicate Format
The predicate key is the ResourceLocation of the stat.

* **Built-in Stats:** `memento:blocks_broken`, `memento:entities_killed`, etc.

* **Custom Stats:** use your custom stat ID `mypack:my_stat` 

### Example: Evolving Sword
This `diamond_sword.json` model changes texture at 100, 500, and 1000 kills.

```JSON
{
  "parent": "item/handheld",
  "textures": {
    "layer0": "item/diamond_sword"
  },
  "overrides": [
    {
      "predicate": { "memento:entities_killed": 100 },
      "model": "item/diamond_sword_bloodied_1"
    },
    {
      "predicate": { "memento:entities_killed": 500 },
      "model": "item/diamond_sword_bloodied_2"
    },
    {
      "predicate": { "memento:entities_killed": 1000 },
      "model": "item/diamond_sword_master"
    }
  ]
}
```
**Note:** The value in the predicate is the **Raw Value**. If you use a factor in your Stat Definition (e.g. `0.01` for distance), you must still use the raw internal number (cm) here.