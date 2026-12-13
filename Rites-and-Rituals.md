# Totemic Rites & Plinth Rituals

> Language / 语言：**English** | [简体中文](Rites-and-Rituals-zh)

Custom totemic rites and plinth rituals are registered in `kubejs/startup_scripts/` (always use full namespaced IDs, keep client & server scripts identical, and perform a full restart). Runtime callbacks execute **server-side only**. Lifecycle events go in `kubejs/server_scripts/` and support `/reload`.

## 1. Custom Totemic Rites (`MalumEvents.totemicRites`)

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

### Rules & Context
- `.spirits(...)` lists carved spirits **from bottom to top** (totem wood type & pole orientation follow Malum's native rules). Duplicate IDs or duplicate spirit sequences report a startup error.
- Both `.natural(cb)` (Runewood) and `.corrupted(cb)` (Soulwood) are required.
- Executes immediately upon activation, then every `interval` ticks (default `40`). Chain `.oneTime()` to stop automatically after the first execution using Malum's native shutdown behavior.
- `.radius(r)` or `.radius(horizontal, vertical)` defaults to `4` (allowed range `0..32`), and is also used by Malum to detect range overlap between identical rites.
- Context fields: `id`, `level`, `pos`, `totem`, `first`, `corrupted`, and lazy `getLivingEntities()` (queried on demand and cached per invocation).
- `.icon(texturePath)` defaults to Malum's arcane rite icon.

## 2. Custom Plinth Rituals (`MalumEvents.rituals`)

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

### Rules & Lifecycle
- `.input(...)` and `.spirit(...)` are required, with up to **8** `.extraItem(...)` entries. Avoid sharing overlapping primary inputs with other rituals (recipes can also be tweaked later via `MalumEvents.ritualRecipes`).
- `.canStart(ctx)` is evaluated before each item absorption step; if it returns `false`, absorption pauses (items already placed are not ejected). Once charging begins—or when resuming from a charged Ritual Shard—`canStart` is not re-checked.
- Uses Malum's native 6-tier spirit charging thresholds: `64`, `256`, `1024`, `4096`, `16384`, `65536`. Create pre-charged shards in scripts via `Malum.ritualShard('kubejs:moonwell', 2)`.
- `.duration(ticks)` defaults to `0` (runs indefinitely). A positive duration counts active ticks after charging completes:
  - Tick `1` fires `onStart` (and global `ritualStart`).
  - Multiples of `interval` (default `20`) fire `onTick`.
  - If the final tick lands on an interval, `onTick` runs before `onFinish` (`ritualComplete`), after which the plinth resets for a new cycle.
- Unloaded chunks pause elapsed time. Breaking an active/charging plinth fires `onInterrupt` (`ritualInterrupt`) and drops a Ritual Shard if tier >= 1, preserving elapsed time so resuming continues cleanly without re-firing `onStart`.
- Context fields: `id`, `level`, `pos`, `plinth`, `tier` (`0` before tier 1), `spirits`, `elapsed`, `duration`, `radius` (square radius `0..32`, default `4`), and `getLivingEntities()`.

## 3. Localization Keys (`kubejs/assets/kubejs/lang/en_us.json`)

```json
{
  "kubejs.gui.rite.life_cycle": "Rite of Life Cycle",
  "kubejs.gui.rite.corrupted_life_cycle": "Rite of Swift Stride",
  "malum.gui.book.entry.page.text.kubejs:life_cycle.hover": "Gently heals nearby players.",
  "malum.gui.book.entry.page.text.corrupt_kubejs:life_cycle.hover": "Grants speed to nearby players.",
  "kubejs.gui.ritual.moonwell": "Ritual of the Moonwell",
  "malum.gui.book.entry.page.text.kubejs:moonwell.hover": "Starts at night and restores Soul Ward to nearby players."
}
```

## 4. Server Lifecycle Events

Place in `kubejs/server_scripts/malum_ritual_events.js` (`/reload` supported). Rite events apply to **both native and custom** rites; plinth ritual events apply to **MalumJS-registered** plinth rituals.

```js
MalumEvents.riteActivate(event => {
    console.info('Rite activated: ' + event.id)
})

MalumEvents.riteExecute(event => {
    // Cancel this execution of corrupted Aqueous Rite (totem timer continues normally)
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
