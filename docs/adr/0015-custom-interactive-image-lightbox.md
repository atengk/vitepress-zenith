# 0015. 自研高清交互图片灯箱替换 medium-zoom

为了彻底解决高分屏截图在较矮桌面视口下放大受限、插值发虚与交互单一的体验短板，我们决定移除第三方 `medium-zoom` 依赖，在主题底座中引入与 `Mermaid.vue` 视觉语言一致的自研高清交互图片灯箱（`useImageLightbox` + `VpImageLightbox`）。

## 决策背景

此前 Zenith 使用 `medium-zoom` 作为正文插图点击放大方案，在实际技术文档阅读场景中暴露出以下瓶颈：
1. **放大尺寸受限与二次插值发虚**：`medium-zoom` 将放大上限锁定在可视区域减去 `margin: 24` 内，高分辨率架构图或控制台截图往往不足原图尺寸的 `70%`，细小文字依然难以辨认；其基于正文缩略节点 `transform: scale()` 的放大方式在 Chromium 合成层下亦易出现模糊；
2. **交互能力单一**：仅支持点击开合，缺少 `1:1` 原始像素切换、以鼠标指针为锚点的无级缩放、拖拽平移、旋转、同页画廊切图以及复制高清 PNG / 下载原图能力；
3. **选择范围与状态切换粗糙**：全局 CSS 对所有 `.vp-doc img` 施加 `cursor: zoom-in`，缺乏对微型徽章、链接包裹图、深浅双模隐藏图的自动过滤，且旧版 `Layout.vue` 仅在初始化挂载一次，无法响应单页 Frontmatter 局部开关切换。

## 决策内容

1. **移除外部依赖并构建自研灯箱体系**：
   - 从 `package.json` 中移除 `medium-zoom`，删除 `docs/.vitepress/theme/composables/useMediumZoom.ts`；
   - 新增 `docs/.vitepress/theme/composables/useImageLightbox.ts` 与 `docs/.vitepress/theme/components/VpImageLightbox.vue`，挂载于 `Layout.vue` 的 `#layout-bottom` 插槽并从 `theme/index.ts` 导出 `useImageLightbox`。
2. **语义化配置与向下兼容策略**：
   - 在 `docs/.vitepress/config.ts` 的 `zenithConfig` 中新增 `imageLightbox: true`；
   - 在 `Layout.vue` 的 `enableImageLightbox` 与 `useImageLightbox(enabled)` 中按 `frontmatter.imageLightbox` → `frontmatter.mediumZoom` → `theme.zenith.imageLightbox` → `theme.zenith.mediumZoom` → `true` 优先级响应式解析，保证既有站点与历史 Frontmatter 100% 平滑兼容。
3. **精准接管与完整交互矩阵**：
   - 通过 `isEligibleLightboxImage` 自动过滤 `.no-zoom`、`.logo`、图表容器内部图、`<a>` 链接包裹图、不可见图（含 `.light-only`/`.dark-only` 非当前主题图）与微型徽章（`< 40px` 或双边 `< 64px`），并兼容 `loading="lazy"` 图片提前入列同页画廊；
   - 悬停合格正文图片时通过 `Teleport` 悬浮展示「原图分辨率 + 高清查看」微标，零侵入 Markdown DOM 结构；
   - 灯箱内支持视口自适应铺满、`1:1` 原始像素切换（`0` / 双击）、指针锚点滚轮无级缩放（`25% ~ 500%`）、拖拽平移、双指捏合、90° 旋转、画廊 `←`/`→` 切图、复制高清 PNG（跨域降级复制链接）与下载原图；
   - 在捕获阶段拦截灯箱快捷键并阻断 `J`/`K`/`T`/`?`/`/` 穿透，同时同步更新 `useZenMode.ts`、`VpShortcutsModal.vue`、`VpImage.vue`、`custom.css` 与 `print.css`。

## 考虑备选

- **备选 A（继续基于 medium-zoom 打补丁）**：难以突破其克隆节点与视口边距上限模型，叠加拖拽、指针缩放、旋转与画廊控制反而比自研组件更脆弱；
- **备选 B（引入大型第三方画廊库如 PhotoSwipe / viewerjs）**：需额外维护图片尺寸预声明或引入较大运行时依赖与独立 CSS 体系，难以与 Zenith 的 UnoCSS + `--vp-c-*` 变量及 Zen Mode / 全局快捷键防穿透体系深度协同。

## 产生的后果

- 彻底消除高分屏截图放不大、发虚问题，并减少了 1 个第三方运行时依赖；
- 所有既有 `mediumZoom` 配置与 `.no-zoom` 用法保持完全兼容，无破坏性迁移成本；
- 主题包内图、表、代码、灯箱全系交互维持一致的悬浮胶囊视觉语言与快捷键体系。
