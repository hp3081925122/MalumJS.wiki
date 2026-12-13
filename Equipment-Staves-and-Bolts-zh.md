# 装备、法杖与法术弹

> 语言 / Language：[English](Equipment-Staves-and-Bolts) | **简体中文**

物品与法术弹注册写在 `kubejs/startup_scripts/`（双端同步后完全重启）；全局法杖/法术弹事件写在 `kubejs/server_scripts/`（支持 `/reload`）。

## 1. 镰刀、符文与 Curios 饰品

```js
// kubejs/startup_scripts/malum_equipment.js
StartupEvents.registry('item', event => {
    event.create('harvest_scythe', 'malum:scythe')
        .displayName('丰收之镰')
        .texture('malum:item/crude_scythe')
        .tier('diamond')
        .attackDamageBaseline(3)
        .speedBaseline(-3.1)
        .maxDamage(1800)
        .spiritBonus(1)
        .sneakSkill(200, ctx => {
            Malum.addSoulWard(ctx.entity, 2)
        })
        .onSpiritHarvest(ctx => {
            if (ctx.target.type == 'minecraft:zombie') ctx.event.add('wicked', 1)
        })

    event.create('rune_of_recovery', 'malum:rune')
        .displayName('复苏符文')
        .texture('malum:item/runes/rune_of_aliment_cleansing')
        .spirit('sacred')
        .onKill(ctx => ctx.entity.heal(1))

    event.create('ring_of_echoes', 'malum:ring')
        .displayName('回响指环')
        .texture('malum:item/ring_of_echoing_arcana')
        .equipSound('gilded')
        .modifyAttribute('malum:soul_ward_capacity', 'kubejs:echo_capacity', 2, 'addition')
        .onSpiritCollected(ctx => {
            if (ctx.entity.isPlayer()) Malum.addSoulWard(ctx.entity, 0.5)
        })

    event.create('ward_pendant', 'malum:necklace')
        .displayName('守护吊坠')
        .texture('malum:item/necklace_of_the_mystic_mirror')
        .onSoulWardBreak(ctx => ctx.entity.potionEffects.add('minecraft:resistance', 60, 0))

    event.create('moss_belt', 'malum:belt')
        .displayName('苔藓腰带')
        .texture('malum:item/belt_of_the_prospector')
        .onTick(100, ctx => {
            if (ctx.entity.isInWater()) ctx.entity.heal(0.5)
        })

    event.create('twilight_brooch', 'malum:brooch')
        .displayName('暮光胸针')
        .texture('minecraft:item/amethyst_shard')
        .onEquip(ctx => ctx.entity.potionEffects.add('minecraft:night_vision', 400, 0))

    event.create('arcane_charm', 'malum:charm')
        .displayName('奥术护符')
        .texture('minecraft:item/echo_shard')
        .onSpiritHarvest(ctx => {
            if (ctx.event.count('arcane') > 0) ctx.event.add('arcane', 1)
        })
})
```

### 装备规则
- **镰刀（`malum:scythe`）**：继承灵灾镰刀，自动加入 `malum:scythe` 和 `malum:magic_capable_weapon` 标签。基础伤害默认 `3`（叠加材料伤害），攻速基准默认 `-3.2`；应先设 `tier` 再按需用 `attackDamageBonus` 覆写材料加成。`spiritBonus` 通过主手精魂掠夺属性生效。投掷回旋仍需原模组附魔。
- **镰刀潜行主动技能（`sneakSkill(冷却刻数, 回调)`）**：潜行右键触发。冷却为正整数，按玩家与物品类型共享；服务端先进入冷却再执行脚本（脚本报错也会消耗冷却）。普通右键保留灵灾投掷/升空逻辑，冷却中受原版物品冷却统一约束。
- **符文与五类饰品（`malum:rune` / `ring` / `necklace` / `belt` / `brooch` / `charm`）**：自动加入对应 Curios 物品标签，装饰槽不触发回调。
  - 符文通过 `.spirit(短名)` 指定灵灾粒子精魂类型（默认 `'arcane'`）。
  - 其余饰品通过 `.equipSound(音效)` 选择：`cloth`、`ornate`、`gilded`、`alchemical`、`rotten`、`metallic`、`rune`、`void`。
- `modifyAttribute` 沿用 KubeJS 修饰符标识规则，不同加成应使用不同 ID 以避免互相覆盖。
- 全部回调均在**服务端**运行；同名回调重复设置保留最后一个。

### 全部 11 种装备回调

所有回调提供 `ctx.entity`（持有者/佩戴者）与 `ctx.stack`，饰品额外提供 `ctx.slot`。收割、拾取、护盾回调中的 `ctx.event` 复用全局事件接口，且**先执行装备回调，再执行全局事件**。

| 回调 | 可用装备 | 触发时机与额外字段 |
| --- | --- | --- |
| `onAttack` | 全部 | 造成伤害时（`target`、`source`、`damage`） |
| `onKill` | 全部 | 击杀时（`target`、`source`），镰刀支持近战、横扫与投掷命中 |
| `onSpiritHarvest` | 全部 | 有攻击者且结算出精魂后（`target`、`event`） |
| `onEquip`、`onUnequip` | 符文与饰品 | Curios 装入、取下 |
| `onTick(ticks, cb)` | 符文与饰品 | 每隔指定刻数触发（`ticks > 0`，按实体存活刻数取模） |
| `onHurt` | 符文与饰品 | 受到伤害时（`source`、`damage`，环境伤害时 `target` 可能为空） |
| `onSpiritCollected` | 符文与饰品 | 收集精魂时（`event.item` 快照） |
| `onSoulWardDamage` | 符文与饰品 | 护盾承伤时（`event.setAbsorbed(value)`） |
| `onSoulWardBreak`、`onSoulWardRestore` | 符文与饰品 | 破盾、恢复时（`event.ward`、`event.capacity`） |

