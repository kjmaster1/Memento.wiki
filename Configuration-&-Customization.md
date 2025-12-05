Memento uses a split system for configuration:

1. **Resource Packs (`assets/`):** Control how stats look (Names, Colors, Icons).
2. **Data Packs (`data/`):** Control what stats do (Logic, Rewards, Mechanics).

# **1. Visual Customization (Resource Pack)**

Located in: `assets/<namespace>/stat_definitions/`

Use this to define how a stat appears in the tooltip.

**File:** `assets/memento/stat_definitions/my_stat.json`

```
{
  "type": "decimal",       // "integer", "decimal", or "time"
  "factor": 0.01,          // Multiplier (e.g. 0.01 converts cm to meters)
  "suffix": "m",           // Suffix text (e.g. " HP", " blocks")
  "color": "gold",         // ChatFormatting color name
  "display_mode": "text",  // "text" (default) or "bar" (shows a progress bar)
  "max_value": 100.0,      // Required if mode is "bar" (defines 100%)
  "icon": "minecraft:diamond_sword" // Item ID used for Compact Mode (Z key)
}
```

# **2. Logic Customization (Data Packs)**

All data pack files function under `data/<namespace>/<folder>/`.

## **A. Milestones (`milestones`)**

Trigger one-time rewards when a stat reaches a threshold.

**File:** `data/mypack/milestones/expert_slayer.json`

```
{
  "stat": "memento:entities_killed",
  "value": 100,
  "item_requirement": { "items": ["minecraft:netherite_sword"] }, // Optional
  "title": {"text": "Demon Slayer", "color": "red"}, // Toast Title
  "sound": "minecraft:ui.toast.challenge_complete",
  "rewards": [
    "give @s diamond 1" // Commands run as the player
  ],
  "transform_into": { // Optional: Evolve the item entirely
    "id": "minecraft:diamond_sword",
    "count": 1
  },
  "keep_stats": true // If transforming, keep old stats?
}
```

## **B. Attribute Scaling (`stat_attributes`)**

Make items stronger as they are used.

**File:** `data/mypack/stat_attributes/damage_scaling.json`

```
{
  "stat": "memento:entities_killed",
  "attribute": "minecraft:generic.attack_damage",
  "modifier_id": "mypack:kill_scaling",
  "operation": "add_value",
  "value_per_stat": 0.1, // +0.1 Damage per kill
  "max_bonus": 10.0,     // Cap at +10 Damage
  "slots": "mainhand",
  "scaling_function": "linear" // "linear", "logarithmic", "exponential"
}
```

## **C. Passive & Active Effects (`stat_effects`)**

Apply Potion Effects based on context.

**File:** `data/mypack/stat_effects/wither_blade.json`

```
{
  "stat": "memento:entities_killed",
  "min_value": 50,
  "effect": "minecraft:wither",
  "duration": 100, // Ticks
  "amplifier": 1,
  "chance": 0.5,   // 50% chance
  "target": "attack_target", // "user" or "attack_target"
  "context": "attack",       // "attack", "defend", "kill", "mine", "passive"
  "optimized_items": ["minecraft:netherite_sword"] // Optional O(1) performance boost (will restrict to only work on these items)
}
```

## **D. Echoes / Abilities (`stat_echoes`)**

Trigger complex world interactions.

**File:** `data/mypack/stat_echoes/mining_blast.json`

```
{
  "trigger": "mine", // "attack", "mine", "jump", "land", "block_interact"
  "action": "explosion", // "explosion", "lightning", "spawn_entity", "play_sound", "particle_burst"
  "conditions": [
    { "stat": "memento:blocks_broken", "min": 1000 }
  ],
  "parameters": {
    "radius": 2.0,
    "causes_fire": false,
    "block_interaction": "break"
  },
  "cooldown": 100 // Ticks
}
```

## **E. Requirements / Gating (`stat_requirements`)**

Prevent players from using items until they prove their worth.

**File:** `data/mypack/stat_requirements/excalibur.json`

```
{
  "restricted_item": { "items": ["mythic:excalibur"] },
  "stat": "memento:entities_killed",
  "min": 500,
  "scope": "inventory", // "self" (check the item) or "inventory" (check other items)
  "source_matcher": { "items": ["minecraft:iron_sword"] },
  "failure_message": "message.mypack.not_worthy"
}
```

## **F. Ballistics (`stat_projectile_logic`)**

Modify how projectiles fired from the weapon behave.

**File:** `data/mypack/stat_projectile_logic/sniper.json`

```
{
  "stat": "memento:longest_shot",
  "min_value": 5000, // 50 blocks
  "velocity_multiplier": 1.5, // 50% faster arrows
  "inaccuracy_modifier": 0.2, // 80% more accurate
  "damage_multiplier": 1.2    // 20% more damage
}
```

# **KubeJS Integration**

Memento has first-party support for KubeJS. Use the global `Memento` object.

**Example Script**

```JS
// Server Scripts
PlayerEvents.chat(event => {
    let item = event.player.mainHandItem
    
    // Check Stat
    if (Memento.getStat(item, 'memento:blocks_broken') > 100) {
        event.player.tell("You are an experienced miner!")
    }
})

// Custom Trigger
BlockEvents.broken(event => {
    // Increment a custom stat 'mypack:custom_mining'
    Memento.incrementStat(event.player, event.player.mainHandItem, 'mypack:custom_mining', 1)
})
```

## **Available Methods**

* `Memento.getStat(item, statId)`: Returns long.
* `Memento.incrementStat(entity, item, statId, amount)`: Adds amount.
* `Memento.setStat(entity, item, statId, value)`: Sets exact value.
* `Memento.maximizeStat(entity, item, statId, value)`: Sets value only if the new value is higher (High Score).
* `Memento.sealStat(item, statId)`: Prevents future changes to this stat on this specific item.
* `Memento.isSealed(item, statId)`: Returns boolean.
* `Memento.isMastered(item)`: Checks if the item has met "Mastery" conditions (no durability loss).

# **Crafting & Loot**

## **The Memento Crystal**

The **Memento Crystal** is a utility item used to transfer stats or act as a catalyst in JEI.

* **Siphon:** Craft Empty Crystal + Tool = Crystal with Stats + Clean Tool.
* **Apply:** Craft Full Crystal + Tool = Tool with Merged Stats + Empty Crystal.

## **Preserving Stats in Recipes**

If you make custom recipes (e.g., upgrading Diamond Sword -> Netherite Sword), vanilla crafting wipes NBT/Components. Wrap your recipe in `memento:preserve_stats` to automatically copy Memento data.

**Recipe JSON:**

```JSON
{
  "type": "memento:preserve_stats",
  "recipe": {
    "type": "minecraft:smithing_transform",
    "template": { "item": "minecraft:netherite_upgrade_smithing_template" },
    "base": { "item": "minecraft:diamond_sword" },
    "addition": { "item": "minecraft:netherite_ingot" },
    "result": { "id": "minecraft:netherite_sword" }
  }
}
```

## Loot Modifiers

You can make stats appear on loot items (dungeon chests, mob drops).

**Loot Function:** `memento:set_stat` or `memento:add_stat`

```JSON
{
  "function": "memento:set_stat",
  "stat": "memento:entities_killed",
  "value": {
    "type": "minecraft:uniform",
    "min": 10,
    "max": 100
  }
}
```