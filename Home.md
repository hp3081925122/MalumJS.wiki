# MalumJS Wiki

> Language / 语言：**English (Default)** | [简体中文](Home-zh)

**MalumJS** is a KubeJS 6 addon for **Malum** on **Minecraft 1.20.1 (Forge)**, enabling full script-driven customization of Malum recipes, mob data tables, runtime gameplay events, custom spirits, scythes, runes, Curios trinkets, soul enchantments, staves & spell bolts, totemic rites, plinth rituals, and Encyclopaedia Arcana entries.

## Environment & Requirements

| Component | Version / Requirement |
| --- | --- |
| Minecraft | `1.20.1` |
| Mod Loader | Forge (`47+`) |
| Malum | `1.6.7` (with Lodestone) |
| KubeJS | `6` (with Rhino & Architectury) |
| Curios API | Required (used for runes and trinkets) |
| JEI Malum | Optional (client-side automatic drop table sync from MalumJS `0.5.0+`) |
| ProbeJS | Optional (rich typings & retained parameter names via `-parameters`) |

> **Note:** MalumJS does **not** ship any pre-installed gameplay changes by itself. All examples across this Wiki are opt-in and only take effect when added to your `kubejs/` scripts.

## Script Locations & Reload Behavior

| Script Folder | Features | How to Apply Changes |
| --- | --- | --- |
| `kubejs/startup_scripts/` | Custom Spirits (`malum:spirit`), Scythes & Curios Equipment (`malum:scythe`, `malum:rune`, `malum:ring`, `malum:necklace`, `malum:belt`, `malum:brooch`, `malum:charm`), Soul Enchantments (`malum:soul`), Custom Staves (`malum:staff`), Spell Bolts (`MalumEvents.spellBolts`), Totemic Rites (`MalumEvents.totemicRites`), Plinth Rituals (`MalumEvents.rituals`) | Full client + server restart (both sides must have identical startup scripts) |
| `kubejs/server_scripts/` | 8 Recipe Schemas (`event.recipes.malum.*`), 4 Data Overrides (`spiritDrops`, `reaping`, `malignantConversion`, `ritualRecipes`), 15 Runtime Server Events, Ritual/Rite Lifecycle Events | `/reload` |
| `kubejs/client_scripts/` | Encyclopaedia Arcana & Void Book Entries (`MalumClientEvents.codex`) | Restart client |

## Feature Directory

1. **[Recipes](Recipes)** — `spirit_infusion`, `spirit_focusing`, `spirit_repair`, `runeworking`, `spirit_transmutation`, `favor_of_the_void`, `node_smelting`, `node_blasting`.
2. **[Data Overrides & JEI Sync](Data-Overrides-and-JEI)** — `spiritDrops`, `reaping`, `malignantConversion`, `ritualRecipes`, plus automatic server-to-client sync for JEI Malum.
3. **[Events, Global API & VFX](Events-and-API)** — Soul harvesting, Soul Ward, Spirit Altar infusion events, all 19 `Malum.*` utilities, and 11 native Malum VFX packets.
4. **[Custom Spirits & Soul Enchantments](Custom-Spirits-and-Enchantments)** — Registering custom spirit types with colors, totem styles, collection potion effects/callbacks, and custom `malum:soul` enchantments.
5. **[Equipment, Staves & Spell Bolts](Equipment-Staves-and-Bolts)** — Scythes (including `sneakSkill`), runes, 5 Curios trinket types, 11 equipment hooks, reusable spell bolt configs, custom staves, and staff/bolt server events.
6. **[Totemic Rites & Plinth Rituals](Rites-and-Rituals)** — Natural/corrupted totemic rites, multi-tier plinth rituals with shard persistence, and 5 server-side rite/ritual events.
7. **[Encyclopaedia Arcana (Codex)](Codex-Extension)** — Adding custom entries and recipe/rite/ritual pages to the main Arcana book and the Void branch.

## ProbeJS Tip

With optional **ProbeJS 6** installed, regenerate typings to browse inline documentation and exact method parameter names for spirit builders, equipment hooks, data overrides, rituals, codex builders, and `Malum.*` helpers. Spirit short names remain strings; verify registered short names at runtime via `Malum.spiritTypes()` or `Malum.hasSpirit(name)`.
