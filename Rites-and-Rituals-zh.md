# 图腾与基座仪式

> 语言 / Language：[English](Rites-and-Rituals) | **简体中文**

自定义图腾仪式与基座仪式均在 `kubejs/startup_scripts/` 注册（必须写完整命名空间，双端脚本保持一致并完全重启）。运行效果仅在**服务端**执行。服务端监听事件放在 `kubejs/server_scripts/`，支持 `/reload`。

## 1. 自定义图腾仪式（`MalumEvents.totemicRites`）

```js
// kubejs/startup_scripts/malum_rituals.js
MalumEvents.totemicRites(event => {
    event.create('kubejs:life_cycle')
        .spirits('sacred', 'earthen', 'aqueous')
        .radius(6, 3)
        .interval(40)
        .icon('malum:textures/vfx/rite/sacred.png')
        .natural(ctx => {
            ctx.getLivingEntities().forEach(entity => {
                if (entity.isPlayer()) entity.heal(1)
            })
        })
        .corrupted(ctx => {
            ctx.getLivingEntities().forEach(entity => {
                if (entity.isPlayer()) entity.potionEffects.add('minecraft:speed', 60, 0)
            })
        })
})
```

### 规则与上下文
- `.spirits(...)` 按**自下而上**顺序排列精魂，图腾柱木材与朝向遵循灵灾原生规则；重复 ID 或重复精魂排列会在启动时报错。
- `.natural(回调)`（普通符文木）与 `.corrupted(回调)`（腐化魂木）均须设置。
- 激活时立即执行首次效果，之后每隔 `interval` 刻执行一次（默认 `40` 刻）；链式调用 `.oneTime()` 可在首次执行后按灵灾原流程自动停机。
- `.radius(r)` 或 `.radius(水平半径, 垂直半径)` 默认 `4`（允许 `0..32`），灵灾同时以此判定同类图腾的范围冲突。
- 上下文提供 `id`、`level`、`pos`、`totem`、`first`、`corrupted` 与按需懒查询并复用的 `getLivingEntities()`。
- `.icon(完整贴图路径)` 默认使用灵灾奥术图标。

## 2. 自定义基座仪式（`MalumEvents.rituals`）

```js
// kubejs/startup_scripts/malum_rituals.js
MalumEvents.rituals(event => {
    event.create('kubejs:moonwell')
        .spirit('sacred')
        .input('minecraft:echo_shard')
        .extraItem('2x minecraft:amethyst_shard')
        .extraItem('minecraft:gold_ingot')
        .canStart(ctx => ctx.level.isNight())
        .radius(6)
        .duration(1200)
        .interval(100)
        .icon('malum:textures/vfx/ritual/idle_mending.png')
        .onStart(ctx => console.info('Moonwell tier ' + ctx.tier))
        .onTick(ctx => {
            ctx.getLivingEntities().forEach(entity => {
                if (entity.isPlayer()) Malum.addSoulWard(entity, ctx.tier)
            })
        })
        .onFinish(ctx => console.info('Moonwell finished at ' + ctx.pos))
        .onInterrupt(ctx => console.info('Moonwell interrupted at ' + ctx.elapsed))
})
```

### 规则与生命周期
- `.input(...)` 与 `.spirit(...)` 必填，最多支持 **8** 组 `.extraItem(...)` 附加材料。请避免与其他基座仪式使用重叠的主材料；已注册仪式的材料可在服务端通过 `MalumEvents.ritualRecipes` 调整。
- 每轮吸收材料前检查 `canStart`，返回假时暂停收取（已进入基座的材料不会退回）。进入充能后以及由仪式碎片恢复时不再复检 `canStart`。
- 沿用灵灾原生 6 级充能门槛：`64`、`256`、`1024`、`4096`、`16384`、`65536` 个指定精魂。脚本中可通过 `Malum.ritualShard('kubejs:moonwell', 2)` 生成二级碎片物品堆。
- `.duration(刻)` 默认 `0`（持续运行）。设为正整数时仅计充能成功后的运行刻数：
  - 第 `1` 刻触发 `onStart`（及全局 `ritualStart`）。
  - 之后按 `interval`（默认 `20` 刻）的整数倍执行 `onTick`。
  - 若最后一刻恰逢间隔点，先执行 `onTick` 再执行 `onFinish`（及 `ritualComplete`），随后清空基座状态允许下一轮合成。
- 区块卸载自动暂停计时。拆除充能中或运行中的基座触发 `onInterrupt`（及 `ritualInterrupt`），若已达一级以上按灵灾规则掉落碎片并保留已运行时长，放回后继续计时且不会重复触发 `onStart`。
- 上下文提供 `id`、`level`、`pos`、`plinth`、`tier`（未达一级时为 `0`）、`spirits`、`elapsed`、`duration`、`radius`（方形半径 `0..32`，默认 `4`）及 `getLivingEntities()`。

## 3. 语言文件键（`kubejs/assets/kubejs/lang/zh_cn.json`）

```json
{
  "kubejs.gui.rite.life_cycle": "生息仪式",
  "kubejs.gui.rite.corrupted_life_cycle": "疾行仪式",
  "malum.gui.book.entry.page.text.kubejs:life_cycle.hover": "缓慢恢复附近玩家的生命。",
  "malum.gui.book.entry.page.text.corrupt_kubejs:life_cycle.hover": "提升附近玩家的移动速度。",
  "kubejs.gui.ritual.moonwell": "月井仪式",
  "malum.gui.book.entry.page.text.kubejs:moonwell.hover": "夜间启动，为附近玩家恢复灵魂护盾。"
}
```

## 4. 服务端监听事件

放在 `kubejs/server_scripts/malum_ritual_events.js`（支持 `/reload`）。图腾事件覆盖**灵灾原生与自定义图腾**；基座生命周期事件覆盖**本附属注册的自定义基座仪式**。

```js
MalumEvents.riteActivate(event => {
    console.info('Rite activated: ' + event.id)
})

MalumEvents.riteExecute(event => {
    // 取消腐化水系图腾本次效果，图腾本身计时照常推进
    if (String(event.id) == 'malum:aqueous_rite' && event.corrupted) event.cancel()
})

MalumEvents.ritualStart(event => {
    console.info('Ritual started: ' + event.id)
})

MalumEvents.ritualComplete(event => {
    console.info('Ritual completed: ' + event.id)
})

MalumEvents.ritualInterrupt(event => {
    console.info('Ritual interrupted: ' + event.id)
})
```
