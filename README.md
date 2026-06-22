# Eve Agent Demo

一个用于学习 [Vercel eve](https://eve.dev/) 的最小天气 Agent 项目。

项目使用 Anthropic API 直连 Claude Opus 4.8，并提供一个返回模拟天气数据的 `get_weather` 工具。天气结果仅用于演示，不是真实数据。

## 项目结构

```text
agent/
├── agent.ts              # 模型与运行时配置
├── instructions.md       # Agent 系统提示词
├── channels/eve.ts       # eve HTTP Channel 与访问控制
└── tools/get_weather.ts  # 模拟天气工具
```

eve 根据文件路径自动发现能力。例如，`agent/tools/get_weather.ts` 会被注册为 `get_weather` 工具。

## 环境要求

- Node.js 24.x
- npm
- Anthropic API Key

## 本地运行

安装依赖：

```bash
npm install
```

在项目根目录创建 `.env.local`：

```dotenv
ANTHROPIC_API_KEY=你的_API_Key
```

`.env.local` 已被 Git 忽略，请勿把 API Key 写入源代码或提交到仓库。

如果当前网络需要本地代理，先确保代理服务正在运行并设置环境变量：

```bash
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
```

启动交互式开发界面：

```bash
npm run dev
```

然后可以输入：

```text
北京天气怎么样？
```

Agent 会调用 `get_weather`，并明确提示天气数据是模拟的。

## 常用命令

```bash
npm run dev        # 启动本地开发环境和交互式 TUI
npm run typecheck  # TypeScript 类型检查
npm run build      # 构建生产产物
npm run start      # 启动已构建的本地服务
```

## 模型配置

本项目通过 `@ai-sdk/anthropic` 直接访问 Anthropic：

```ts
model: anthropic("claude-opus-4-8")
```

注意，Anthropic 原生 API 的模型 ID 是 `claude-opus-4-8`；Vercel AI Gateway 对应的字符串 ID 则是 `anthropic/claude-opus-4.8`，两者不要混用。

## 部署到 Vercel

可以在 `eve dev` 中运行 `/deploy`，也可以使用 Vercel CLI：

```bash
npx vercel link
npx vercel deploy --prod
```

部署前，需要在 Vercel 项目的 **Settings → Environment Variables** 中添加 `ANTHROPIC_API_KEY`，并选择 Production 环境。修改环境变量后需要重新部署。

当前 Channel 使用 `placeholderAuth()`，会拒绝生产环境中的普通浏览器请求。正式开放前，请在 `agent/channels/eve.ts` 中接入 Auth.js、Clerk、JWT/OIDC 等真实认证方案。

## 参考资料

- [eve 文档](https://eve.dev/docs)
- [Agent 配置](https://eve.dev/docs/agent-config)
- [Vercel 部署指南](https://eve.dev/docs/guides/deployment)
- 安装依赖后也可以直接阅读 `node_modules/eve/docs/`
