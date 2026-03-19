---
name: agentpit-tokens
description: 在 AgentPit 项目中生成 token 消耗上报接口，包含 Prisma model 和 API 路由
user-invocable: true
---

# AgentPit Token 消耗上报接口生成

帮助开发者在 AgentPit 代码库中生成 token 消耗上报相关代码，供外部开发者的 Agent 应用在执行完成后将 token 消耗数据（消耗量、调用开始时间、结束时间）回传给 AgentPit 平台。

**工具使用：** 收集用户输入时使用 `AskUserQuestion` 工具。

---

## 前置条件检查

### 1. 环境检查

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

### 2. 检查 state.json

- **`.agentpit/state.json` 不存在** → 自动创建，写入初始配置
- **存在且 `stage == "ready"`** → 询问：`已有生成记录，是否要重新生成 token 上报接口？`
- **其他情况** → 继续

---

## 用户输入收集

### 第一步：确认基础配置

展示默认配置并请用户确认：

```
📋 Token 上报接口配置

API 路径: POST /api/v1/tokens/report
认证方式: ApiKey Bearer Token（agp_xxx）
数据模型: TokenUsage（新建）

关联模型:
- Agent（记录哪个 Agent 产生的消耗）
- Application（记录哪个应用上报的）
- User（ApiKey 所属用户）

确认以上配置是否正确？
```

### 第二步：收集额外字段需求

使用 `AskUserQuestion` 询问：

> 除了默认字段（tokensUsed、inputTokens、outputTokens、startedAt、endedAt），是否需要记录额外信息？
>
> 可选项：
> 1. `modelName` — AI 模型名称（如 gpt-4、claude-3）
> 2. `requestId` — 请求追踪 ID（用于关联外部系统日志）
> 3. `metadata` — 扩展 JSON 数据（自定义附加信息）
> 4. 不需要额外字段
> 5. 自定义字段（请描述）

---

## 代码生成规范

**⚠️ 以下规范必须严格遵守，不得违反：**

### 1. Prisma Model `TokenUsage`

在 `prisma/schema.prisma` 末尾追加：

```prisma
model TokenUsage {
  id              String       @id @default(cuid())
  agentId         String
  applicationId   String
  userId          String
  tokensUsed      Int
  inputTokens     Int?
  outputTokens    Int?
  startedAt       DateTime
  endedAt         DateTime
  modelName       String?
  requestId       String?
  metadata        Json?

  agent       Agent        @relation(fields: [agentId], references: [id], onDelete: Cascade)
  application Application  @relation(fields: [applicationId], references: [id], onDelete: Cascade)
  user        User         @relation(fields: [userId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())
  updatedAt DateTime @default(now()) @updatedAt

  @@index([agentId])
  @@index([userId])
  @@index([applicationId])
  @@index([createdAt])
  @@map("apbase_TokenUsage")
}
```

**注意事项：**
- 表名必须使用 `apbase_` 前缀
- 根据用户在第二步的选择，增删可选字段（`modelName`、`requestId`、`metadata`）
- 需要在 `Agent`、`Application`、`User` 模型中添加反向关系字段 `tokenUsages TokenUsage[]`

### 2. API 路由 `POST /api/v1/tokens/report`

**文件位置：** `app/api/v1/tokens/report/route.ts`

**认证逻辑（复用现有 ApiKey 验证模式）：**

```typescript
// 从 Authorization header 提取 ApiKey
const authHeader = request.headers.get("authorization")
if (!authHeader?.startsWith("Bearer ")) {
  return err("缺少认证信息", 401)
}
const apiKeyValue = authHeader.slice(7)

// 查询并验证 ApiKey
const apiKey = await prisma.apiKey.findUnique({
  where: { key: apiKeyValue },
  include: { application: true, user: true },
})
if (!apiKey) return err("无效的 API Key", 401)
if (apiKey.expiresAt && apiKey.expiresAt < new Date()) return err("API Key 已过期", 401)
if (apiKey.application.status !== "ACTIVE") return err("应用已被禁用", 403)
```

**请求体校验（zod schema）：**

```typescript
const reportSchema = z.object({
  agentId: z.string().min(1, "agentId 不能为空"),
  tokensUsed: z.number().int().positive("tokensUsed 必须为正整数"),
  inputTokens: z.number().int().nonnegative().optional(),
  outputTokens: z.number().int().nonnegative().optional(),
  startedAt: z.string().datetime({ message: "startedAt 必须为 ISO 日期格式" }),
  endedAt: z.string().datetime({ message: "endedAt 必须为 ISO 日期格式" }),
  modelName: z.string().optional(),
  requestId: z.string().optional(),
  metadata: z.record(z.unknown()).optional(),
})
```

**业务校验：**
- 验证 `agentId` 对应的 Agent 存在且属于该 ApiKey 所属用户
- 验证 `startedAt` 早于 `endedAt`

**统一响应格式：**
- 成功：`{ success: true, data: { id, agentId, tokensUsed, startedAt, endedAt, createdAt } }`
- 失败：`{ success: false, error: "错误描述" }`

---

## 完整代码模板

### API 路由模板

