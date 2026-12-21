---
title: 代码块与 Twoslash
order: 4
---

# 代码块与 Twoslash 动态类型增强

VitePress Zenith 深度整合了 **Shiki Twoslash** 与现代代码块增强体系，将 VS Code 级别的类型悬浮、静态诊断与语法高亮无缝搬移至网页文档中。

## 1. Twoslash 动态类型悬浮 (Hover Types)

将鼠标悬浮在下方代码块中的变量、属性或方法上，即可实时查看其完整的 TypeScript 类型推导与类型定义：

```ts twoslash
export interface ZenithConfig {
  /** 站点标题 */
  title: string
  /** 是否启用沉浸式专注模式 */
  zenMode?: boolean
  /** 默认主题颜色 */
  themeColor: 'indigo' | 'emerald' | 'violet'
}

const config: ZenithConfig = {
  title: 'VitePress Zenith',
  themeColor: 'indigo',
}

const siteTitle = config.title
//    ^?
```

## 2. 编译期错误波浪线诊断 (Error Diagnostics)

使用 `// @errors` 注解，文档可精准呈现预期类型错误，用于说明 API 的约束与反模式：

```ts twoslash
// @errors: 2322
interface ServerConfig {
  port: number
  host: string
}

// 此处将呈现红色错误波浪线：
const server: ServerConfig = {
  port: "8080",
  host: "localhost",
}
```

## 3. 代码行聚焦 (Focus)

通过在代码行末追加 `// [!code focus]`，突出展示最关键的逻辑行，弱化其他无关背景代码：

```ts
import { ref } from 'vue'

export function useCounter() {
  const count = ref(0)
  
  function increment() {
    count.value += 1 // [!code focus]
  }

  return { count, increment }
}
```

## 4. 差异对比标注 (Diff)

在版本升级或重构指南中，使用 `// [!code ++]` 与 `// [!code --]` 呈现直观的增删对比：

```ts
// 传统繁琐配置方式 // [!code --]
// const app = new LegacyApp({ debug: true }) // [!code --]

// 现代化链式开箱即用 // [!code ++]
const app = createZenithApp({ themeColor: 'indigo' }) // [!code ++]
```

## 5. 错误与警告行高亮 (Warning & Error Level)

```ts
console.log('系统初始化正常')
console.warn('警告：检测到使用了废弃的 API') // [!code warning]
console.error('致命错误：数据库连接超时') // [!code error]
```

## 6. 增强代码块容器：固定顶栏、限高滚动、展开全高与全屏查看

对于大型配置文件、复杂类型定义或深度源码推演，Zenith 通过构建期 `markdown-it` 增强插件与原生 `<dialog>` 全屏弹窗，提供统一且零遮挡的现代代码块阅读体验：

- **独立标题栏与常驻操作区**：顶栏独立于滚动容器之外，无论纵向还是横向滚动，复制、软换行、展开全高与全屏按钮始终常驻可用；
- **文件标题双语法兼容**：独立代码块同时支持 ```` ```ts [config.ts] ```` 与 ```` ```ts title="config.ts" ```` 两种写法渲染标题；在 `vp-code-group` 代码组内自动去重外边框与重复标题；
- **智能软换行**：`text` / `plaintext` / `txt` / `markdown` / `md` / `log`（不含 ASCII 目录树/框线图）默认启用软换行，也支持在围栏元信息中显式添加 `wrap` 或 `nowrap` 覆盖；手动切换仅作用于当前代码块；
- **自适应限高与双浏览模式**：桌面端默认保持 `560px` 舒适高度与极细内滚动条；实际内容溢出时自动显现**「展开 / 收起」**（收起时若顶部已滚出视口，平滑回滚防跳跃）与**「全屏」**按钮（基于原生 `<dialog>` 顶层渲染，支持独立软换行、复制与 `Esc` 关闭）；移动端默认自然展开无限高，长代码仍保留全屏查看入口。

```ts twoslash title="server.config.ts"
/**
 * 旗舰级文档站点全量配置范例
 * 演示固定顶栏、文件标题、自适应高度约束、原位展开全高与全屏查看弹窗
 */
export interface ZenithServerConfig {
  /** 站点端口 */
  port: number
  /** 运行主机 */
  host: string
  /** 开启 HTTPS 安全协议 */
  https?: boolean
  /** 允许跨域域名 */
  corsOrigins: string[]
  /** 响应超时时长 (ms) */
  timeout: number
  /** 存储桶配置 */
  storage: {
    driver: 'local' | 's3' | 'oss'
    bucket: string
    endpoint?: string
  }
  /** 鉴权与中间件密钥 */
  security: {
    jwtSecret: string
    tokenExpiresIn: number
  }
}

// 模拟完整企业级配置定义
export const serverConfig: ZenithServerConfig = {
  port: 8080,
  host: '0.0.0.0',
  https: true,
  corsOrigins: ['https://atengk.github.io'],
  timeout: 5000,
  storage: {
    driver: 's3',
    bucket: 'zenith-docs-assets',
    endpoint: 'https://s3.ap-northeast-1.amazonaws.com',
  },
  security: {
    jwtSecret: 'YOUR_JWT_SECRET_PLACEHOLDER',
    tokenExpiresIn: 86400,
  },
}

// 导出系统默认服务实例
export function bootstrapServer(config: ZenithServerConfig) {
  return `Server running on https://${config.host}:${config.port}`
}
```

## 7. 常规代码块与常规长代码块验证示例

以下示例不启用 Twoslash，专门用于对照验证独立标题栏、横/纵向滚动粘性行号、软换行切换、原位展开全高以及全屏弹窗查看：

### 7.1 常规短代码块（`[filename]` 标题语法）

```ts [vite.config.ts]
import { defineConfig } from 'vite'

