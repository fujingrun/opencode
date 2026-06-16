OpenCode 项目架构分析
📋 项目概述
OpenCode 是一个 AI 驱动的开发工具（类似 Cursor 的 AI 编程助手），支持多种使用模式：CLI 终端应用、TUI 界面、Web 应用和桌面应用。

技术栈：Bun + TypeScript + Effect (函数式编程框架)
前端：SolidJS + TailwindCSS
后端：Hono (Cloudflare Workers)
数据库：SQLite (Drizzle ORM)
部署：Cloudflare Workers + AWS
🗂️ 整体架构分布图

┌─────────────────────────────────────────────────────────────────────────────┐
│                              项目根目录                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  配置文件: package.json, sst.config.ts, tsconfig.json, turbo.json          │
│  脚本: install, script/                                                    │
│  基础设施: infra/, github/, nix/, patches/                                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌───────────────┐          ┌───────────────┐          ┌───────────────┐
│  核心包 Core   │          │  LLM 包       │          │  SDK 包       │
│  packages/core│          │  packages/llm │          │  packages/sdk │
└───────────────┘          └───────────────┘          └───────────────┘
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────┐          ┌───────────────┐          ┌───────────────┐
│  主程序包     │          │  Server 包    │          │  UI 包        │
│ packages/opencode│        │  packages/server│        │  packages/ui  │
└───────────────┘          └───────────────┘          └───────────────┘
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────┐          ┌───────────────┐          ┌───────────────┐
│  应用层      │          │  身份认证    │          │  插件系统    │
│ app/web/desktop│        │ packages/identity│       │ packages/plugin│
└───────────────┘          └───────────────┘          └───────────────┘
📦 核心包详解
1. packages/core - 核心业务逻辑
核心中的核心，包含所有业务逻辑：

目录/模块	功能说明
account.ts	账户管理
agent.ts	AI Agent 核心
catalog.ts	模型/包目录管理
config.ts	配置管理
credential.ts	凭证管理
event.ts	事件系统
git.ts	Git 操作封装
integration.ts	集成（IDE、编辑器）
permission.ts	权限系统
project.ts	项目管理
session.ts	会话管理
tool.ts	工具定义
database/	数据库层
session/	会话存储
tool/	内置工具集
2. packages/llm - LLM 抽象层
大语言模型调用抽象：


packages/llm/
├── src/
│   ├── llm.ts          # 核心接口
│   ├── tool.ts         # 工具运行时
│   ├── provider.ts     # Provider 抽象
│   ├── providers/    # 模型提供商实现
│   │   ├── anthropic.ts
│   │   ├── openai.ts
│   │   ├── google.ts
│   │   └── xai.ts
│   ├── protocols/     # 协议定义
│   ├── route/        # 路由逻辑
│   └── schema/      # 请求/响应 schema
3. packages/opencode - CLI 入口
命令行工具主入口：


packages/opencode/src/
├── index.ts              # CLI 入口 (yargs)
├── cli/
│   ├── cmd/           # CLI 命令
│   │   ├── run.ts     # 主运行命令
│   │   ├── generate.ts
│   │   ├── serve.ts
│   │   └── ...
│   └── ui.ts         # CLI UI
├── account/           # 账户模块
├── agent/            # Agent 模块
├── auth/            # 认证模块
├── bus/             # 事件总线
├── config/          # 配置
├── control-plane/   # 控制平面
├── effect/        # Effect 副作用
├── git/           # Git 集成
├── ide/           # IDE 集成
├── mcp/          # MCP (Model Context Protocol)
├── plugin/       # 插件系统
├── project/      # 项目模块
├── provider/    # Provider 管理
├── server/      # Server 通信
├── session/      # 会话管理 ⭐核心
│   ├── llm.ts        # LLM 对话
│   ├── processor.ts   # 消息处理
│   ├── prompt.ts      # Prompt 构建
│   ├── compaction.ts # 压缩/整理
│   └── ...
├── skill/       # Skill 技能系统
├── tool/        # 工具集 ⭐
│   ├── edit.ts       # 编辑工具
│   ├── read.ts       # 读取工具
│   ├── apply_patch.ts
│   ├── shell.ts     # Shell 执行
│   ├── glob.ts     # 文件搜索
│   ├── grep.ts    # 内容搜索
│   ├── lsp.ts    # LSP 调用
│   ├── registry.ts # 工具注册表
│   └── ...
└── util/        # 工具函数
4. packages/server - 后端 API
Cloudflare Workers API 服务：


packages/server/src/
├── api.ts          # API 入口
├── auth.ts         # 认证
├── handlers/      # 请求处理
│   ├── session.ts
│   ├── message.ts
│   ├── pty.ts
│   ├── agent.ts
│   └── ...
└── groups/       # API 路由组
    ├── session.ts
    ├── message.ts
    └── ...
5. packages/app - Web 应用
SolidJS Web 应用（用户界面）：


packages/app/src/
├── src/
│   ├── routes/     # 路由
│   ├── components/
│   ├── pages/
│   └── ...
6. packages/desktop - 桌面应用
Electron 桌面应用：


packages/desktop/
├── electron.vite.config.ts
├── electron-builder.config.ts
└── src/
7. packages/tui - 终端 UI
TUI 终端界面：


packages/tui/src/
🔧 关键依赖关系

┌─────────────────────────────────────────────────────────────────┐
│                         依赖关系图                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│    ┌─────────┐     ┌─────────┐     ┌─────────┐                  │
│    │  SDK    │────▶│  Core   │◀────│  LLM   │                  │
│    └─────────┘     └─────────┘     └─────────┘                  │
│         │              │              │                           │
│         ▼              ▼              ▼                           │
│    ┌─────────────────────────────────────┐                   │
│    │         packages/opencode              │                   │
│    │    (CLI + 核心业务逻辑集成)        │                   │
│    └─────────────────────────────────────┘                   │
│                        │                                      │
│         ┌──────────────┼──────────────┐                     │
│         ▼              ▼              ▼                      │
│    ┌─────────┐  ┌─────────┐  ┌─────────┐                   │
│    │ Server  │  │  App    │  │ Desktop │                   │
│    └─────────┘  └─────────┘  └─────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
🚀 启动入口
命令	说明
bun dev	开发 CLI 版本
bun dev:desktop	开发桌面应用
bun dev:web	开发 Web 应用
bun dev:console	开发 Console
💡 二开建议
新增工具：在 packages/opencode/src/tool/ 添加新工具，然后在 registry.ts 注册
新增 Provider：在 packages/llm/src/providers/ 添加实现
新增 Skill：在 packages/opencode/src/skill/ 添加 Skill 定义
修改会话逻辑：重点关注 packages/opencode/src/session/ 目录
修改 Prompt：修改 packages/opencode/src/session/prompt/ 目录下的模板
这个项目结构清晰，采用 monorepo 架构，packages 之间的依赖关系明确。核心业务逻辑在 core 和 opencode 包中，llm 包负责模型抽象，server 提供 API 服务，app/desktop/tui 提供不同的前端入口。
