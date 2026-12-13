# Data Overrides & JEI Sync

> Language / 语言：**English** | [简体中文](Data-Overrides-and-JEI-zh)

All 4 data override events run in `kubejs/server_scripts/` and update on `/reload`. They mutate Malum's server-side loaded data tables in script order.

## 1. Entity Spirit Drops (`MalumEvents.spiritDrops`)

- `event.entity(selector)` — Replaces the entity's spirit drop entry.
- `event.append(selector)` — Appends spirits to an **already explicitly configured** entry (unconfigured mobs will **not** pull in Malum's dynamic fallback spirits on death).
- `event.remove(selector)` — Disables spirit drops for the matched entities **and** blocks Malum's default fallback calculation.
- Selectors support entity IDs (`'minecraft:zombie'`), entity type tags (`'#minecraft:skeletons'`), and mod selectors (`'@minecraft'`).

```js
MalumEvents.spiritDrops(event => {
    event.entity('minecraft:zombie')
        .primary('wicked')
        .spirit('wicked', 3)
        .spirit('earthen', 2)
        .spiritItem('minecraft:rotten_flesh') // optional: carrier drop item

    event.append('#minecraft:skeletons')
        .spirit('arcane', 1)

    event.remove('minecraft:chicken')
})
```

**Notes:**
- If `.primary(type)` is omitted on a new rule, the first added spirit becomes the primary spirit.
- `.spiritItem('item_id')` assigns a dropped item that carries the spirits; the target mob must actually drop that item for it to take effect.

## 2. Esoteric Reaping Drops (`MalumEvents.reaping`)

Supports `entity` (replace), `append` (add), and `remove` (disable) with the same ID / `#tag` / `@mod` selectors. Chance must be within `0` to `1`.

```js
MalumEvents.reaping(event => {
    // drop(item, chance, minCount, maxCount)
    event.entity('minecraft:creeper').drop('minecraft:gunpowder', 0.5, 2, 5)
    event.append('minecraft:zombie').drop('minecraft:iron_nugget', 0.2, 1, 3)
    event.remove('minecraft:phantom')
})
```

## 3. Malignant Conversion (`MalumEvents.malignantConversion`)

Replaces conversion rules keyed by source attribute ID, or removes an existing rule via `event.remove(attributeId)`.

```js
MalumEvents.malignantConversion(event => {
    event.convert('minecraft:generic.armor')
        .consumption(0.5)
        .ignoreBaseValue(true)
        .target('minecraft:generic.attack_damage', 0.1)
        .target('minecraft:generic.max_health', 0.2)

    // Remove an existing conversion rule
    // event.remove('minecraft:generic.armor')
})
```

## 4. Ritual Recipe Materials (`MalumEvents.ritualRecipes`)

Replaces the primary input and extra inputs of an **existing** plinth ritual (including both native Malum rituals and custom rituals registered by `MalumEvents.rituals`). This cannot create new ritual effects by itself.

```js
MalumEvents.ritualRecipes(event => {
    event.set(
        'malum:cthonic_exchange',
        '2x minecraft:raw_gold_block',
        ['4x minecraft:gold_ingot', 'minecraft:blaze_powder']
    )
})
```

## JEI Malum Automatic Sync

When the client has **JEI Malum (`1.20.1-forge-1.3+`)** installed and both client & server run matching versions of MalumJS (`0.5.0+`), MalumJS automatically synchronizes the final server-side **Spirit Drops** and **Esoteric Reaping** static tables to the client:

- The server does **not** need JEI Malum installed; both addons remain independently usable.
- Sync runs automatically on world join and after `/reload`. Re-open the JEI lookup screen to view updated results; disconnecting clears the synced snapshot.
- Identical spirits on the same entity are merged by count. For reaping rules with multiple candidate items, each candidate displays its equal-weight effective chance matching Malum's runtime roll; separate rules are listed independently.
- Entities disabled via `event.remove(...)` do not fall back to default category inference. Unconfigured entities continue using JEI Malum's local heuristic display.
- Dynamic bonuses from equipment, enchantments, attackers, or runtime events are excluded from static JEI tables.
- Sync payload size is capped at 8 Mi characters; if exceeded, MalumJS logs a warning and falls back to local data. The query index is swapped only after full payload reception.
