# Recipes

> Language / 语言：**English** | [简体中文](Recipes-zh)

Place recipe scripts in `kubejs/server_scripts/` and apply edits with `/reload`.

MalumJS exposes all 8 native Malum recipe schemas under `event.recipes.malum`.

## Spirit Ingredient Syntax

- Write spirit entries as `{type: 'arcane', count: 2}`. When `count` is omitted, it defaults to `1`.
- Built-in spirit short names: `sacred`, `wicked`, `arcane`, `eldritch`, `aerial`, `aqueous`, `earthen`, `infernal`.
- Custom spirits registered via `malum:spirit` use their short name the same way (e.g. `{type: 'frost', count: 2}`).
- Sized item ingredients support both items and tags (e.g. `'2x minecraft:coal'`, `'2x #forge:ingots/gold'`).

## Complete Example (All 8 Schemas)

```js
ServerEvents.recipes(event => {
    const m = event.recipes.malum

    // 1. Spirit Infusion
    // (output, input, spirits, extraItems?, carryOverData?)
    m.spirit_infusion(
        'minecraft:diamond',
        '2x minecraft:coal',
        [{ type: 'arcane', count: 4 }, { type: 'earthen', count: 2 }],
        ['2x #forge:ingots/gold', 'minecraft:amethyst_shard'],
        false
    ).id('kubejs:malum/diamond')

    // 2. Spirit Focusing
    // (output, input, spirits, timeTicks, durabilityCost)
    m.spirit_focusing(
        '2x minecraft:quartz',
        'malum:iron_impetus',
        [{ type: 'earthen', count: 2 }],
        600,
        1
    ).id('kubejs:malum/quartz')

    // 3. Spirit Repair
    // (inputs[], repairMaterial, spirits, durabilityPercentage, itemIdRegex?, modIdRegex?)
    m.spirit_repair(
        ['minecraft:diamond_pickaxe'],
        'minecraft:diamond',
        [{ type: 'arcane', count: 4 }],
        0.5
    ).id('kubejs:malum/pickaxe')

    // 4. Runeworking
    // (output, primaryInput, secondaryInput)
    m.runeworking(
        'minecraft:emerald',
        'malum:tainted_rock_tablet',
        '4x malum:sacred_spirit'
    ).id('kubejs:malum/emerald')

    // 5. Spirit Transmutation (Unchained Rite)
    // (output, input, group?)
    m.spirit_transmutation('minecraft:calcite', 'minecraft:diorite')
        .id('kubejs:malum/calcite')

    // 6. Favor of the Void (Weeping Well)
    // (output, input)
    m.favor_of_the_void('minecraft:echo_shard', 'minecraft:amethyst_shard')
        .id('kubejs:malum/echo_shard')

    // 7 & 8. Metal Node Smelting & Blasting
    // (outputOrSizedTag, input, experience, cookingTimeTicks)
    m.node_smelting('3x minecraft:iron_nugget', 'minecraft:iron_horse_armor', 0.25, 200)
        .id('kubejs:malum/iron_smelting')
    m.node_blasting('3x #forge:nuggets/iron', 'minecraft:iron_horse_armor', 0.25, 100)
        .id('kubejs:malum/iron_blasting')
})
```

## Schema Details & Caveats

| Schema | Parameters | Defaults & Notes |
| --- | --- | --- |
| `spirit_infusion` | `(output, input, spirits, extraItems, carryOverData)` | `extraItems` defaults to `[]`; `carryOverData` (inherit input NBT) defaults to `true`. |
| `spirit_focusing` | `(output, input, spirits, time, durabilityCost)` | `time` is in ticks; `durabilityCost` is consumed from the impetus. |
| `spirit_repair` | `(inputs, repairMaterial, spirits, durabilityPercentage, itemIdRegex, modIdRegex)` | Supports matching via regex with an empty item list, e.g. `m.spirit_repair([], 'minecraft:iron_ingot', [{type: 'earthen'}], 0.25, 'iron_.+', 'minecraft')`. |
| `runeworking` | `(output, primaryInput, secondaryInput)` | Standard Runic Workbench crafting. |
| `spirit_transmutation` | `(output, input, group)` | Optional `group` string groups chain steps in JEI/Malum. |
| `favor_of_the_void` | `(output, input)` | Weeping Well conversion. |
| `node_smelting` | `(output, input, experience, cookingTime)` | Output may be an item stack or sized tag (`'3x #forge:nuggets/iron'`). |
| `node_blasting` | `(output, input, experience, cookingTime)` | Faster blast-furnace variant; supports sized tag output as well. |

> **Tip:** When multiple recipes share the same primary input, remove conflicting upstream recipes by recipe ID first (e.g. `event.remove({ id: 'malum:...' })`) so Malum resolves your recipe predictably.
