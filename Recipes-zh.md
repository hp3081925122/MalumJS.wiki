# 配方系统

> 语言 / Language：[English](Recipes) | **简体中文**

配方脚本放在 `kubejs/server_scripts/`，修改后使用 `/reload` 重载生效。

MalumJS 通过 `event.recipes.malum` 暴露全部 8 种灵灾原生配方类型。

## 精魂参数写法

- 精魂写成 `{type: 'arcane', count: 2}`，省略 `count` 时默认为 `1`。
- 灵灾原生精魂短名：`sacred`、`wicked`、`arcane`、`eldritch`、`aerial`、`aqueous`、`earthen`、`infernal`。
- 通过 `malum:spirit` 注册的自定义精魂同样使用短名（如 `{type: 'frost', count: 2}`）。
- 带数量的材料同时支持物品和标签（如 `'2x minecraft:coal'`、`'2x #forge:ingots/gold'`）。

## 全部 8 类配方示例

```js
ServerEvents.recipes(event => {
    const m = event.recipes.malum

    // 1. 精魂灌注：产物、主材料、精魂、附加材料（可选）、是否继承主材料 NBT（可选）
    m.spirit_infusion(
        'minecraft:diamond',
        '2x minecraft:coal',
        [{ type: 'arcane', count: 4 }, { type: 'earthen', count: 2 }],
        ['2x #forge:ingots/gold', 'minecraft:amethyst_shard'],
        false
    ).id('kubejs:malum/diamond')

    // 2. 精魂聚焦：产物、输入、精魂、耗时（刻）、耐久消耗
    m.spirit_focusing(
        '2x minecraft:quartz',
        'malum:iron_impetus',
        [{ type: 'earthen', count: 2 }],
        600,
        1
    ).id('kubejs:malum/quartz')

    // 3. 精魂修复：待修复物品列表、修复材料、精魂、耐久比例，末尾可追加物品路径和命名空间正则
    m.spirit_repair(
        ['minecraft:diamond_pickaxe'],
        'minecraft:diamond',
        [{ type: 'arcane', count: 4 }],
        0.5
    ).id('kubejs:malum/pickaxe')

    // 4. 符文制作：产物、主材料、副材料
    m.runeworking(
        'minecraft:emerald',
        'malum:tainted_rock_tablet',
        '4x malum:sacred_spirit'
    ).id('kubejs:malum/emerald')

    // 5. 精魂嬗变（释缚仪式）：产物、输入，末尾可追加分组名
    m.spirit_transmutation('minecraft:calcite', 'minecraft:diorite')
        .id('kubejs:malum/calcite')

    // 6. 虚空恩惠（哭泣之井）：产物、输入
    m.favor_of_the_void('minecraft:echo_shard', 'minecraft:amethyst_shard')
        .id('kubejs:malum/echo_shard')

    // 7 & 8. 矿簇熔炼 / 高炉：产物（可写成带数量的标签）、原料、经验、耗时（刻）
    m.node_smelting('3x minecraft:iron_nugget', 'minecraft:iron_horse_armor', 0.25, 200)
        .id('kubejs:malum/iron_smelting')
    m.node_blasting('3x #forge:nuggets/iron', 'minecraft:iron_horse_armor', 0.25, 100)
        .id('kubejs:malum/iron_blasting')
})
```

## 关键默认值与注意事项

| 配方方法 | 参数签名 | 默认值与说明 |
| --- | --- | --- |
| `spirit_infusion` | `(output, input, spirits, extraItems, carryOverData)` | 附加材料默认为空列表；是否继承主材料物品数据默认开启（`true`）。 |
| `spirit_focusing` | `(output, input, spirits, time, durabilityCost)` | `time` 单位为刻，`durabilityCost` 消耗引燃物耐久。 |
| `spirit_repair` | `(inputs, repairMaterial, spirits, durabilityPercentage, itemIdRegex, modIdRegex)` | 可用空列表配合正则筛选，如 `[], 'minecraft:iron_ingot', [{type: 'earthen'}], 0.25, 'iron_.+', 'minecraft'`。 |
| `runeworking` | `(output, primaryInput, secondaryInput)` | 符文工坊合成。 |
| `spirit_transmutation` | `(output, input, group)` | 释缚仪式转换，可选 `group` 分组名。 |
| `favor_of_the_void` | `(output, input)` | 哭泣之井投入转换。 |
| `node_smelting` | `(output, input, experience, cookingTime)` | 产物支持物品或带数量的标签（如 `'3x #forge:nuggets/iron'`）。 |
| `node_blasting` | `(output, input, experience, cookingTime)` | 高炉版本，同样支持带数量的标签产物。 |

> **提示**：同一输入存在多个配方时，应先通过 `event.remove({ id: 'malum:...' })` 移除冲突项，确保灵灾匹配到预期配方。
