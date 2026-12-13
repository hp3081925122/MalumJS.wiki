# 数据覆写与 JEI 联动

> 语言 / Language：[English](Data-Overrides-and-JEI) | **简体中文**

本页 4 个数据事件均写在 `kubejs/server_scripts/` 中，支持 `/reload` 热重载，按脚本顺序修改服务端加载后的灵灾数据表。

## 1. 生物精魂掉落（`MalumEvents.spiritDrops`）

- `event.entity(选择器)`：覆盖目标生物的精魂掉落配置。
- `event.append(选择器)`：向**已有显式配置**的生物追加精魂（未显式配置的生物不会把死亡时动态推算的默认精魂合并进来）。
- `event.remove(选择器)`：禁用目标生物的精魂掉落，并**一并阻止默认回退**。
- 三者均支持实体 ID（`'minecraft:zombie'`）、实体类型标签（`'#minecraft:skeletons'`）和模组选择器（`'@minecraft'`）。

```js
MalumEvents.spiritDrops(event => {
    event.entity('minecraft:zombie')
        .primary('wicked')
        .spirit('wicked', 3)
        .spirit('earthen', 2)
        .spiritItem('minecraft:rotten_flesh') // 可选：指定承载精魂的掉落物

    event.append('#minecraft:skeletons')
        .spirit('arcane', 1)

    event.remove('minecraft:chicken')
})
```

**说明**：
- 未显式调用 `.primary(type)` 时，新增规则以第一种精魂作为主精魂。
- `.spiritItem('物品ID')` 可指定承载精魂的掉落物，前提是目标生物实际会掉落该物品。

## 2. 隐秘收割掉落（`MalumEvents.reaping`）

同样支持 `entity`（覆盖）、`append`（追加）、`remove`（禁用）及 ID / 标签 / 模组选择器。掉落概率范围为 `0` 到 `1`。

```js
MalumEvents.reaping(event => {
    // 物品、概率、最小数量、最大数量
    event.entity('minecraft:creeper').drop('minecraft:gunpowder', 0.5, 2, 5)
    event.append('minecraft:zombie').drop('minecraft:iron_nugget', 0.2, 1, 3)
    event.remove('minecraft:phantom')
})
```

## 3. 恶念转化（`MalumEvents.malignantConversion`）

按来源属性 ID 覆盖恶念转化规则，或通过 `event.remove(属性ID)` 移除已有规则。

```js
MalumEvents.malignantConversion(event => {
    event.convert('minecraft:generic.armor')
        .consumption(0.5)
        .ignoreBaseValue(true)
        .target('minecraft:generic.attack_damage', 0.1)
        .target('minecraft:generic.max_health', 0.2)

    // 删除来源属性转化规则
    // event.remove('minecraft:generic.armor')
})
```

## 4. 基座仪式材料覆写（`MalumEvents.ritualRecipes`）

仅替换**已有基座仪式**（包含灵灾原生仪式与 `MalumEvents.rituals` 注册的自定义仪式）的主材料与附加材料，不能借此创建新的仪式效果。

```js
MalumEvents.ritualRecipes(event => {
    event.set(
        'malum:cthonic_exchange',
        '2x minecraft:raw_gold_block',
        ['4x minecraft:gold_ingot', 'minecraft:blaze_powder']
    )
})
```

## JEI Malum 自动同步联动

客户端安装 **JEI Malum（`1.20.1-forge-1.3+`）** 且双端安装相同版本的 MalumJS（`0.5.0+`）后，服务端会自动向客户端同步最终生效的**精魂收割**和**隐秘收割**静态表：

- 服务端无需安装 JEI Malum，两款附属仍可独立使用。
- 玩家加入世界及服务器 `/reload` 后自动同步，重新打开 JEI 查询页即可看到最新结果；断开连接后自动清理快照。
- 同种精魂按实体自动合并数量；隐秘收割单条规则有多个候选物品时，按灵灾等概率随机抽取逻辑展示每个候选的有效概率；多条规则独立列出。
- 被脚本 `remove` 禁用的实体不会再回退到默认分类推算；未显式配置的实体仍沿用 JEI Malum 本地推算展示。
- 装备、附魔、攻击者或运行时事件回调引起的动态变化不计入静态展示。
- 同步载荷上限为 8 Mi 个字符，超限时记录警告并回退本地数据；仅在完整接收后才替换查询索引。