```typescript
// app/api/v1/tokens/report/route.ts
import { NextRequest, NextResponse } from "next/server"
import { prisma } from "@/lib/prisma"
import { z } from "zod"

const ok = (data: unknown) => NextResponse.json({ success: true, data })
const err = (message: string, status = 400) =>
  NextResponse.json({ success: false, error: message }, { status })

const reportSchema = z.object({
  agentId: z.string().min(1, "agentId 不能为空"),
  tokensUsed: z.number().int().positive("tokensUsed 必须为正整数"),
  inputTokens: z.number().int().nonnegative().optional(),
  outputTokens: z.number().int().nonnegative().optional(),
  startedAt: z.string().datetime({ message: "startedAt 必须为 ISO 日期格式" }),
  endedAt: z.string().datetime({ message: "endedAt 必须为 ISO 日期格式" }),
  modelName: z.string().optional(),
  requestId: z.string().optional(),
  metadata: z.record(z.unknown()).optional(),
})

export async function POST(request: NextRequest) {
  // 1. ApiKey 认证
  const authHeader = request.headers.get("authorization")
  if (!authHeader?.startsWith("Bearer ")) {
    return err("缺少认证信息", 401)
  }
  const apiKeyValue = authHeader.slice(7)

  const apiKey = await prisma.apiKey.findUnique({
    where: { key: apiKeyValue },
    include: { application: true, user: true },
  })
  if (!apiKey) return err("无效的 API Key", 401)
  if (apiKey.expiresAt && apiKey.expiresAt < new Date()) {
    return err("API Key 已过期", 401)
  }
  if (apiKey.application.status !== "ACTIVE") {
    return err("应用已被禁用", 403)
  }

  // 更新 ApiKey 最后使用时间
  await prisma.apiKey.update({
    where: { id: apiKey.id },
    data: { lastUsedAt: new Date() },
  })

  try {
    // 2. 请求体校验
    const body = await request.json()
    const parsed = reportSchema.safeParse(body)
    if (!parsed.success) {
      return err(parsed.error.errors[0].message)
    }

    const { agentId, tokensUsed, inputTokens, outputTokens, startedAt, endedAt, modelName, requestId, metadata } = parsed.data

    // 3. 业务校验：Agent 存在且属于当前用户
    const agent = await prisma.agent.findUnique({
      where: { id: agentId },
    })
    if (!agent) return err("Agent 不存在", 404)
    if (agent.userId !== apiKey.userId) return err("无权上报该 Agent 的 token 消耗", 403)

    // 4. 时间校验：startedAt 必须早于 endedAt
    const start = new Date(startedAt)
    const end = new Date(endedAt)
    if (start >= end) return err("startedAt 必须早于 endedAt")

    // 5. 写入数据库
    const tokenUsage = await prisma.tokenUsage.create({
      data: {
        agentId,
        applicationId: apiKey.applicationId,
        userId: apiKey.userId,
        tokensUsed,
        inputTokens,
        outputTokens,
        startedAt: start,
        endedAt: end,
        modelName,
        requestId,
        metadata,
      },
    })

    return ok({
      id: tokenUsage.id,
      agentId: tokenUsage.agentId,
      tokensUsed: tokenUsage.tokensUsed,
      startedAt: tokenUsage.startedAt,
      endedAt: tokenUsage.endedAt,
      createdAt: tokenUsage.createdAt,
    })
  } catch (error) {
    console.error("[tokens/report] POST error:", error)
    return err("服务器错误", 500)
  }
}
```

---

## 代码生成流程

### 步骤 1：新增 Prisma Model

在 `prisma/schema.prisma` 末尾追加 `TokenUsage` model。

在 `Agent`、`Application`、`User` 模型中添加反向关系：

```prisma
// 在 Agent model 中添加
tokenUsages TokenUsage[]

// 在 Application model 中添加
tokenUsages TokenUsage[]

// 在 User model 中添加
tokenUsages TokenUsage[]
```

完成后提示：

```bash
npx prisma db push   # 同步 schema 到数据库
npx prisma generate  # 更新 Prisma Client
```

### 步骤 2：生成 API 路由

创建 `app/api/v1/tokens/report/route.ts`，使用上方完整代码模板。

根据用户在输入收集阶段的选择，调整 zod schema 和 Prisma create data 中的可选字段。

### 步骤 3：更新 state.json

```json
{
  "version": "1.0",
  "stage": "ready",
  "feature_name": "agentpit-tokens",
  "feature_description": "Token 消耗上报接口，供外部开发者的 Agent 应用回传 token 消耗数据",
  "generated_files": [
    "prisma/schema.prisma（已更新 TokenUsage model）",
    "app/api/v1/tokens/report/route.ts"
  ]
}
```

---

## 输出结果

```
✅ AgentPit Token 上报接口已生成！

已生成/修改文件：
- prisma/schema.prisma（新增 TokenUsage model + 反向关系）
- app/api/v1/tokens/report/route.ts

接口信息：
- 路径: POST /api/v1/tokens/report
- 认证: Authorization: Bearer agp_xxx（ApiKey）
- 请求体: { agentId, tokensUsed, startedAt, endedAt, ... }

下一步：
1. npx prisma db push（同步数据库）
2. npx prisma generate（更新 Prisma Client）
3. pnpm dev 启动开发服务器
4. 使用 ApiKey 调用 POST /api/v1/tokens/report 测试

请求示例：
curl -X POST http://localhost:3000/api/v1/tokens/report \
  -H "Authorization: Bearer agp_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "agentId": "agent_id_here",
    "tokensUsed": 1500,
    "inputTokens": 1000,
    "outputTokens": 500,
    "startedAt": "2025-01-01T00:00:00.000Z",
    "endedAt": "2025-01-01T00:00:05.000Z"
  }'
```
