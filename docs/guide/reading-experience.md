---
title: 阅读认知增强与长代码浏览
order: 8
---

# 阅读认知增强与增强代码块容器

在架构级技术文档与深度技术博文中，长篇大论与动辄数十行的大型代码块极易造成读者的认知超载与心流中断。VitePress Zenith 引入了**阅读认知指标体系**与**增强代码块容器**（固定顶栏、自适应限高滚动、软换行切换、原位展开全高与全屏弹窗查看）两项核心体验增强。

---

## 1. 设计动机与认知减负

- **明确心理预期**：长文阅读前，读者若无法预估耗时，容易产生阅读疲倦感；在标题下方直观提供“正文字数”与“预计阅读时长”，能帮助读者合理规划阅读心流；
- **提升信息密度**：桌面端对超出舒适高度（`560px`）的大型配置或源码块启用干净内滚动，避免整页视口被霸占，同时绝不覆盖半透明遮罩截断文字；
- **完整生态体验**：固定顶栏独立于滚动容器之外，一键复制（完整保留 VitePress 原生 diff 清洗与 Shell 提示符剥离）、软换行切换、原位展开全高与全屏精读始终触手可及。

---

## 2. 词法切分算法与阅读时长模型

Zenith 针对中西文混合的技术文档场景，设计了精准的字数统计与时长推导模型：

### 算法规则
1. **中西文混合计数**：
   - 提取 Markdown 渲染正文文本，剔除 Frontmatter 与 HTML 标签；
   - 匹配中文字符数（`[\u4e00-\u9fa5]`）；
   - 将中文替换为空格后，对西文字词与编程标识符进行切分（`[a-zA-Z0-9_\-]+`）；
   - 总字数 = 中文字符数 + 英文词汇数。
2. **阅读速率模型**：
   - 依据中文母语者的技术文档平均阅读速率（基准约 350 字/分钟）；
   - 计算公式：`预计阅读分钟 = Math.max(1, Math.ceil(总字数 / 350))`。

### 双端落地架构
- **技术文档正文 (`DocMeta.vue`)**：动态挂载于正文主标题 `h1` 下方，采用现代 Lucide 语义图标（`i-lucide-file-text`、`i-lucide-clock`、`i-lucide-sparkles`）直观呈现，并联动沉浸式专注阅读快捷键；
- **博客矩阵列表 (`posts.data.ts`)**：在 VitePress 编译期通过 `createContentLoader` 开启 `includeSrc: true`，在构建期静态生成每篇博文的 `words` 与 `readingTime`，卡片列表秒级直出。

---

## 3. 增强代码块容器交互机制

Zenith 不再使用遮挡代码文字的渐变遮罩，而是采用更现代、无损的卡片容器方案：

- **固定顶栏常驻**：左侧呈现可选文件标题（`[filename]` 或 `title="..."`）、语言徽标、`Twoslash` 标记与行数；右侧常驻软换行与复制按钮；
- **按需显现超长操作**：当桌面端代码块实际高度超过 `560px` 时，自动显现**「展开 / 收起」**与**「全屏」**按钮；短代码块保持清爽克制；
- **防跳跃平滑回滚**：在展开全高后点击「收起」，若代码块顶部已滚出视口上方，系统自动平滑回滚至卡片顶部（遵循 `prefers-reduced-motion`）；
- **原生全屏弹窗**：基于原生 `<dialog showModal()>` 顶层渲染，提供宽屏舒适阅读、独立软换行切换、一键复制与 `Esc` 关闭（并自动归还焦点）；
- **移动端与打印友好**：移动端（`<640px`）默认自然展开无限高以杜绝嵌套滚动陷阱，长代码仍可打开全屏查看；打印态自动隐藏操作顶栏、解除高度限制并软换行防止右缘裁切。

---

## 4. 实机演示：超过 560px 的长代码块

下方为一段完整企业级微服务网关配置示例。桌面端可体验固定顶栏、滚动、点击「展开 / 收起」原位切换全高，或点击「全屏」在顶层弹窗中舒适阅读：

```ts twoslash title="gateway.config.ts"
/**
 * 企业级高可用 API 网关核心配置规范
 * 演示增强代码块容器的固定顶栏、自适应限高、原位展开全高与全屏查看弹窗
 */
export interface GatewayRouteRule {
  /** 路由唯一标识 */
  id: string
  /** 匹配的 URL 路径前缀 */
  pathPrefix: string
  /** 目标微服务集群地址 */
  upstreamUrl: string
  /** 超时限制 (毫秒) */
  timeoutMs: number
  /** 限流熔断策略 */
  rateLimit: {
    maxRequestsPerSecond: number
    burstCapacity: number
  }
  /** 安全拦截中间件 */
  middlewares: Array<'cors' | 'jwt-auth' | 'rate-limiter' | 'request-logger'>
}

export interface GatewayClusterConfig {
  /** 集群命名空间 */
  namespace: string
  /** 监听端口 */
  port: number
  /** 路由转发规则矩阵 */
  routes: GatewayRouteRule[]
  /** 健康检查探针端点 */
  healthCheckPath: string
}

// 模拟大型网关规则集群装配
export const productionGatewayConfig: GatewayClusterConfig = {
  namespace: 'production-core-v2',
  port: 443,
  healthCheckPath: '/healthz/ready',
  routes: [
    {
      id: 'auth-service-route',
      pathPrefix: '/api/v1/auth',
      upstreamUrl: 'http://auth-service.internal:8001',
      timeoutMs: 3000,
      rateLimit: { maxRequestsPerSecond: 1000, burstCapacity: 2000 },
      middlewares: ['cors', 'rate-limiter', 'request-logger'],
    },
    {
      id: 'user-service-route',
      pathPrefix: '/api/v1/users',
      upstreamUrl: 'http://user-service.internal:8002',
      timeoutMs: 5000,
      rateLimit: { maxRequestsPerSecond: 500, burstCapacity: 800 },
      middlewares: ['cors', 'jwt-auth', 'request-logger'],
    },
    {
      id: 'billing-service-route',
      pathPrefix: '/api/v1/billing',
      upstreamUrl: 'http://billing-service.internal:8003',
      timeoutMs: 8000,
      rateLimit: { maxRequestsPerSecond: 200, burstCapacity: 300 },
      middlewares: ['cors', 'jwt-auth', 'rate-limiter', 'request-logger'],
    },
  ],
}
```

---

## 5. 开发者配置与局部控制

该能力由 `docs/.vitepress/utils/markdown-code-blocks.ts`（构建期卡片结构）、`useCodeFolding(enabled)`（运行时协调）与 `VpCodeDialog.vue`（全屏弹窗）协同驱动，全局开关为 `themeConfig.zenith.codeFolding`（默认 `true`，保留键名以向下兼容）。

如需在单篇文档中关闭增强顶栏与限高约束，只需在 Frontmatter 中声明：

```yaml
---
codeFolding: false
---
```

如需深入了解 Twoslash 类型悬浮、聚焦与差异标注，请参阅[代码块与 Twoslash](./code-enhancements.md)。
