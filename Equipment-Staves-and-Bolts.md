# Equipment, Staves & Spell Bolts

> Language / 语言：**English** | [简体中文](Equipment-Staves-and-Bolts-zh)

Item/bolt registrations belong in `kubejs/startup_scripts/` (sync both sides & full restart). Global staff/bolt events belong in `kubejs/server_scripts/` (`/reload`).

## 1. Scythes, Runes & Curios Trinkets

```js
// kubejs/startup_scripts/malum_equipment.js
StartupEvents.registry('item', event => {
    event.create('harvest_scythe', 'malum:scythe')
        .displayName('Harvest Scythe')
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
        .displayName('Rune of Recovery')
        .texture('malum:item/runes/rune_of_aliment_cleansing')
        .spirit('sacred')
        .onKill(ctx => ctx.entity.heal(1))

    event.create('ring_of_echoes', 'malum:ring')
        .displayName('Ring of Echoes')
        .texture('malum:item/ring_of_echoing_arcana')
        .equipSound('gilded')
        .modifyAttribute('malum:soul_ward_capacity', 'kubejs:echo_capacity', 2, 'addition')
        .onSpiritCollected(ctx => {
            if (ctx.entity.isPlayer()) Malum.addSoulWard(ctx.entity, 0.5)
        })

    event.create('ward_pendant', 'malum:necklace')
        .displayName('Ward Pendant')
        .texture('malum:item/necklace_of_the_mystic_mirror')
        .onSoulWardBreak(ctx => ctx.entity.potionEffects.add('minecraft:resistance', 60, 0))

    event.create('moss_belt', 'malum:belt')
        .displayName('Moss Belt')
        .texture('malum:item/belt_of_the_prospector')
        .onTick(100, ctx => {
            if (ctx.entity.isInWater()) ctx.entity.heal(0.5)
        })

    event.create('twilight_brooch', 'malum:brooch')
        .displayName('Twilight Brooch')
        .texture('minecraft:item/amethyst_shard')
        .onEquip(ctx => ctx.entity.potionEffects.add('minecraft:night_vision', 400, 0))

    event.create('arcane_charm', 'malum:charm')
        .displayName('Arcane Charm')
        .texture('minecraft:item/echo_shard')
        .onSpiritHarvest(ctx => {
            if (ctx.event.count('arcane') > 0) ctx.event.add('arcane', 1)
        })
})
```

### Equipment Rules
- **Scythes (`malum:scythe`)** extend Malum's scythe class and automatically join `malum:scythe` & `malum:magic_capable_weapon`. Default baseline damage is `3` (plus tier bonus), default speed baseline is `-3.2`. Set `.tier(...)` before overriding `.attackDamageBonus(...)`. `.spiritBonus(n)` adds main-hand Spirit Spoils. Throwing still requires Malum's Rebound enchantment.
- **Scythe Active Skill (`sneakSkill(cooldownTicks, cb)`)**: Triggers on sneak + right-click. `cooldownTicks` is a positive integer shared per player & item type. Cooldown starts on the server before executing the callback (even if the script throws). Normal right-click keeps Malum's Rebound/Ascension behavior; both respect vanilla item cooldown.
- **Runes & Trinkets (`malum:rune`, `malum:ring`, `malum:necklace`, `malum:belt`, `malum:brooch`, `malum:charm`)** automatically join their matching Curios item tags. Cosmetic slots do not trigger callbacks.
  - Runes take `.spirit(shortName)` for Malum particle styling (default `'arcane'`).
  - Other trinkets take `.equipSound(preset)`: `cloth`, `ornate`, `gilded`, `alchemical`, `rotten`, `metallic`, `rune`, `void`.
- `modifyAttribute(attr, id, value, op)` follows KubeJS modifier ID rules (use distinct IDs for distinct bonuses so modifiers do not overwrite each other).
- All hooks run **server-side**. Calling the same hook method twice on one item builder keeps the last callback.

### All 11 Equipment Callbacks

Every callback provides `ctx.entity` (holder/wearer) and `ctx.stack`; Curios trinkets/runes also provide `ctx.slot`. Harvest, collection, and Soul Ward hooks expose `ctx.event` (same API as global events) and run **before** global events.

