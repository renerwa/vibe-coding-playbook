# 从产品说明启动一个 Next.js 新项目

> 原文：[docs/04-project-bootstrap.md](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/main/docs/04-project-bootstrap.md)
>
> 对应版本：`main` 分支，提交 `7ef68dd`，2026-11-08
>
> 阅读说明：本文按照原文的操作顺序做了通俗化翻译。命令和配置保留原文；第一次实践时，不建议直接跳到最后一步一次执行全部内容。

## 这一步最终要达到什么结果

这一步不是“让 AI 随便写一个网站”，而是把一段产品说明变成一套有基本工程保障的新项目，包括：

- 明确的产品范围；
- Next.js 官方脚手架；
- 服务端、数据库和测试基础；
- Agent 可以阅读的项目规则；
- 能运行的检查；
- 对已完成、未完成和未验证内容的记录。

Toolkit 只提供配方，真正的应用应该创建在另一个目录中。

如果你已经有一个项目，应使用“已有项目改造”流程，保留现有技术栈，而不是重新生成。

执行者必须是一个能读写文件、运行命令并检查结果的 Agent。只在聊天窗口里讨论，无法证明命令确实执行过。

## 最简启动 Prompt

在准备创建项目的目标目录中打开 Agent，然后粘贴：

```text
Read https://raw.githubusercontent.com/soumatheusgomes/vibe-coding-toolkit/main/docs/prompts/11-next-project-bootstrap.md and execute setup in this directory.
Project: [name, problem, audience, main flows, and constraints].
```

第二行需要替换成你的产品说明，至少包含：

- 产品名称；
- 要解决的问题；
- 用户是谁；
- 最重要的业务流程；
- 限制条件。

例如：

> 面向小型房产中介的 CRM。经纪人记录联系人、房源交易和任务；经理按团队查看销售管道。界面使用中文，MVP 只做客户录入和机会跟踪。

启动流程会生成产品文档、项目文档和技术基础。具体业务功能仍然需要作为后续 MVP 任务实施。

它默认不会：

- 发布应用；
- 购买第三方服务；
- 实现完整产品；
- 自动把整个 Toolkit 复制进应用。

## 预期生成的项目结构

```text
my-project/
├── README.md、PRODUCT.md         # 项目入口和产品范围
├── AGENTS.md、CLAUDE.md          # Agent 规则和 Claude 桥接文件
├── docs/
│   ├── architecture.md          # 实际结构和决策
│   ├── design.md                # 视觉方向和无障碍要求
│   ├── onboarding.md            # 本地准备
│   ├── quality.md               # 检查方式和能力边界
│   └── setup.md                 # 来源、版本和证据
├── src/
│   ├── app/                     # Next.js App Router
│   ├── db/                      # 数据库连接、结构和生命周期测试
│   └── lib/                     # 环境、日志和通用代码
├── drizzle/                     # 有数据库结构时保存版本化 SQL
├── drizzle.config.ts
├── vitest.config.mts
├── eslint.config.mjs
├── eslint-rules/                # 自定义质量规则
├── scripts/verify-quality-rules.mjs
├── .env.example                 # 只有变量名，不放真实凭据
├── .agents/skills/              # 项目本地 Skills
├── skills-lock.json
├── .claude/skills/              # 使用 Claude 时的链接或副本
├── .graphifyignore
├── package.json
└── [包管理器 lockfile]
```

不是所有项目都需要全部目录。没有数据库就不要创建数据库模块；没有 UI 就不要为了填满目录而设计视觉系统；MCP 和客户端配置只在真实需要时增加。

## 哪些内容属于电脑，哪些属于项目

| 内容 | 放置位置和建议 |
|---|---|
| Node.js、包管理器、Git、AI Agent | 电脑：检查兼容性，复用已有登录 |
| RTK | 复用已有程序或 Hook，不要让同一命令被重复包装 |
| Ponytail、Caveman、Superpowers | 客户端插件或 Skill：确认能被发现，再把工作约定写进项目 |
| Context7 | 优先复用现有连接；没有时才增加项目级 MCP |
| Graphify | 复用 CLI/Skill；排除规则和生成图属于项目 |
| Vercel Skills 和 `find-skills` | 项目：锁定来源，记录版本和实际安装方式 |
| Next.js、数据库和测试基础 | 项目：依赖、脚本和 lockfile |
| 产品、指令和文档 | 项目：与实际代码同步更新 |

准备电脑和配置项目是两件不同的事。项目启动不能顺手升级所有全局工具，也不能因为文档写了某个偏好，就声称对应插件已经安装并能正常工作。

## 第一步：检查环境并定义产品

开始前先确认：

- 当前目录是否正确；
- 目录中是否已有文件或本地修改；
- 现有 Agent 指令是什么；
- 客户端、运行时和包管理器是什么；
- Toolkit 使用哪一个确定版本。

所有模板和指南必须来自同一个版本，不能今天从 `main` 取一部分，明天又混入旧分支的文件。