---

## 2. 自定义法杖与法术弹

法术弹是可复用的脚本配置，底层复用灵灾原生弹体实体与渲染器（不会新增 `/summon` 实体 ID）。

```js
// kubejs/startup_scripts/star_staff.js
MalumEvents.spellBolts(event => {
    event.create('kubejs:star_bolt')
        .style('hex') // 'hex' | 'auric' | 'draining'
        .velocity(2.5)
        .inaccuracy(0)
        .damageMultiplier(0.6)
        .onLaunch(ctx => {
            if (ctx.caster) Malum.effect(ctx.level, ctx.caster.blockPosition(), 'minor_hexing_smoke', 'arcane')
        })
        .onFlight(3, ctx => {
            const bolt = ctx.projectile
            bolt.setDeltaMovement(bolt.getDeltaMovement().add(0, 0.04, 0))
        })
        .onHit(ctx => {
            if (ctx.target.isAlive()) ctx.target.potionEffects.add('minecraft:slowness', 40, 0)
        })
        .onBlockHit(ctx => {
            Malum.effect(ctx.level, ctx.blockHit.getBlockPos(), 'minor_hexing_smoke', 'aerial')
        })
})

StartupEvents.registry('item', event => {
    event.create('star_staff', 'malum:staff')
        .bolt('kubejs:star_bolt')
        .magicDamage(5)
        .chargeTicks(20)
        .minCharge(0.75)
        .cooldownTicks(60)
        .volley(3, 18, 2)
        .canCast(ctx => !ctx.caster.isInWater())
        .onCast(ctx => {
            if (ctx.charge == 1 && ctx.caster.isPlayer()) Malum.addSoulWard(ctx.caster, 0.5)
        })
        .texture('malum:item/mnemonic_hex_staff')
        .displayName('星辉法杖')
})
```

### 法杖与法术弹参数表

法杖自动加入 `malum:staff` 与 `malum:magic_capable_weapon` 标签，沿用灵灾蓄力粒子、音效、储备充能、耐久和冷却（默认铁材质，可用 `.tier(...)` 更换）。未写 `.bolt(...)` 时默认使用 `'malum:hex'`，也可直接指定 `'malum:auric'` 或 `'malum:draining'`，三者分别保留咒术、点燃、沉默等原生行为。

| 方法 | 含义 | 默认值 |
| --- | --- | --- |
| `magicDamage(value)` | 法杖附加的魔法伤害属性 | `5` |
| `chargeTicks(ticks)` | 满蓄力时间（`1..71999` 刻） | `15` |
| `minCharge(ratio)` | 最低释放比例（`(0, 1]`；提前释放不会自动降低每发伤害） | `1` |
| `cooldownTicks(ticks)` | 储备充能耗尽后的冷却（至少 `1` 刻） | `80` |
| `volley(count, degrees, interval)` | `1..32` 发，水平总夹角 `0..360` 度，首末发总延迟不超过 `200` 刻 | `1` 发、无偏移和延迟 |
| `velocity(speed)` | 正数初速度 | `3` |
| `inaccuracy(value)` | 非负随机偏移量 | `0` |
| `damageMultiplier(ratio)` | 每发伤害 = 施法者当前魔法伤害 × 非负倍率 | `1` |

> **注意**：灵灾命中前会重置目标无敌帧，多发齐射可能显著提升总伤害；延迟弹在施法瞬间即创建，请避免在 `onFlight` 中执行大范围实体搜索。

### 法杖与法术弹服务端事件

放在 `kubejs/server_scripts/`，同样可监听**灵灾原生**法杖与法术弹。

```js
MalumEvents.beforeStaffCast(event => {
    if (event.stack.id == 'kubejs:star_staff' && event.caster.isShiftKeyDown()) event.cancel()
})

MalumEvents.staffCast(event => {
    if (event.stack.id == 'kubejs:star_staff') console.info('Cast charge: ' + event.charge)
})

MalumEvents.boltLaunch(event => {
    if (event.type == 'kubejs:star_bolt') console.info('Star bolt launched')
})

MalumEvents.boltHit(event => {
    if (event.type == 'kubejs:star_bolt') console.info('Star bolt hit ' + event.target.type)
})

MalumEvents.boltBlockHit(event => {
    if (event.type == 'kubejs:star_bolt') console.info('Star bolt landed at ' + event.blockHit.getBlockPos())
})
```

- 蓄力达标且魔法伤害不为零时，依次检查法杖 `canCast` 与全局 `beforeStaffCast`；前者返回 `false` 或后者调用 `cancel()` 都会取消整轮施法，不消耗充能、耐久和冷却。
- 末发弹体射出后执行一次 `onCast` 和 `staffCast`，随后由灵灾结算耐久、充能和冷却。施法上下文含 `caster`、`level`、`stack`（副本）、`hand`、`charge`、`magicDamage`、`count`。
- 弹体上下文含 `projectile`、`level`、`type`、`caster`（施法者离线或跨维度时可能为空）、`stack`（副本）、`position`，命中生物提供 `target`，命中方块提供 `blockHit`。始终先执行法术弹自身回调，再触发全局事件；区块重载不会重复触发发射回调。
- 服务端可通过 `Malum.fireBolt(caster, stack, 'kubejs:star_bolt')` 直接发射额外弹体（发射回调中嵌套调用会返回 `false` 防止递归）。
