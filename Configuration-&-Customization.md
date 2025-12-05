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