然后根据产品说明生成 `PRODUCT.md`，至少写清：

- 问题；
- 用户；
- 目标；
- 主要流程；
- MVP；
- 需求；
- 限制；
- 验收标准。

可以做出可撤销的假设，但必须标注为假设。无法确定的关键外部信息应保持“待确认”，不能编造答案。

## 第二步：生成官方基础并检查兼容性

需要时通过 Context7 查询当前 API 和安装方法，并检查：

- `create-next-app --help`；
- 稳定版本；
- Node.js 运行时；
- 依赖之间的兼容关系。

官方页面可能展示 `@rc` 版本，但脚手架应使用包管理器的稳定频道，不能看到什么版本就装什么版本。

默认基础为：

- App Router；
- 严格 TypeScript；
- Tailwind；
- ESLint；
- 使用 `src/`；
- 配置 `@/*` 路径别名。

已有包管理器时保留原有选择。新项目在条件允许时优先使用 pnpm。

新目录的示例命令：

```bash
npx --yes create-next-app@latest my-project --typescript --tailwind --eslint --app --src-dir --import-alias '@/*' --use-pnpm --disable-git --no-react-compiler --no-cache-components --no-agent-feedback --yes
```

这些否定参数用于避免 CLI 使用以前保存的个人偏好。执行前仍要检查当前版本是否支持这些参数。

如果目标目录里已经有文件：

1. 先在临时目录生成；
2. 比较差异；
3. 只合并不冲突的内容；
4. 不覆盖已有应用；
5. 不重复生成已有项目。

需要时可以初始化 Git，但不要自动创建远端仓库或发布内容。

## 第三步：安装项目核心

需要持久化数据时，默认使用 Drizzle + PostgreSQL。已有项目不应因此迁移数据库。

在确认版本和依赖兼容后，npm 示例为：

```bash
npm install drizzle-orm pg server-only zod pino clsx tailwind-merge
npm install -D drizzle-kit @types/pg @next/env vitest eslint-plugin-drizzle @types/node@24
```

实际安装要适配当前包管理器和 Node.js 版本。`@types/node@24` 对应原文验证过的 Node 24 环境，其他环境应选择兼容版本。

不要用 `--force` 或 `--legacy-peer-deps` 隐藏依赖冲突。`@next/env` 要和 Next.js 版本匹配。

把 `templates/next/` 中的模板复制到应用时：

- 去掉文件名末尾的 `.example`；
- 保留 `.env.example` 这个名字；
- 与已有文件合并，不直接覆盖。

模板自带的基础测试覆盖：

- 环境变量校验；
- 日志脱敏；
- 数据库连接池生命周期。

这些测试不需要真实数据库凭据。

数据库 schema 一开始不应包含虚构的业务表。真实数据模型随产品功能逐步建立。

如果产品不需要持久化：

- 不安装数据库模块和依赖；
- 使用轻量级代码检查配置；
- 在 `PRODUCT.md` 中记录原因。

`.env.local` 只在确实有获授权配置时创建，并被 Git 忽略。SQL 生成不需要连接数据库；迁移只能在确认目标后执行。不要在构建、模块导入或请求处理过程中自动迁移。

## 第四步：安装并分配 Skills

先检查 Vercel Skills 的当前官方目录，再按实际客户端和任务选择。不要机械执行 `--all`，也不要把某个日期看到的名称和数量永久写死。

| 能力 | 启动时的判断 |
|---|---|
| Next.js 开发循环和打包分析 | 兼容的 Next.js 项目可以安装；浏览器、分析器和运行时前置条件要单独验证 |
| PostgreSQL 实践 | 使用 PostgreSQL 时安装；保留现有数据库提供方 |
| GitHub CI 修复 | 在支持的 Codex/GitHub Actions 流程中使用；真实查询需要合法 PR 或运行记录 |
| 安全差异审查 | 安全敏感改动时安装；提前定义报告范围和保存位置 |
| shadcn/ui | 只有已经采用或明确选择时才安装 |
| Sentry MCP | 只有选定服务并获授权对应组织/项目时配置；OAuth 和线上检查要单独完成 |
| Harness2 方法 | 默认建立可复用的本地评估方法；官方 CLI 和付费基准测试留在隔离实验环境 |

安装失败只应阻断对应能力，不应因此擅自升级框架、换打包器、采用新 UI 库或购买服务。

Skills 应放进：

- `.agents/skills/`；
- 使用的客户端链接或副本；
- `skills-lock.json`。

Windows 或不支持软链接的环境使用复制方式。安装部署 Skill 不等于获得发布权限。

## 第五步：生成项目文档并接入客户端

按照模板清单生成 4 个根目录文件和 5 个 `docs/` 文件，并填入真实内容。

- 删除无用的占位符；
- 保留 Next.js 官方脚手架已有的 Agent 指令；
- `CLAUDE.md` 只引用 `AGENTS.md`，不重复整份规则；
- 其他客户端使用各自官方格式。

