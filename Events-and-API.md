# Events, Global API & VFX

> Language / 语言：**English** | [简体中文](Events-and-API-zh)

All gameplay events below belong in `kubejs/server_scripts/` and support `/reload`. Among the events on this page, **only `beforeSpiritHarvest`** is cancellable via `event.cancel()`. (For staff/bolt events see [Equipment, Staves & Spell Bolts](Equipment-Staves-and-Bolts); for rite/ritual events see [Totemic Rites & Plinth Rituals](Rites-and-Rituals).)

## Soul & Harvesting Events

```js
MalumEvents.beforeSpiritHarvest(event => {
    // Cancels spirit harvesting only; normal loot and independent reaping still run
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
    // Fires each time exposure timer refreshes (a single hit can refresh it multiple times)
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

### Details
- `beforeSpiritHarvest`, `spiritHarvest`, and `reapingDrop` expose `level`, `target`, and `attacker` (`null` if no attacker). `beforeSpiritHarvest` also exposes a `weapon` snapshot and fires before bonus spirits and durability deduction.
- `spiritHarvest` fires only for non-empty spirit drop lists after harvesting bonuses are computed:
  - Query: `count(type)`, `getSpiritCount()`, `getSpirits()` (returns copies).
  - Mutate: `add(type, count)`, `remove(type)`, `clear()`, `multiply(type, factor)` (rounds total per type).
  - Max single `add` or `multiply` result is **256** per call/type; clearing does not refund durability already consumed.
- `spiritCollected` runs before Malum inserts the spirit into a spirit pouch or inventory; `item` is a snapshot. Standard vanilla ground-item pickup bypasses this event.
- Inside `soulExposed`, do **not** call `Malum.exposeSoul` on the same entity (would recurse).
- `reapingDrop` runs for each reaping drop that passed its chance roll; use `getItem()` and `setItem(nonEmptyStack)`.

## Soul Ward Events

```js
MalumEvents.soulWardDamage(event => {
    // Absorb 1 extra damage with Soul Ward
    event.setAbsorbed(event.getAbsorbed() + 1)
})

MalumEvents.soulWardBreak(event => {
    event.player.potionEffects.add('minecraft:resistance', 100, 0)
})

MalumEvents.soulWardRestore(event => {
    if (event.ward >= event.capacity) event.player.tell('Soul Ward is full!')
})
```

- All three expose `player`, `ward`, and `capacity`. `soulWardDamage` additionally provides `source`, `damage`, `getAbsorbed()`, and `setAbsorbed(value)`.
- Modified absorption is clamped to `[0, damage]`; actual ward depletion still follows Malum's Soul Ward integrity attribute and curio logic.
- `soulWardBreak` only triggers on depletion from taking damage; `soulWardRestore` only triggers during Malum's recovery process. Direct edits via `Malum.setSoulWard` / `Malum.addSoulWard` do **not** trigger these two events.

## Spirit Altar Infusion Events

```js
MalumEvents.infusionStart(event => {
    console.info('Infusion started: ' + event.recipeId)
})

MalumEvents.infusionComplete(event => {
    console.info('Infusion completed: ' + event.output.id)
})
```

- `infusionStart` fires when an altar selects a recipe, switches recipes, or begins the next continuous craft. Because chunk reloads can re-select recipes, do not grant one-time rewards inside `infusionStart`.
- `infusionComplete` fires right after Malum executes the craft.
- Both expose `level`, `pos`, `recipeId`, `input`, and `output` (item snapshots; mutating them does not alter the recipe/result). Automated crafting triggers these events as well (no player assumed).

## Global `Malum` Utility API

Mutating methods must run on the **server side**.

| Call | Description |
| --- | --- |
| `Malum.getSoulWard(player)` | Returns current Soul Ward value |
| `Malum.getMaxSoulWard(player)` | Returns Soul Ward capacity attribute value |
| `Malum.setSoulWard(player, amount)` | Sets Soul Ward clamped to `[0, capacity]`, syncs to clients, returns resulting value |
| `Malum.addSoulWard(player, delta)` | Adds `delta` clamped to `[0, capacity]`, syncs, returns resulting value |
| `Malum.exposeSoul(entity)` | Applies soul exposure to target living entity |
| `Malum.getExposureTicks(entity)` | Returns remaining soul exposure ticks |
| `Malum.getSpirits(entity)` | Queries base spirit drops before harvesting bonuses |
| `Malum.spiritTypes()` | Returns a list of all registered spirit short names (built-in + custom); call after item registry |
| `Malum.hasSpirit(name)` | Returns `true` if a spirit short name is registered (e.g. `'frost'`) |
| `Malum.isSpirit(stack)` | Returns `true` if `stack` is a built-in or custom Malum spirit shard |
| `Malum.getSpiritType(stack)` | Returns the spirit short name, or `""` for non-spirit items |
| `Malum.getSpiritColor(type)` | Returns the spirit primary color as `0xRRGGBB` int |
| `Malum.spirit(type, count)` | Builds a spirit `ItemStack` (`count > 0`) |
| `Malum.spawnSpirit(level, pos, type, count)` | Spawns `1..256` spirit entities at `Vec3` `pos` (e.g. `player.position()`) |
| `Malum.spawnSpirit(level, pos, type, count, collector)` | Same as above, directed toward `collector` (must be in the same `level`) |
| `Malum.ritualShard(id, tier)` | Creates a Ritual Shard `ItemStack` for ritual `id` and `tier` (`1..6`) |
| `Malum.fireBolt(caster, stack, boltId)` | Fires a spell bolt along `caster`'s look vector using a Malum staff `stack` (bypasses charge/cooldown/durability; returns `boolean`) |
| `Malum.effect(level, pos, name, spirit)` | Plays a native Malum VFX packet at `BlockPos` colored by `spirit` short name; returns `boolean` |
| `Malum.coloredEffect(level, pos, name, primary, secondary)` | Plays a dual-color VFX packet at `BlockPos` (`0xRRGGBB` ints); returns `boolean` |

> **Performance note:** Malum spawns spirits individually as entities. Avoid spawning large batches every tick; `spawnSpirit` enforces a hard cap of `1..256` per call.

## Native Malum VFX

Invoke from server-side callbacks using a `BlockPos` (for example in `infusionComplete`, totemic rites, or plinth rituals):

```js
Malum.effect(ctx.level, ctx.pos, 'spirit_mote_sparkles', 'arcane')
Malum.coloredEffect(ctx.level, ctx.pos, 'concentrated_rising_sparkles', 0x72E4FC, 0x8153DF)
```

| Effect ID | Valid Target Position | Color Mode |
| --- | --- | --- |
| `minor_hexing_smoke`, `major_hexing_smoke`, `dripping_smoke` | Any `BlockPos` in a loaded chunk | `effect` or `coloredEffect` |
| `concentrated_rising_sparkles`, `spirit_mote_sparkles`, `blighting_mist` | Any `BlockPos` in a loaded chunk | `effect` or `coloredEffect` |
| `spirit_altar_crafts`, `spirit_crucible_crafts` | Spirit Altar / Spirit Crucible core (requires valid spirit) | `effect` only |
| `totem_pole_activated` | Totem Pole with an assigned spirit type | `effect` only |
| `ritual_plinth_begins_charging`, `ritual_plinth_failure` | Ritual Plinth | `effect` only |

Returns `true` when the packet is dispatched to tracking clients, or `false` if the chunk is unloaded or the block does not match the effect requirement.
