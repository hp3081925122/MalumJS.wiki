# MalumJS 中文文档

> 语言 / Language：[English (Default)](Home) | **简体中文**

**MalumJS** 是面向 **Minecraft 1.20.1（Forge）** 的 **灵灾（Malum）** KubeJS 6 附属模组，支持通过脚本全面定制灵灾配方、生物精魂与隐秘收割数据表、运行时事件、自定义精魂、镰刀/符文/饰品、灵魂附魔、法杖与法术弹、图腾与基座仪式，以及奥术全典条目。

## 运行环境与前置

| 组件 | 版本 / 说明 |
| --- | --- |
| Minecraft | `1.20.1` |
| 模组加载器 | Forge（`47+`） |
| 灵灾（Malum） | `1.6.7`（含 Lodestone 前置） |
| KubeJS | `6`（含 Rhino 与 Architectury） |
| Curios API | 必需（用于自定义符文与饰品） |
| JEI Malum | 可选（客户端支持自 `0.5.0+` 起的精魂/隐秘收割静态表自动同步） |
| ProbeJS | 可选（编译期保留真实方法参数名，带完整中文提示） |

> **说明**：附属本身不预装任何玩法修改规则。本文档中的所有示例均按需复制到你的 `kubejs/` 脚本后才生效。

## 脚本存放位置与生效方式

| 脚本目录 | 覆盖功能 | 生效方式 |
| --- | --- | --- |
| `kubejs/startup_scripts/` | 自定义精魂（`malum:spirit`）、镰刀与饰品（`malum:scythe` / `rune` / `ring` / `necklace` / `belt` / `brooch` / `charm`）、灵魂附魔（`malum:soul`）、法杖（`malum:staff`）、法术弹（`MalumEvents.spellBolts`）、图腾仪式（`MalumEvents.totemicRites`）、基座仪式（`MalumEvents.rituals`） | 客户端与服务端同步脚本后完全重启 |
| `kubejs/server_scripts/` | 8 类配方（`event.recipes.malum.*`）、4 类数据覆写（`spiritDrops` / `reaping` / `malignantConversion` / `ritualRecipes`）、15 个服务端游戏事件、图腾/基座监听事件 | `/reload` 热重载 |
| `kubejs/client_scripts/` | 奥术全典与虚空分支条目（`MalumClientEvents.codex`） | 重启客户端 |

## 文档导航

1. **[配方系统](Recipes-zh)** — 精魂灌注、精魂聚焦、精魂修复、符文工坊、精魂嬗变、虚空恩惠、矿簇熔炼/高炉。
2. **[数据覆写与 JEI 联动](Data-Overrides-and-JEI-zh)** — 生物精魂掉落、隐秘收割、恶念转化、仪式材料覆写与 JEI Malum 自动同步。
3. **[游戏事件、全局工具与特效](Events-and-API-zh)** — 灵魂收割、灵魂护盾、精魂灌注事件，19 个 `Malum.*` 全局工具方法与 11 种原生粒子特效。
4. **[自定义精魂与灵魂附魔](Custom-Spirits-and-Enchantments-zh)** — 注册新精魂、外观与收集效果，以及 `malum:soul` 灵魂附魔构建器。
5. **[装备、法杖与法术弹](Equipment-Staves-and-Bolts-zh)** — 镰刀（含潜行主动技能）、符文与 5 类 Curios 饰品、11 种装备回调、自定义法术弹、法杖与施法/弹体事件。
6. **[图腾与基座仪式](Rites-and-Rituals-zh)** — 自定义普通/腐化图腾仪式、多等级基座仪式与碎片持久化、5 个服务端仪式监听事件。
7. **[奥术全典扩展](Codex-Extension-zh)** — 向主书与虚空分支添加条目、文本页、配方页、图腾页和仪式页。

## ProbeJS 提示

可选安装 **ProbeJS 6**。重新生成类型提示后，可直接查看精魂构建器、装备回调、掉落覆写、仪式、奥术全典及 `Malum.*` 方法的中文说明与真实参数名。精魂短名在脚本中仍为字符串，可在运行时用 `Malum.spiritTypes()` 或 `Malum.hasSpirit(name)` 核对。