export default defineConfig({
  base: '/',
  server: {
    port: 5173,
    open: false,
  },
})
```

### 7.2 常规长代码块（非 Twoslash + 超长单行）

```ts title="http-client.ts"
export interface RequestOptions extends RequestInit {
  /** 请求超时时间（毫秒），默认 10000ms，超时后会自动触发 AbortController 中断当前请求并抛出 TimeoutError */
  timeout?: number
  /** 基础服务地址前缀，例如 https://api.example.com/v2/resources/workspace/default */
  baseUrl?: string
  /** 失败重试次数，仅对网络错误与 502/503/504 等幂等临时故障生效 */
  retries?: number
}

export class HttpClient {
  private readonly baseUrl: string
  private readonly defaultTimeout: number

  constructor(options: { baseUrl?: string; timeout?: number } = {}) {
    this.baseUrl = options.baseUrl ?? ''
    this.defaultTimeout = options.timeout ?? 10_000
  }

  async request<T>(path: string, options: RequestOptions = {}): Promise<T> {
    const controller = new AbortController()
    const timeout = options.timeout ?? this.defaultTimeout
    const timer = setTimeout(() => controller.abort(), timeout)
    const targetUrl = `${options.baseUrl ?? this.baseUrl}${path}`

    try {
      const response = await fetch(targetUrl, {
        ...options,
        signal: controller.signal,
        headers: {
          'Content-Type': 'application/json',
          Accept: 'application/json',
          ...(options.headers ?? {}),
        },
      })

      if (!response.ok) {
        const message = await response.text().catch(() => response.statusText)
        throw new Error(`HTTP ${response.status} ${response.statusText} (${targetUrl}): ${message}`)
      }

      return (await response.json()) as T
    } finally {
      clearTimeout(timer)
    }
  }

  get<T>(path: string, options?: RequestOptions): Promise<T> {
    return this.request<T>(path, { ...options, method: 'GET' })
  }

  post<T>(path: string, body: unknown, options?: RequestOptions): Promise<T> {
    return this.request<T>(path, {
      ...options,
      method: 'POST',
      body: JSON.stringify(body),
    })
  }
}

export const httpClient = new HttpClient({
  baseUrl: 'https://api.example.com/v1',
  timeout: 8000,
})
```

## 8. 开关与可选源码切片元数据

全站开关位于 `docs/.vitepress/config.ts` 的 `themeConfig.zenith.codeFolding`（默认 `true`，保留键名向下兼容）；单篇文档可通过 Frontmatter 实时关闭：

```yaml
---
codeFolding: false
---
```

关闭后将实时隐藏增强顶栏、解除 `560px` 限高约束并恢复 VitePress 原生简洁代码块样式。

### 可选：`CodeBlockEnhanceOptions`（仓内 `<<<` 源码切片元数据）

对于大量使用 VitePress `<<< @/...#<region>` 仓内代码切片的文档库，可在 `docs/.vitepress/config.ts` 中向 `enhanceMarkdownCodeBlocks(md, options)` 传入可选参数（默认关闭，零侵入）：

```ts
import path from 'node:path'
import { enhanceMarkdownCodeBlocks } from './utils/markdown-code-blocks'

enhanceMarkdownCodeBlocks(md, {
  // 仓库根目录绝对路径：解析相对路径、反查 # region 真实行号（含软链接防越界校验）
  repoRoot: path.resolve(__dirname, '../..'),
  // 可选源码托管浏览地址：顶栏与全屏弹窗直达对应 #L<start>-L<end> 行
  sourceRepoUrl: 'https://github.com/your-org/your-repo/blob/main',
})
```

开启后将自动提供：
- **真实行号与范围徽标**：反查 `# region` 真实 1-based 起始行号并注入 `Lxx–Lyy` 范围徽标（3–5 位行号自适应加宽槽宽）；
- **路径左侧省略与一键复制**：长路径标题拆分为可左侧省略的目录前缀与永不截断的文件名，点击标题即可复制仓内相对路径；
- **源码直达外链**：顶栏与全屏弹窗一键打开托管仓库对应行范围。

