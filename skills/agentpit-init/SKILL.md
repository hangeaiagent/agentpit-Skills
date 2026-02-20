---
name: agentpit-init
description: 初始化 AgentPit 功能模块配置，收集功能名称、路由组、权限要求，生成 state.json
user-invocable: true
---

# AgentPit 功能模块初始化

初始化 AgentPit 新功能模块配置，生成 `.agentpit/state.json` 供后续开发使用。

**工具使用：** 收集用户输入时使用 `AskUserQuestion` 工具。

---

## 工作流程

### 第零步：环境检查

确认当前目录是 AgentPit 项目根目录：

```
📂 当前工作目录: /path/to/agentpit

检查以下文件是否存在：
✅ prisma/schema.prisma
✅ lib/auth.ts
✅ app/ 目录
✅ package.json
```

如有缺失，提示用户切换到正确的 AgentPit 项目目录。

---

### 第一步：检查现有配置

首先检查 `.agentpit/state.json` 是否存在：

**如果存在**：读取并显示当前配置摘要，询问是修改配置还是继续使用。

**如果不存在**：继续到第二步。

---

### 第二步：收集功能信息

#### 2.1 功能名称

使用 `AskUserQuestion` 收集：

- **功能名称**（英文 kebab-case，如 `agent-detail`、`billing`、`leaderboard`）
- **功能描述**（简短说明，如"Agent 详情页面，展示 Agent 信息和调用统计"）

#### 2.2 功能类型

询问属于哪类功能（单选）：

| 选项 | 说明 | 对应路由组 |
|------|------|-----------|
| 用户功能页面 | 需要登录才能访问的功能 | `(platform)` |
| 公开营销页面 | 无需登录的展示页面 | `(marketing)` |
| 纯 API 接口 | 仅后端 API，无前端页面 | `api` |
| 管理后台功能 | 需要 ADMIN 角色 | `(platform)/admin` |

#### 2.3 权限要求

根据上面的功能类型自动推断，并确认：

| 功能类型 | 默认权限 |
|---------|---------|
| 用户功能页面 | `requires_auth: true`, `requires_role: "USER"` |
| 公开营销页面 | `requires_auth: false` |
| 纯 API 接口 | `requires_auth: true`, `requires_role: "USER"` |
| 管理后台功能 | `requires_auth: true`, `requires_role: "ADMIN"` |

#### 2.4 数据库需求

询问是否需要新增 Prisma model（多选）：

- 不需要，使用现有 model（User、Agent、Application、ApiKey、UsageLog 等）
- 需要新增 model（请描述 model 名称和主要字段）

**重要提醒**：新增 model 必须使用 `@@map("apbase_ModelName")` 表名前缀规范。

#### 2.5 API 路由

收集需要的 API 路由列表，例如：

```
GET  /api/v1/agents/:id        获取 Agent 详情
POST /api/v1/agents/:id/call   调用 Agent
GET  /api/v1/agents/:id/stats  获取统计数据
```

---

### 第三步：确认配置

展示收集的配置摘要：

```
📋 功能配置摘要

功能名称: agent-detail
功能描述: Agent 详情页面，展示 Agent 信息和调用统计
路由组: (platform)
权限: 需要登录，USER 角色

新增 Prisma Model: 无

API 路由:
- GET  /api/v1/agents/:id
- POST /api/v1/agents/:id/call

确认以上配置是否正确？
```

---

### 第四步：生成配置文件

#### 4.1 创建 `.agentpit/state.json`

```json
{
  "version": "1.0",
  "stage": "init",
  "feature_name": "agent-detail",
  "feature_description": "Agent 详情页面，展示 Agent 信息和调用统计",
  "modules": ["page", "api"],
  "config": {
    "route_group": "(platform)",
    "api_prefix": "/api/v1",
    "requires_auth": true,
    "requires_role": "USER",
    "new_models": [],
    "api_routes": [
      { "method": "GET", "path": "/api/v1/agents/:id", "description": "获取 Agent 详情" },
      { "method": "POST", "path": "/api/v1/agents/:id/call", "description": "调用 Agent" }
    ]
  },
  "prd": {}
}
```

---

### 第五步：输出结果

```
✅ AgentPit 功能模块配置已完成！

功能名称: agent-detail
已保存配置到 .agentpit/state.json

⚠️  提示：可将 .agentpit/ 添加到 .gitignore

下一步：
- 运行 /agentpit-prd 定义产品需求（推荐）
- 或运行 /agentpit-dev --quick 快速生成代码
```

---

## 现有 Prisma Model 参考

AgentPit 项目中已有以下 model，使用时无需新建：

| Model | 说明 | 表名 |
|-------|------|------|
| `User` | 用户 | `apbase_User` |
| `Agent` | AI Agent | `apbase_Agent` |
| `Application` | 开发者应用 | `apbase_Application` |
| `ApiKey` | API 密钥 | `apbase_ApiKey` |
| `UsageLog` | 调用日志 | `apbase_UsageLog` |
| `AgentReview` | Agent 评价 | `apbase_AgentReview` |
| `AgentFavorite` | Agent 收藏 | `apbase_AgentFavorite` |
| `AgentEvaluation` | Agent 评测 | `apbase_AgentEvaluation` |
| `Leaderboard` | 排行榜 | `apbase_Leaderboard` |
| `OAuthCode` | OAuth 授权码 | `apbase_OAuthCode` |

---

## 新增 Model 规范

如需新增 Prisma model，必须遵守：

```prisma
model NewFeature {
  id        String   @id @default(cuid())
  userId    String
  // ... 其他字段

  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())
  updatedAt DateTime @default(now()) @updatedAt

  @@index([userId])
  @@map("apbase_NewFeature")  // ⚠️ 必须加此前缀
}
```
