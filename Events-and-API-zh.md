# 游戏事件、全局工具与特效

> 语言 / Language：[English](Events-and-API) | **简体中文**

本页事件均在 `kubejs/server_scripts/` 注册并支持 `/reload`。本节中**只有 `beforeSpiritHarvest`** 支持 `event.cancel()`。（法杖与法术弹事件见[装备、法杖与法术弹](Equipment-Staves-and-Bolts-zh)；图腾与基座监听事件见[图腾与基座仪式](Rites-and-Rituals-zh)。）

## 灵魂与收割事件

```js
MalumEvents.beforeSpiritHarvest(event => {
    // 取消本次精魂收割，不影响普通战利品和独立的隐秘收割
    if (event.target.type == 'minecraft:bat') event.cancel()
})

MalumEvents.spiritHarvest(event => {
    if (event.target.type == 'minecraft:zombie') {
        event.multiply('wicked', 2)
        event.add('earthen', 1)
    }
})

MalumEvents.spiritCollected(event => {
    if (event.entity.isPlayer() && Malum.getSpiritType(event.item) == 'sacred') {
        Malum.addSoulWard(event.entity, 0.5)
    }
})

MalumEvents.soulExposed(event => {
    // 每次刷新暴露时间都会触发，同一次攻击可能刷新多次
    if (event.entity.type == 'minecraft:warden') {
        event.entity.potionEffects.add('minecraft:glowing', 40, 0)
    }
})

MalumEvents.reapingDrop(event => {
    if (event.target.type == 'minecraft:zombie') {
        event.setItem(Item.of('minecraft:iron_nugget', 2))
    }
})
```

### 事件细节
- `beforeSpiritHarvest`、`spiritHarvest`、`reapingDrop` 均提供 `level`、`target`、`attacker`（无攻击者时为 `null`）。`beforeSpiritHarvest` 额外提供 `weapon` 快照，在本次收割加成和耐久消耗前触发。
- `spiritHarvest` 仅对已有非空精魂列表触发（加成已结算）：
  - 查询：`count(type)`、`getSpiritCount()`、`getSpirits()`（快照副本）。
  - 修改：`add(type, count)`、`remove(type)`、`clear()`、`multiply(type, factor)`（按同类总数乘倍率并四舍五入）。
  - 单次 `add` 与 `multiply` 结算上限均为 **256** 个；清空掉落不会返还已消耗耐久。
- `spiritCollected` 在灵灾将精魂放入精魂袋或背包前触发，`item` 是快照；普通地面物品拾取不经过此事件。
- 不要在 `soulExposed` 回调里对同一实体再次调用 `Malum.exposeSoul`，以免递归。
- `reapingDrop` 对每个通过概率判定的隐秘收割物品组触发，可用 `getItem()` 读取、`setItem(非空物品栈)` 替换。

## 灵魂护盾事件

```js
MalumEvents.soulWardDamage(event => {
    // 让护盾多吸收 1 点伤害
    event.setAbsorbed(event.getAbsorbed() + 1)
})

MalumEvents.soulWardBreak(event => {
    event.player.potionEffects.add('minecraft:resistance', 100, 0)
})

MalumEvents.soulWardRestore(event => {
    if (event.ward >= event.capacity) event.player.tell('灵魂护盾已充满')
})
```

- 三个事件均提供 `player`、`ward`、`capacity`；`soulWardDamage` 额外提供 `source`、`damage`、`getAbsorbed()` 与 `setAbsorbed(value)`。
- 修改后的吸收量自动限制在 `[0, damage]` 之间，护盾损耗仍按灵灾完整度属性与饰品逻辑结算。
- `soulWardBreak` 仅对应受击耗尽，`soulWardRestore` 仅对应灵灾恢复流程；直接调用 `Malum.setSoulWard` / `Malum.addSoulWard` 不会触发这两个事件。

## 精魂灌注事件

```js
MalumEvents.infusionStart(event => {
    console.info('Infusion started: ' + event.recipeId)
})

MalumEvents.infusionComplete(event => {
    console.info('Infusion completed: ' + event.output.id)
})
```