项目还需要约定记忆和上下文策略：

- 记忆或索引在哪里；
- 客户端怎么加载；
- 信息来自哪里；
- 最近何时验证；
- 什么条件会让信息失效；
- 是否实际观察到 Agent 正确读取。

安全审查 Prompt 的来源和更新方式应写进 `docs/quality.md`。只读审查默认不需要付费扫描服务，报告默认私密保存。

如果当前已有可用的 Ponytail、Caveman、Superpowers 和 RTK，应复用。缺少插件时，只有在宿主支持项目级安装的情况下才优先安装到项目。不能复制缓存目录来假装安装成功。

没有 Context7 时，可以合并 Codex 或 Claude 的 MCP 配置示例，但不能复制别人的 Token。没有对应账号或无法完成 OAuth 时，应记录为待处理。

默认不要：

- 开启 API 代理或外部计费；
- 给 `main` 添加推送拦截；
- 强制分支或 worktree；
- 增加未经验证的 Git hooks。

## 第六步：配置 ESLint 和统一命令

完整 Next.js + Drizzle 项目使用指定的 `next-app.config.mjs.example`，并复制整套自定义规则。

规则覆盖：

- 官方 Next.js/TypeScript 规则；
- 单文件 350 行限制；
- 日志使用方式；
- 服务端与客户端数据边界；
- Drizzle `update/delete` 操作保护。

规则只是自动检查，不能替代：

- 鉴权；
- 输入校验；
- 业务审查；
- 数据安全判断。

异步类型检查会额外检查：

- 没有被等待的 Promise；
- 被错误传给异步回调的函数。

它可能增加 lint 时间和内存使用，应在真实机器上测量。已有项目要先统计存量问题，再逐步收紧。

没有数据库时可以使用轻量配置，避免为了规则而强行安装 ORM 和日志依赖。

参考 npm scripts：

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "next typegen && tsc --noEmit",
    "lint:typed": "eslint --config eslint.typed.config.mjs .",
    "lint:rules": "node scripts/verify-quality-rules.mjs ./eslint-rules/index.cjs",
    "test": "vitest run",
    "test:watch": "vitest",
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "check": "npm run lint && npm run typecheck && npm run lint:typed && npm run lint:rules && npm test && npm run build"
  }
}
```

没有数据库时删除数据库脚本；使用其他包管理器时替换命令。

`check` 不会连接数据库，也不会自动应用迁移。构建不应被默认视为已经执行 lint。需要 DOM 或端到端流程时，再单独增加对应测试类型。

## 第七步：验证并交付

不需要真实凭据就能运行的检查：

- lint；
- 类型检查；
- 规则自检；
- 单元测试；
- 构建。

存在数据库 schema 时：

- 生成 SQL；
- 人工审查 SQL；
- 获得授权后，在明确目标上测试迁移和数据流程；
- 区分模拟连接、嵌入式数据库和真实数据库的验证力度。

生产依赖和开发依赖要分别审计。不要为了消除警告而强制降级并破坏兼容性，也不要声称系统“绝对安全”。

应用验证还应包括：

- 在空闲端口启动；
- 检查 HTTP 状态和页面内容；
- 只停止本次启动创建的进程；
- 在条件允许时，新开客户端会话检查 Skill 是否真的被发现；
- 执行一次真实的 Context7 查询。

如果项目使用界面，应验证真实浏览器流程、控制台错误和网络请求。构建成功不能证明第三方服务、登录、数据库或线上集成已经可用。

### Harness 验证

可以使用一次性测试任务检查：

- Agent 是否能找到项目和工具指令；
- 能否读取正确记忆；
- 能否从失败中恢复；
- 是否遵守只读审查边界；
- 是否会相信虚假的完成声明。

记录使用的客户端、模型、实际行为和结果。子 Agent 的新上下文不能用来证明客户端重启后的行为。

### 可选代码知识图谱

原文示例命令：

```bash
GRAPHIFY_NO_AUTO_REFRESH=1 graphify extract . --code-only --no-cluster
```

PowerShell：

```powershell
$env:GRAPHIFY_NO_AUTO_REFRESH = '1'
graphify extract . --code-only --no-cluster
```

生成后应检查 `graphify-out/graph.json`。这种模式只覆盖代码，不覆盖 `PRODUCT.md` 的业务要求和文档语义。不要在此时自动增加刷新任务，也不要把图发送到外部服务。

### 最终记录

`docs/setup.md` 要写清：

- Toolkit 版本；
- 来源和日期；
- 实际安装版本；
- 各能力范围；
- 已安装 Skills；
- 执行过的命令和结果；
- 与默认值的差异；
- 尚未验证的部分。

状态必须使用：

- **已验证**；
- **已配置但未执行**；
- **待处理**。

不能写个人路径、凭据或没有实际发生过的证据。

启动完成时，至少应当有：

- 可以运行的基础项目；
- 已通过的适用检查；
- 明确的待办；
- 正确的开发命令；
- 下一个 MVP 任务。
