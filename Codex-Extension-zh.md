# 奥术全典扩展

> 语言 / Language：[English](Codex-Extension) | **简体中文**

全典扩展脚本放在 `kubejs/client_scripts/`（例如 `kubejs/client_scripts/malum_codex.js`）。灵灾在构建全典界面时读取条目，修改后请**重启客户端**。

事件会分别针对**主书**与**虚空分支**各触发一次，使用 `event.voidBook` 区分。

## 完整示例

```js
MalumClientEvents.codex(event => {
    if (event.voidBook) return

    event.create('kubejs:field_notes')
        .position(8, 10)
        .icon('malum:sacred_spirit')
        // .afterUmbralCrystal() // 可选：沿用灵灾阴郁水晶前置解锁条件
        .headlinePage('field_notes', 'field_notes.1')
        .textPage('field_notes.2')
        .infusionPage('malum:spirit_infusion/accelerating_inlay')
        .focusingPage('malum:node_focusing_iron')
        .runeworkingPage('malum:runeworking/rune_of_aliment_cleansing')
        .ritePage('malum:aqueous_rite')
        .ritualPage('malum:idle_mending', 'field_notes.3')
})
```

## 构建器方法一览

| 方法 | 说明 |
| --- | --- |
| `event.create(id)` | 创建全典条目（完整命名空间 ID）。 |
| `.position(x, y)` | 全典网格坐标（1 格 = 40 像素）；坐标已被占用时自动跳过并在客户端日志说明。 |
| `.icon(itemId)` | 条目展示图标；图标为空时跳过该条目。 |
| `.afterUmbralCrystal()` | 使用灵灾原有的阴郁水晶解锁前置条件。 |
| `.headlinePage(headlineKey, textKey)` | 添加带标题和正文的文本页。 |
| `.textPage(textKey)` | 添加纯正文页。 |
| `.infusionPage(recipeId)` | 按配方 ID 展示精魂灌注配方页（配方不存在时跳过该页）。 |
| `.focusingPage(recipeId)` | 按配方 ID 展示精魂聚焦配方页（配方不存在时跳过该页）。 |
| `.runeworkingPage(recipeId)` | 按配方 ID 展示符文制作配方页（配方不存在时跳过该页）。 |
| `.ritePage(riteId)` | 展示原生或本附属注册的图腾仪式页。 |
| `.ritualPage(ritualId, textKey)` | 展示原生或本附属注册的基座仪式页及说明正文。 |

> 若条目坐标冲突、图标为空或没有有效页面，会自动跳过并在 KubeJS 客户端日志中输出原因。

## 语言文件键

将以下键值合并到 `kubejs/assets/kubejs/lang/zh_cn.json`（虚空分支条目名称与描述在 `entry.` 后增加 `void.`，如 `malum.gui.book.entry.void.kubejs.field_notes` 与 `malum.gui.book.entry.void.kubejs.field_notes.description`）：

```json
{
  "malum.gui.book.entry.kubejs.field_notes": "精魂研究笔记",
  "malum.gui.book.entry.kubejs.field_notes.description": "从精魂灌注到仪式基座",
  "malum.gui.book.entry.page.headline.field_notes": "精魂的用途",
  "malum.gui.book.entry.page.text.field_notes.1": "将精魂与主材料放上祭坛，周围的基座负责提供附加材料。",
  "malum.gui.book.entry.page.text.field_notes.2": "后面几页记录了精魂灌注、聚焦与符文制作的方法。",
  "malum.gui.book.entry.page.text.field_notes.3": "完成材料准备后，向基座提供神圣精魂以充能。"
}
```
