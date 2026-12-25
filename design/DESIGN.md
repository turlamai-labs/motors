# 设计契约

## 当前形态：立项骨架

本仓处于立项阶段，沿用家族（fundamentals、schematics、mechanical-design、ui-fundamentals）的初稿形态：章节源文件 `chapters/*.md` + `build.mjs` 生成单文件静态书站 `docs/index.html`。书站无运行时 JS，支持深色模式（CSS 媒体查询）与打印样式，版心约 720px，章节间锚点导航。

源文件格式与 Folio 出版链路兼容：首行 `# 标题` 作为章节标题，第一个 blockquote 作为章节描述，文件名数字前缀决定排序。迁移 Folio 时章节内容零改动，新增 `folio.rktd` 与 `pollen-pilot/` 适配器即可。

## 与家族前作的分工

- 《硬件设计入门》第 16 章讲「把电机接上电」（单管、半桥、驱动芯片）；本书从那里接棒，讲「转得听话」：从电磁原理到 FOC 数字实现的完整链路。
- 《结构设计入门》管旋转件的机械侧（转子支承、轴承、动平衡）；本书止于电机本体与控制。
- 本书以真实项目（雷达转镜电机的恒速 FOC）为实战载体，是书系第一本直接从作者在做的产品中长出来的书；FOC 的固件实现同时承担了嵌入式固件实战的一部分。

## 迁移 Folio 后的契约

对齐家族「静读档」（quiet-reading profile，见 [folio 设计契约]（https://github.com/turlamai-labs/folio/blob/main/design/DESIGN.md））：暖纸底、克制强调色、正文 17px 起、800px 版心上限、三栏断点布局、Ctrl/⌘+K 搜索、章末勘误入口。验收以实际书页为准：`raco folio build && raco folio check` 后按 1440、900、390 px 三档宽度实测。

## 本书验收清单

- 全部源文件 lint 通过（`racket ~/Sync/ZCode/skills/tlai-note/scripts/lint.rkt --mode=format chapters/`）。
- `node build.mjs` 成功生成 `docs/index.html`，目录含七部结构、序章、27 章与三附录，且每个章节文件都有目录链接（Part 正则覆盖全部文件名前缀，前作曾因正则漏章翻车）。
- 深色模式下图表与代码块仍可读；打印样式隐藏导航。
- 章节交叉引用（「第 N 章」）与实际章号一致；与《硬件设计入门》第 16 章的衔接处（半桥、栅极驱动）前后呼应不重复展开。
- 公式代入真实工程值；实测波形标注测量条件；区分原理、SDK 实现与芯片。
