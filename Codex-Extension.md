# Encyclopaedia Arcana (Codex)

> Language / 语言：**English** | [简体中文](Codex-Extension-zh)

Place Codex scripts in `kubejs/client_scripts/` (for example `kubejs/client_scripts/malum_codex.js`). Malum populates entries when building the Codex UI, so **restart the client** after making changes.

The event fires separately for the main **Arcana** book and the **Void** branch—check `event.voidBook` to target one or both.

## Complete Example

```js
MalumClientEvents.codex(event => {
    if (event.voidBook) return

    event.create('kubejs:field_notes')
        .position(8, 10)
        .icon('malum:sacred_spirit')
        // .afterUmbralCrystal() // Optional: lock behind Malum's Umbral Crystal progression
        .headlinePage('field_notes', 'field_notes.1')
        .textPage('field_notes.2')
        .infusionPage('malum:spirit_infusion/accelerating_inlay')
        .focusingPage('malum:node_focusing_iron')
        .runeworkingPage('malum:runeworking/rune_of_aliment_cleansing')
        .ritePage('malum:aqueous_rite')
        .ritualPage('malum:idle_mending', 'field_notes.3')
})
```

## Entry Builder Methods

| Method | Description |
| --- | --- |
| `event.create(id)` | Creates a new Codex entry builder (`namespace:path`). |
| `.position(x, y)` | Grid coordinates matching Malum's Codex layout (`1` grid unit = `40` pixels). Occupied positions are skipped with a client log warning. |
| `.icon(itemId)` | Entry icon item. Empty/invalid icons cause the entry to be skipped. |
| `.afterUmbralCrystal()` | Applies Malum's native Umbral Crystal unlock condition. |
| `.headlinePage(headlineKey, textKey)` | Adds a page with a headline and body text. |
| `.textPage(textKey)` | Adds a plain body text page. |
| `.infusionPage(recipeId)` | Displays a Spirit Infusion recipe by recipe ID (skipped if missing). |
| `.focusingPage(recipeId)` | Displays a Spirit Focusing recipe by recipe ID (skipped if missing). |
| `.runeworkingPage(recipeId)` | Displays a Runeworking recipe by recipe ID (skipped if missing). |
| `.ritePage(riteId)` | Displays a native or MalumJS-registered Totemic Rite. |
| `.ritualPage(ritualId, textKey)` | Displays a native or MalumJS-registered Plinth Ritual with description text. |

> Entries with zero valid pages, an empty icon, or a colliding `(x, y)` grid coordinate are safely skipped and logged in the KubeJS client log.

## Localization Keys

Merge the following keys into `kubejs/assets/kubejs/lang/en_us.json` (for Void branch entries, insert `void.` right after `entry.`, e.g. `malum.gui.book.entry.void.kubejs.field_notes` and `malum.gui.book.entry.void.kubejs.field_notes.description`):

```json
{
  "malum.gui.book.entry.kubejs.field_notes": "Spirit Field Notes",
  "malum.gui.book.entry.kubejs.field_notes.description": "From spirit infusion to ritual plinths",
  "malum.gui.book.entry.page.headline.field_notes": "Uses of Spirits",
  "malum.gui.book.entry.page.text.field_notes.1": "Place spirits and the primary input on the altar while surrounding pedestals supply extra items.",
  "malum.gui.book.entry.page.text.field_notes.2": "The following pages document spirit infusion, focusing, and runeworking.",
  "malum.gui.book.entry.page.text.field_notes.3": "Once materials are ready, supply sacred spirits to charge the plinth."
}
```
