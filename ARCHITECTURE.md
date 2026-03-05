# OpenCode 项目架构解析

> 本文档面向初学者，帮助你理解 OpenCode 的代码组织和核心设计。

## 一、项目概览

**OpenCode** 是一个**开源 AI 编程助手**（类似 Cursor / Claude Code），以终端 TUI（文本用户界面）为主要交互方式，同时提供桌面应用和 Web 控制台。

- **语言**: TypeScript（使用 Bun 运行时）
- **包管理**: Bun workspace（monorepo 多包仓库）
- **构建**: Turbo + Bun
- **UI 框架**: Solid.js（前端）+ OpenTUI（终端 UI）

---

## 二、顶层目录结构

```
opencode/
├── packages/          # 核心！所有代码模块都在这里
│   ├── opencode/      # ⭐ 主程序（CLI + AI Agent 核心）
│   ├── console/       # Web 控制台（管理面板）
│   ├── desktop/       # 桌面应用（Electron/Tauri 类似）
│   ├── web/           # 官网/落地页
│   ├── docs/          # 文档站
│   ├── sdk/           # SDK（供外部集成使用）
│   ├── plugin/        # 插件系统
│   ├── ui/            # 共享 UI 组件库
│   ├── util/          # 共享工具函数
│   ├── script/        # 构建/部署脚本
│   ├── extensions/    # IDE 扩展（VS Code 等）
│   ├── identity/      # 身份认证服务
│   ├── slack/         # Slack 集成
│   ├── containers/    # 容器化相关
│   ├── enterprise/    # 企业版功能
│   ├── function/      # 云函数
│   └── app/           # 应用层
├── infra/             # 基础设施配置
├── sdks/              # 多语言 SDK
├── specs/             # API 规范
├── script/            # 全局脚本
├── .opencode/         # 项目级配置
├── sst.config.ts      # SST (Serverless Stack) 配置
├── turbo.json         # Turborepo 配置
└── package.json       # 根包配置
```

---

## 三、核心包：`packages/opencode`（重点学习）

这是整个项目的**心脏**，包含 CLI 工具和 AI Agent 的所有核心逻辑。

### 3.1 入口文件：`src/index.ts`

```
src/index.ts
  └── 使用 yargs 解析命令行参数
  └── 注册所有子命令（run, serve, auth, agent 等）
  └── 启动对应功能
```

### 3.2 源码目录结构