| Callback | Supported Types | Trigger & Extra Context Fields |
| --- | --- | --- |
| `onAttack` | All | On dealing damage (`target`, `source`, `damage`) |
| `onKill` | All | On kill (`target`, `source`); scythes support melee, sweep, and thrown boomerang |
| `onSpiritHarvest` | All | After spirit drops are computed with an attacker (`target`, `event`) |
| `onEquip`, `onUnequip` | Runes & Trinkets | Equipped / unequipped in a Curios slot |
| `onTick(ticks, cb)` | Runes & Trinkets | Periodic tick (`ticks > 0`, modulo entity `tickCount`) |
| `onHurt` | Runes & Trinkets | On taking damage (`source`, `damage`, nullable `target` attacker) |
| `onSpiritCollected` | Runes & Trinkets | On collecting a spirit (`event.item` snapshot) |
| `onSoulWardDamage` | Runes & Trinkets | On Soul Ward damage (`event.setAbsorbed(value)`) |
| `onSoulWardBreak`, `onSoulWardRestore` | Runes & Trinkets | On Soul Ward break / restore (`event.ward`, `event.capacity`) |

---

## 2. Custom Staves & Spell Bolts

Spell bolts are reusable script configurations backed by Malum's native bolt entities and renderers (they do not create new `/summon` entity IDs).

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
        .displayName('Starlight Staff')
})
```

### Staff & Bolt Parameters

Staves automatically join `malum:staff` and `malum:magic_capable_weapon`, inheriting Malum's charging VFX/audio, reserve charges, durability, and cooldown (base tier: iron, customizable via `.tier(...)`). If `.bolt(...)` is omitted, it defaults to `'malum:hex'` (built-in styles: `'malum:hex'`, `'malum:auric'`, `'malum:draining'`, each retaining its native hex/ignite/silence behavior).

| Method | Meaning | Default |
| --- | --- | --- |
| `magicDamage(value)` | Added Magic Damage attribute on the staff | `5` |
| `chargeTicks(ticks)` | Full charge duration (`1..71999`) | `15` |
| `minCharge(ratio)` | Minimum release ratio (`(0, 1]`; early release does not scale damage down automatically) | `1` |
| `cooldownTicks(ticks)` | Cooldown after reserve charges deplete (`>= 1`) | `80` |
| `volley(count, degrees, interval)` | `1..32` bolts, `0..360` horizontal spread degrees, total delay `<= 200` ticks | `1`, `0`, `0` |
| `velocity(speed)` | Positive launch speed | `3` |
| `inaccuracy(value)` | Non-negative random spread | `0` |
| `damageMultiplier(ratio)` | Per-bolt damage = caster's Magic Damage × non-negative `ratio` | `1` |

> **Warning:** Malum resets target invulnerability frames right before bolt damage, so multi-bolt volleys can substantially increase total DPS. Delayed volley bolts are spawned at cast time; avoid heavy entity scans inside `onFlight`.

### Staff & Bolt Server Events

Place in `kubejs/server_scripts/`. These also observe **native Malum** staves and bolts.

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

- When charge meets `minCharge` and magic damage `> 0`, staff `canCast` runs first, then `beforeStaffCast`. Returning `false` or calling `event.cancel()` cancels the entire volley without spending reserve charges, durability, or cooldown.
- After the final projectile fires, staff `onCast` and global `staffCast` run once before Malum settles durability/charges/cooldown. Context fields: `caster`, `level`, `stack` (copy), `hand`, `charge`, `magicDamage`, `count`.
- Bolt context fields: `projectile`, `level`, `type`, `caster` (nullable if offline/other dimension), `stack` (copy), `position`, plus `target` (`onHit`/`boltHit`) or `blockHit` (`onBlockHit`/`boltBlockHit`). Custom bolt callbacks always run before global events; chunk reload does not re-fire `onLaunch`.
- Use `Malum.fireBolt(caster, stack, 'kubejs:star_bolt')` on the server to launch an extra bolt directly (nested calls inside `onLaunch`/`boltLaunch` return `false` to prevent recursion).
