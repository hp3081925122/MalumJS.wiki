# 自定义精魂与灵魂附魔

> 语言 / Language：[English](Custom-Spirits-and-Enchantments) | **简体中文**

自定义精魂与自定义灵魂附魔均在 `kubejs/startup_scripts/` 中注册，客户端和服务端需保持脚本一致，改动后**完全重启**生效。

## 1. 自定义精魂（`malum:spirit`）

```js
// kubejs/startup_scripts/spirits.js
StartupEvents.registry('item', event => {
    event.create('kubejs:frost_spirit', 'malum:spirit')
        .primaryColor(0x95E6FF)
        .secondaryColor(0x455BCC)
        .totemStyle('aqueous')
        .flavour('凝结于初雪之中的回忆')
        .collectionEffect('minecraft:speed', 100, 0)
        .onCollected(event => {
            if (event.entity.isPlayer()) Malum.addSoulWard(event.entity, 0.5)
        })
        .displayName('霜寒精魂')
})
```

### 命名与外观规则
- 物品 ID **必须以 `_spirit` 结尾**，前面只能包含小写英文字母、数字和下划线（`[a-z0-9_]+`）。
- 灵灾内部按去掉命名空间与 `_spirit` 后缀的**短名**识别精魂（例如 `kubejs:frost_spirit` 对应 `'frost'`）。即使命名空间不同，同名短名也会冲突并导致注册失败，切勿占用原生精魂名称。
- **存档安全**：删除或改名自定义精魂前请先备份存档，并检查已有精魂物品、罐子、图腾柱和精魂微粒方块。
- 默认复用灵灾精魂贴图：`primaryColor` 控制物品和粒子主色，`secondaryColor` 控制粒子渐变副色。
- `totemStyle` 同时指定符文木与魂木图腾柱外观及发光纹理，可选 `sacred`、`wicked`、`arcane`、`eldritch`、`aerial`、`aqueous`、`earthen`、`infernal`，默认 `'arcane'`。外观不会自动继承原精魂的图腾仪式。
- 每新增一种精魂，会自动增加两种木材图腾各 4 个朝向和 1 种精魂微粒方块状态。

### 收集效果与回调
- `collectionEffect(效果ID, 持续刻数, 增幅等级)` 可添加多种状态效果，同效果 ID 保留最后一次设置。持续刻数须 `> 0`，增幅等级范围 `0..255`（`0` 代表 I 级）。
- 灵灾精魂收集时的执行顺序：
  1. 施加该精魂自身的 `collectionEffect` 状态效果。
  2. 执行该精魂自身的 `onCollected(event)`。
  3. 执行已佩戴饰品的 `onSpiritCollected` 回调。
  4. 触发全局 `MalumEvents.spiritCollected` 事件。
- 每次灵灾调用精魂收集逻辑时触发一次，物品堆数量不会自动放大效果，`event.item` 为副本。普通地面拾取、指令给予或绕开灵灾收集流程的获取不会触发。

### 在服务端脚本中使用自定义精魂

```js
// kubejs/server_scripts/frost.js
MalumEvents.spiritDrops(event => {
    if (Malum.hasSpirit('frost')) {
        event.append('minecraft:stray').spirit('frost', 1)
    }
})
```

物品注册完成后，自定义精魂短名可直接在以下各处使用：
- `Malum.spiritTypes()`、`Malum.hasSpirit('frost')`、`Malum.spirit('frost', 2)`
- 配方精魂项：`{ type: 'frost', count: 2 }`
- 自定义符文（`.spirit('frost')`）、图腾仪式、基座仪式与特效（`Malum.effect(..., 'frost')`）
- JEI Malum 同步会自动保留自定义精魂的命名空间。

---

## 2. 自定义灵魂附魔（`malum:soul`）

```js
// kubejs/startup_scripts/soul_enchantments.js
StartupEvents.registry('enchantment', event => {
    event.create('glimmer_harvest', 'malum:soul')
        .malumCategory('scythe')
        .onSpiritHarvest(ctx => {
            ctx.event.add('glimmer', Math.min(ctx.enchantmentLevel, 3))
        })
        .onKill(ctx => ctx.entity.heal(0.5 * ctx.enchantmentLevel))
        .rare()
        .maxLevel(3)
        .displayName('流光收割')
})
```

### 适用类别

`malum:soul` 继承 KubeJS 基础附魔构建器，默认沿用灵灾精魂掠夺附魔的适用类别与双手槽位。可用 `.malumCategory(类别)` 或 KubeJS 的 `.category(...)` / `.weapon()` 指定类别（以最后一次设置为准）：

| 类别 | 灵灾判定 |
| --- | --- |
| `soul_hunter` | 可收割灵魂的物品 |
| `scythe` | 镰刀 |
| `staff` | 法杖（沿用灵灾原生法杖兼容判定） |
| `magic` | 可使用魔法的武器 |

### 附魔回调与顺序

| 回调 | 触发时机与上下文 |
| --- | --- |
| `onAttack(ctx)` | 读取直接近战主手武器、回旋镰刀本体或灵灾法术弹携带的法杖（普通远程投射物不触发）。提供 `entity`、`stack`、`target`、`source`、`damage`、`enchantmentLevel`。 |
| `onKill(ctx)` | 按相同武器判定在击杀时触发。提供 `entity`、`stack`、`target`、`source`、`enchantmentLevel`。 |
| `onSpiritHarvest(ctx)` | 读取灵灾实际传入的收割物品，仅在已有非空精魂掉落时执行。提供 `entity`、`stack`、`target`、`event`、`enchantmentLevel`。 |

- **收割回调执行顺序**：镰刀 `onSpiritHarvest` -> 附魔 `onSpiritHarvest`（多个附魔间无固定顺序） -> 饰品 `onSpiritCollected`/`onSpiritHarvest` -> 全局 `MalumEvents.spiritHarvest`（若精魂列表仍非空）。
- `ctx.enchantmentLevel` 为当前附魔等级（装备自身回调中该值为 `0`）。
- 法杖附魔在弹体命中/击杀时读取弹体携带的物品堆，射出后切手不会改用新物品上的附魔。