- 祭坛选中配方、切换配方或连续合成开始下一轮时触发 `infusionStart`。区块重新加载后祭坛可能重新选中配方，切勿用 `infusionStart` 发放一次性奖励。
- `infusionComplete` 在灵灾完成合成后触发。
- 两者均提供 `level`、`pos`、`recipeId`、`input`、`output`（物品快照，修改不影响实际配方或产物），自动化合成也会触发。

## 全局 `Malum` 工具方法

修改类方法必须在**服务端**调用。

| 调用 | 作用 |
| --- | --- |
| `Malum.getSoulWard(player)` | 读取玩家当前灵魂护盾值 |
| `Malum.getMaxSoulWard(player)` | 读取玩家灵魂护盾容量 |
| `Malum.setSoulWard(player, amount)` | 设置护盾（限制在 `[0, 容量]`）并同步客户端，返回实际值 |
| `Malum.addSoulWard(player, delta)` | 增减护盾（限制在 `[0, 容量]`）并同步客户端，返回实际值 |
| `Malum.exposeSoul(entity)` | 使目标实体进入灵魂暴露状态 |
| `Malum.getExposureTicks(entity)` | 获取灵魂暴露剩余刻数 |
| `Malum.getSpirits(entity)` | 查询实体基础精魂掉落（未计算收割加成） |
| `Malum.spiritTypes()` | 列出全部已注册精魂短名（原生 + 脚本），需在物品注册完成后调用 |
| `Malum.hasSpirit(name)` | 检查精魂短名是否已注册（如 `'frost'`） |
| `Malum.isSpirit(stack)` | 判断物品堆是否为原生或自定义精魂 |
| `Malum.getSpiritType(stack)` | 读取精魂短名，非精魂物品返回空字符串 `""` |
| `Malum.getSpiritColor(type)` | 获取精魂主色 RGB 整数（`0xRRGGBB`） |
| `Malum.spirit(type, count)` | 按精魂短名构造物品堆（`count > 0`） |
| `Malum.spawnSpirit(level, pos, type, count)` | 在三维坐标 `Vec3`（如 `player.position()`）生成 `1..256` 个精魂 |
| `Malum.spawnSpirit(level, pos, type, count, collector)` | 同上，并指定收集者（须在同一维度） |
| `Malum.ritualShard(id, tier)` | 按仪式编号和等级（`1..6`）创建仪式碎片物品堆 |
| `Malum.fireBolt(caster, stack, boltId)` | 用指定灵灾法杖沿视线发射一发法术弹（绕过蓄力、施法事件、冷却与耐久，返回布尔值） |
| `Malum.effect(level, pos, name, spirit)` | 在方块坐标播放取色自指定精魂短名的灵灾特效，返回是否发包成功 |
| `Malum.coloredEffect(level, pos, name, primary, secondary)` | 在方块坐标播放双色特效（主/副色 `0xRRGGBB`），返回是否发包成功 |

> **性能提醒**：灵灾逐个生成精魂实体，请避免每刻大量调用 `spawnSpirit`；单次调用硬上限为 `1..256` 个。

## 原生特效（VFX）

在服务端回调（如 `infusionComplete`、图腾或基座仪式回调）中传入方块坐标调用：

```js
Malum.effect(ctx.level, ctx.pos, 'spirit_mote_sparkles', 'arcane')
Malum.coloredEffect(ctx.level, ctx.pos, 'concentrated_rising_sparkles', 0x72E4FC, 0x8153DF)
```

| 特效 ID | 适用位置 | 支持接口 |
| --- | --- | --- |
| `minor_hexing_smoke`、`major_hexing_smoke`、`dripping_smoke` | 已加载区块中的任意方块坐标 | `effect` / `coloredEffect` |
| `concentrated_rising_sparkles`、`spirit_mote_sparkles`、`blighting_mist` | 已加载区块中的任意方块坐标 | `effect` / `coloredEffect` |
| `spirit_altar_crafts`、`spirit_crucible_crafts` | 对应祭坛或坩埚核心（原生渲染需有效精魂） | 仅 `effect` |
| `totem_pole_activated` | 已有精魂类型的图腾柱 | 仅 `effect` |
| `ritual_plinth_begins_charging`、`ritual_plinth_failure` | 仪式基座 | 仅 `effect` |

返回 `true` 表示已向追踪该区块的客户端发送特效包；区块未加载或目标方块不匹配时返回 `false`。
