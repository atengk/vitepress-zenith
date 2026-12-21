# 0016. 增强代码块容器：构建期卡片顶栏与原生 dialog 全屏查看

为了彻底解决代码块操作按钮随滚动消失、独立代码块缺少文件标题栏、超长代码无法展开或宽屏精读以及旧文档/开关与实现长期脱节的问题，我们决定将全站 Markdown 围栏代码块升级为**构建期统一卡片容器（`enhanceMarkdownCodeBlocks`）+ 运行时轻量协调（`useCodeFolding`）+ 原生 `<dialog>` 全屏弹窗（`VpCodeDialog`）**体系。

## 决策背景

此前 Zenith 的代码块增强采用「全局 CSS 覆盖原生 DOM + 运行期 `MutationObserver` 动态补按钮」方案，在持续演进中暴露出以下结构性问题：

1. **操作按钮随滚动消失**：`span.lang`、`button.copy` 与 `vp-code-wrap-toggle` 采用 `position: absolute` 挂载在 `overflow-y: auto` 的代码容器内部，长代码纵向滚动数行后按钮即滚出视口，与文档宣称的“粘性常驻”不符；
2. **领域模型与文档严重失真**：`CONTEXT.md`、指南文档及 `print.css` 仍保留已淘汰的“>25 行渐变遮罩折叠 / `useCodeFolding(30)` / `.has-code-folding`”表述，且 `code-folding.css` 未限定 `@media screen`，导致打印长代码块被截断且残留软换行按钮；
3. **缺少独立标题栏与超长代码浏览逃生口**：独立代码块写 `[filename]` 或 `title="..."` 不会呈现标题栏；超过 `560px` 的长代码块既不能原位展开全高，也不能像宽表格/Mermaid/Markmap 一样一键全屏查看；
4. **开关控制不完整**：`Layout.vue` 仅在首次初始化判断 `codeFolding`，无法响应单页 Frontmatter 局部开关切换，也无法关闭静态限高样式；
5. **运行期行数补齐瑕疵**：旧逻辑直接以 `codeElement.textContent` 切分行，存在误计 Twoslash 悬浮节点文本导致多补行号的风险。

## 决策内容

1. **抽离构建期 `markdown-it` 插件（`docs/.vitepress/utils/markdown-code-blocks.ts`）**：
   - 收拢 `config.ts` 中原有的 `fence` 覆盖逻辑，统一解析语言、文件标题（同时兼容 `[filename]` 与 `title="..."`）、Twoslash 标记、智能软换行（支持 `wrap`/`nowrap` 覆写）以及准确的 Twoslash 安全行数；
   - 通过 `vp_code_group_meta` core rule 精确识别 `vp-code-group` 内嵌代码块并同步首项 `.active` 类，避免双层标题、双层边框与 Tab 切换失效；
   - 输出 `.vp-code-card` 外壳与独立固定 `.vp-code-header`（绝不随代码横纵滚动消失），右侧常驻软换行、复制，并预留默认隐藏的「展开 / 收起」与「全屏」按钮。
2. **100% 复用 VitePress 原生复制委托**：
   - 保持 `div[class*="language-"]` 内部 `button.copy -> span.lang -> pre` 原生兄弟顺序与绝对定位坐标系不变（确保 `.line-numbers-wrapper` 与 Twoslash 浮层零偏移）；
   - 增强开启时隐藏原生浮动按钮与语言角标，顶栏代理复制按钮点击时触发同卡片内原生 `button.copy.click()`，零重复实现地保留 `.diff.remove` / `.vp-copy-ignore` 过滤与 Shell 提示符剥离。
3. **双浏览模式与原生 `<dialog>` 全屏弹窗（`VpCodeDialog.vue`）**：
   - 桌面端（`>=640px`）默认保留 `560px` 舒适限高内滚动，仅在实际溢出时动态显示「展开全高 / 收起」（收起时若顶部已滚出视口，平滑回滚防跳跃）；
   - 与 `VpTableDialog.vue` 同构实现 `VpCodeDialog.vue`（基于 `showModal()`、`closedby="any"` + 指针兜底关闭、Esc 关闭、焦点归还与路由切换自动关闭），内容区采用轻量 `cloneNode(true)` 克隆（保留高亮、行号、差异样式与独立软换行/复制，清除重复 `id` 与无法脱离 Vue 挂载交互的 Twoslash Popper 模板）。
4. **开关真控制与打印/可访问性修复**：
   - 保留 `themeConfig.zenith.codeFolding` 键名以向下兼容，通过根元素 `data-vp-code-enhance="on|off"` 与响应式 `useCodeFolding(enabled)` 同时实时管控样式、顶栏、限高与交互；
   - `code-folding.css` 限高规则严格限定 `@media screen and (min-width: 640px)`；`print.css` 隐藏增强顶栏/弹窗/按钮、解除限高并在打印期自动软换行防右缘裁切（同步隐藏易错位的独立绝对行号列）；
   - 仅当代码块存在实际溢出时赋予 `tabindex="0"` 与 `role="region"`，并遵循 `prefers-reduced-motion`；
   - 同步修正 `useCodeFolding.ts` 中统计主干代码行的算法，排除 Twoslash 浮层节点。

## 考虑备选

- **备选 A（继续通过 CSS `position: sticky` 改造原生按钮）**：VitePress 原生 `button.copy` 与 `span.lang` 直接置于可横向滚动的 `div[class*="language-"]` 内部，无法在不干扰 `.line-numbers-wrapper` 定位的情况下同时稳定实现独立标题栏、横纵滚动常驻与多按钮并排。
- **备选 B（全屏弹窗内二次挂载 Vue 实例以保留 Twoslash 悬浮）**：需要重新编译或保留 `floating-vue` 组件状态，复杂度与内存开销显著升高，且易引入重复实例与焦点陷阱；轻量 `cloneNode` 在保留高亮、行号、差异样式与复制能力的前提下最稳定、首开最快。

## 产生的后果

- 全站独立代码块与 `vp-code-group` 内嵌代码块拥有统一现代卡片视觉、常驻固定顶栏、按需原位展开与全屏精读体验；
- 独立代码块支持标准 `[filename]` 与 `title="..."` 标题展示，且与既有 `vp-code-group`、Twoslash、diff 复制清洗完全兼容；
- `themeConfig.zenith.codeFolding` 及单页 Frontmatter 成为真正实时生效的双层开关；
- `CONTEXT.md`、`print.css` 与指南文档彻底摆脱过时的“渐变遮罩折叠”历史包袱。