```
src/
├── cli/               # 命令行界面层
│   ├── cmd/           # 所有 CLI 子命令
│   │   ├── run.ts     # 主运行命令（启动 TUI）
│   │   ├── serve.ts   # 启动 HTTP 服务
│   │   ├── auth.ts    # 认证相关
│   │   ├── agent.ts   # Agent 模式
│   │   ├── mcp.ts     # MCP 协议管理
│   │   ├── pr.ts      # PR 相关操作
│   │   ├── tui/       # 终端 UI 相关命令
│   │   └── ...
│   ├── ui.ts          # TUI 渲染入口
│   └── bootstrap.ts   # 初始化引导
│
├── agent/             # ⭐ AI Agent 核心
│   ├── agent.ts       # Agent 主逻辑（对话循环、工具调用）
│   └── prompt/        # 系统提示词模板
│
├── provider/          # ⭐ AI 模型提供者
│   ├── provider.ts    # 统一的 Provider 抽象层
│   ├── models.ts      # 模型定义与配置
│   ├── auth.ts        # API 认证
│   ├── sdk/           # 各厂商 SDK 集成
│   └── transform.ts   # 消息格式转换
│
├── tool/              # ⭐ Agent 可用的工具集
│   ├── tool.ts        # 工具注册表基类
│   ├── registry.ts    # 工具注册管理
│   ├── bash.ts        # Bash 命令执行
│   ├── read.ts        # 读取文件
│   ├── write.ts       # 写入文件
│   ├── edit.ts        # 编辑文件
│   ├── multiedit.ts   # 批量编辑
│   ├── glob.ts        # 文件搜索
│   ├── grep.ts        # 内容搜索
│   ├── ls.ts          # 列出目录
│   ├── lsp.ts         # LSP 操作
│   ├── webfetch.ts    # 网页抓取
│   ├── websearch.ts   # 网页搜索
│   ├── codesearch.ts  # 代码搜索
│   ├── question.ts    # 向用户提问
│   ├── task.ts        # 子任务/子Agent
│   ├── plan.ts        # 计划模式
│   ├── todo.ts        # TODO 管理
│   ├── skill.ts       # 技能调用
│   └── apply_patch.ts # 补丁应用
│
├── session/           # ⭐ 会话管理
│   ├── index.ts       # 会话创建与管理
│   ├── llm.ts         # LLM 调用封装
│   ├── message.ts     # 消息模型
│   ├── prompt.ts      # Prompt 构建
│   ├── system.ts      # 系统提示词
│   ├── compaction.ts  # 上下文压缩
│   ├── summary.ts     # 对话摘要
│   ├── processor.ts   # 消息处理管道
│   ├── retry.ts       # 重试逻辑
│   └── revert.ts      # 回滚操作
│
├── server/            # HTTP API 服务
│   ├── server.ts      # Hono HTTP 服务器
│   ├── routes/        # API 路由
│   ├── event.ts       # 事件推送（SSE）
│   └── mdns.ts        # 局域网发现（mDNS）
│
├── storage/           # 数据持久化
│   ├── db.ts          # 数据库连接（SQLite via Drizzle ORM）
│   ├── schema.ts      # 数据库表定义
│   └── storage.ts     # 存储抽象层
│
├── lsp/               # LSP（语言服务协议）
│   ├── client.ts      # LSP 客户端
│   ├── server.ts      # LSP 服务管理
│   ├── language.ts    # 语言检测
│   └── index.ts       # LSP 入口
│
├── mcp/               # MCP（Model Context Protocol）
│   ├── index.ts       # MCP 服务管理
│   ├── auth.ts        # MCP 认证
│   └── oauth-*.ts     # OAuth 集成
│
├── config/            # 配置系统
├── command/           # 命令定义
├── permission/        # 权限管理
├── project/           # 项目信息
├── env/               # 环境变量
├── file/              # 文件操作
├── snapshot/          # 快照（用于回滚）
├── worktree/          # Git Worktree 管理
├── bus/               # 事件总线
├── plugin/            # 插件加载
├── skill/             # 技能系统
├── share/             # 会话分享
├── pty/               # 伪终端
├── shell/             # Shell 集成
├── patch/             # 补丁操作
├── format/            # 格式化
├── flag/              # 功能开关
└── util/              # 工具函数
```

---

## 四、核心架构设计（重点理解）

### 4.1 整体数据流

```
用户输入（终端 / Web / 桌面）
        │
        ▼
┌─────────────────┐
│   CLI 层        │  ← yargs 解析命令
│   (cli/)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Session 层     │  ← 管理对话会话
│  (session/)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agent 层       │  ← 核心！AI 对话循环
│  (agent/)       │     1. 接收用户消息
│                 │     2. 调用 LLM
│                 │     3. 执行工具
│                 │     4. 返回结果
└────────┬────────┘
         │
    ┌────┴─────┐
    ▼          ▼
┌────────┐ ┌────────┐
│Provider│ │ Tools  │
│(AI模型)│ │(工具集)│
└────────┘ └────────┘
```

### 4.2 Agent 循环（最核心的设计）

Agent 的工作方式是一个**循环**：

```
while (未完成) {
  1. 把用户消息 + 历史对话 发给 LLM
  2. LLM 返回：
     - 纯文本回答 → 结束
     - 工具调用请求 → 执行工具 → 把结果加入历史 → 回到步骤 1
}
```

这就是 AI Agent 的核心原理。LLM 不只是"聊天"，它可以**决定调用哪些工具**（读文件、写文件、执行命令等），然后根据工具返回的结果继续思考。

### 4.3 Provider 多模型支持

项目通过 Vercel AI SDK（`ai` 包）统一了多个 AI 提供商的接口：

