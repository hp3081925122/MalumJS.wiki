# Custom Spirits & Soul Enchantments

> Language / 语言：**English** | [简体中文](Custom-Spirits-and-Enchantments-zh)

Both custom spirits and custom soul enchantments are registered in `kubejs/startup_scripts/`. Client and server must run identical startup scripts and perform a **full restart** after changes.

## 1. Custom Spirits (`malum:spirit`)

```js
// kubejs/startup_scripts/spirits.js
StartupEvents.registry('item', event => {
    event.create('kubejs:frost_spirit', 'malum:spirit')
        .primaryColor(0x95E6FF)
        .secondaryColor(0x455BCC)
        .totemStyle('aqueous')
        .flavour('Memories frozen in the first snow')
        .collectionEffect('minecraft:speed', 100, 0)
        .onCollected(event => {
            if (event.entity.isPlayer()) Malum.addSoulWard(event.entity, 0.5)
        })
        .displayName('Frost Spirit')
})
```

### Naming & Visual Rules
- Item ID **must end with `_spirit`**, and the prefix before `_spirit` may only contain lowercase letters, digits, and underscores (`[a-z0-9_]+`).
- Malum identifies spirits by their **short name** (namespace and `_spirit` suffix stripped, e.g. `kubejs:frost_spirit` -> `'frost'`). Two spirits with the same short name across different namespaces will conflict and fail registration; never reuse an existing spirit short name.
- **World safety:** Back up saves before renaming or removing custom spirits, and check existing items, spirit jars, carved totem poles, and spirit motes.
- Uses Malum's spirit shard texture by default: `primaryColor` tints the item and particles, while `secondaryColor` drives particle gradients.
- `totemStyle(style)` sets both Runewood and Soulwood totem pole textures & glow textures (`sacred`, `wicked`, `arcane`, `eldritch`, `aerial`, `aqueous`, `earthen`, `infernal`; default `'arcane'`). Visual style does **not** grant the original spirit's built-in totemic rite.
- Each custom spirit adds two totem pole variants (4 facings each) and one spirit mote blockstate.

### Collection Effects & Callbacks
- `collectionEffect(effectId, durationTicks, amplifier)` can be called multiple times for distinct status effects (repeating the same effect ID keeps the last setting). `durationTicks > 0`, `amplifier` in `0..255` (`0` = level I).
- Execution order on Malum spirit pickup:
  1. Spirit's `collectionEffect` status effects are applied.
  2. Spirit's `onCollected(event)` runs.
  3. Equipped Curios `onSpiritCollected` hooks run.
  4. Global `MalumEvents.spiritCollected` runs.
- Triggers once per Malum spirit collection invocation; stack count does not multiply effects automatically, and `event.item` is a snapshot. Vanilla ground pickup or `/give` bypasses Malum collection logic.

### Using Custom Spirits in Server Scripts

```js
// kubejs/server_scripts/frost.js
MalumEvents.spiritDrops(event => {
    if (Malum.hasSpirit('frost')) {
        event.append('minecraft:stray').spirit('frost', 1)
    }
})
```

After item registration completes, custom spirit short names work seamlessly everywhere:
- `Malum.spiritTypes()`, `Malum.hasSpirit('frost')`, `Malum.spirit('frost', 2)`
- Recipe spirit ingredients: `{ type: 'frost', count: 2 }`
- Custom runes (`.spirit('frost')`), totemic rites, plinth rituals, and VFX (`Malum.effect(..., 'frost')`)
- JEI Malum sync preserves custom spirit item namespaces automatically.

---

## 2. Custom Soul Enchantments (`malum:soul`)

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
        .displayName('Glimmer Harvest')
})
```

### Applicability Categories

`malum:soul` extends KubeJS's base enchantment builder and defaults to Malum's Spirit Plunder category and hand slots. Use `.malumCategory(name)` (or KubeJS's `.category(...)` / `.weapon()`; the last category call wins):

| Category | Malum Check |
| --- | --- |
| `soul_hunter` | Soul-harvesting weapons |
| `scythe` | Scythes |
| `staff` | Staves (uses Malum's native staff compatibility check) |
| `magic` | Magic-capable weapons |

### Enchantment Callbacks & Ordering

| Callback | Trigger & Context |
| --- | --- |
| `onAttack(ctx)` | Fired on dealing damage via main-hand melee, thrown scythe boomerang, or Malum spell bolt carrying the staff (regular vanilla projectiles do not trigger). Exposes `entity`, `stack`, `target`, `source`, `damage`, `enchantmentLevel`. |
| `onKill(ctx)` | Fired on kill with the same weapon resolution rules. Exposes `entity`, `stack`, `target`, `source`, `enchantmentLevel`. |
| `onSpiritHarvest(ctx)` | Reads the exact harvesting stack passed by Malum; fires only when spirit drops are non-empty. Exposes `entity`, `stack`, `target`, `event`, `enchantmentLevel`. |

- **Spirit harvest callback order:** Scythe `onSpiritHarvest` -> Enchantment `onSpiritHarvest` (unordered across multiple enchantments) -> Curios `onSpiritHarvest` -> Global `MalumEvents.spiritHarvest` (if drops remain non-empty).
- `ctx.enchantmentLevel` returns the enchantment's active level (`0` inside non-enchantment equipment hooks).
- For staves, `malum:soul` enchantments on `onAttack` / `onKill` read the staff stack stored on the projectile, so switching held items mid-flight will not swap enchantments.