```
Provider 抽象层
├── Anthropic (Claude)
├── OpenAI (GPT)
├── Google (Gemini)
├── AWS Bedrock
├── Azure OpenAI
├── Groq
├── Mistral
├── xAI (Grok)
├── Cerebras
├── DeepInfra
├── Together AI
├── OpenRouter
├── Perplexity
├── Cohere
└── ... 更多
```

### 4.4 工具系统设计

每个工具都遵循统一的接口：
- **名称** + **描述**（告诉 LLM 这个工具能做什么）
- **参数 Schema**（用 Zod 定义，告诉 LLM 参数格式）
- **执行函数**（实际执行逻辑）
- **权限检查**（某些工具需要用户确认）

工具对应的 `.txt` 文件是给 LLM 看的**工具描述提示词**。

### 4.5 存储层

- 使用 **SQLite** 数据库（通过 Drizzle ORM）
- 存储会话历史、消息记录、配置等
- `schema.ts` 定义了所有数据库表

---

## 五、TUI（终端界面）

终端 UI 使用了 `@opentui/solid` —— 一个基于 Solid.js 的终端 UI 框架：

```
cli/ui.ts          # TUI 启动入口
cli/cmd/tui/       # TUI 相关命令
  ├── attach.ts    # 连接到已有会话
  └── thread.ts    # 对话线程 UI
```

### 为什么用 Solid.js 做终端 UI？

Solid.js 的响应式系统非常适合做实时更新的终端界面，`@opentui` 库将 Solid.js 的组件模型映射到终端渲染。

---

## 六、HTTP 服务层

`server/` 目录提供了一个基于 **Hono** 的 HTTP API：

```
server/
├── server.ts      # Hono 应用创建
├── routes/        # REST API 路由
├── event.ts       # SSE（Server-Sent Events）实时推送
└── mdns.ts        # mDNS 局域网服务发现
```

这个 API 让 Web 控制台和桌面应用能够远程连接到 opencode 实例。

---

## 七、关键技术栈总结

| 技术 | 用途 |
|------|------|
| **Bun** | JavaScript/TypeScript 运行时 |
| **TypeScript** | 主要编程语言 |
| **yargs** | CLI 参数解析 |
| **Vercel AI SDK** | 统一多 LLM Provider 接口 |
| **Solid.js** | 响应式 UI（终端 + Web） |
| **@opentui** | 终端 UI 框架 |
| **Hono** | HTTP 服务框架 |
| **Drizzle ORM** | 数据库 ORM |
| **SQLite** | 本地数据库 |
| **MCP** | Model Context Protocol |
| **LSP** | Language Server Protocol |
| **Zod** | 数据验证 |
| **SST** | 云基础设施（Serverless） |
| **Turborepo** | Monorepo 构建工具 |

---

## 八、学习建议路径

如果你想深入学习这个项目，建议按以下顺序：

1. **入口** → `packages/opencode/src/index.ts`（了解 CLI 怎么启动的）
2. **Agent** → `packages/opencode/src/agent/agent.ts`（理解 AI Agent 循环）
3. **工具** → `packages/opencode/src/tool/`（看看 Agent 能调用哪些工具）
4. **Provider** → `packages/opencode/src/provider/`（如何接入不同 AI 模型）
5. **Session** → `packages/opencode/src/session/`（会话如何管理）
6. **Server** → `packages/opencode/src/server/`（HTTP API 如何暴露）
7. **Storage** → `packages/opencode/src/storage/`（数据如何持久化）

---

## 九、核心设计模式

1. **Monorepo 多包架构** — 将功能拆分为独立包，便于复用和维护
2. **Provider 模式** — 抽象多个 AI 提供商，统一接口
3. **工具注册模式** — 工具可插拔，通过注册表管理
4. **事件驱动** — 通过事件总线（`bus/`）解耦各模块
5. **响应式 UI** — 使用 Solid.js 的信号系统做实时界面更新
6. **会话持久化** — 所有对话记录持久化到 SQLite，支持恢复和分享
