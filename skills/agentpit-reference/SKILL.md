---
name: agentpit-reference
description: AgentPit 项目技术架构与开发规范参考文档，供开发时快速查阅
user-invocable: true
---

# AgentPit 技术参考

本文档包含 AgentPit 项目的完整技术参考信息，供开发时快速查阅。

---

## 技术栈速查

| 类别 | 技术 | 版本 |
|------|------|------|
| 框架 | Next.js (App Router) | 15.1.0 |
| 语言 | TypeScript | Strict Mode |
| 认证 | NextAuth.js | v5 (beta) |
| 数据库 ORM | Prisma | 6.0.0 |
| 数据库 | PostgreSQL | - |
| 缓存 | Redis (ioredis) | - |
| UI 组件 | shadcn/ui | - |
| 样式 | Tailwind CSS | 4.0 |
| 表单校验 | react-hook-form + zod | - |
| 状态管理 | @tanstack/react-query | - |
| 包管理器 | pnpm | - |
| 部署 | PM2 + Nginx | - |
| 域名 | agentpit.io | - |

---

## 项目目录结构

```
agentpit/
├── app/
│   ├── (auth)/              # 认证页面（登录、注册）
│   ├── (marketing)/         # 公开营销页面（无需登录）
│   │   ├── page.tsx         # 首页
│   │   └── agents/          # Agent 浏览
│   ├── (platform)/          # 平台功能（需要登录）
│   │   ├── dashboard/       # 用户仪表盘
│   │   ├── admin/           # 管理后台（需要 ADMIN 角色）
│   │   ├── playground/      # Agent 测试场
│   │   └── settings/        # 用户设置
│   ├── api/
│   │   ├── auth/            # NextAuth 路由
│   │   ├── v1/              # 业务 API（版本化）
│   │   └── oauth/           # OAuth 服务端接口
│   └── agents/              # 公开 Agent 详情页
├── components/
│   ├── ui/                  # shadcn/ui 组件
│   ├── layout/              # 导航栏、页脚
│   └── [feature]/           # 按功能组织的业务组件
├── lib/
│   ├── auth.ts              # NextAuth v5 配置
│   ├── prisma.ts            # Prisma Client 单例
│   ├── redis.ts             # Redis Client
│   └── utils.ts             # 工具函数
└── prisma/
    └── schema.prisma        # 数据库 schema
```

---

## NextAuth v5 用法

### 获取当前用户 Session

```typescript
// Server Component / API Route / Server Action
import { auth } from "@/lib/auth"

const session = await auth()
// session.user.id    - 用户 ID
// session.user.email - 邮箱
// session.user.name  - 名称
// session.user.role  - 角色（USER / DEVELOPER / ADMIN）
```

```typescript
// Client Component
"use client"
import { useSession } from "next-auth/react"

const { data: session, status } = useSession()
// status: "loading" | "authenticated" | "unauthenticated"
```

### 路由权限保护

```typescript
// API Route 中
const session = await auth()
if (!session) {
  return NextResponse.json({ error: "请先登录" }, { status: 401 })
}

// 需要特定角色
if (session.user.role !== "ADMIN") {
  return NextResponse.json({ error: "权限不足" }, { status: 403 })
}
```

```typescript
// Server Component 页面中
import { auth } from "@/lib/auth"
import { redirect } from "next/navigation"

const session = await auth()
if (!session) redirect("/login")
if (session.user.role !== "ADMIN") redirect("/dashboard")
```

### Middleware 路由保护

```typescript
// middleware.ts 已配置以下保护：
// - /admin/* → 需要 ADMIN 角色
// - accounts.* 子域名 → OAuth 服务端
// - develop.* 子域名 → 开发者平台
```

---

## Prisma 使用规范

### Model 命名规范

**⚠️ 所有新建 Model 必须使用 `apbase_` 表名前缀：**

```prisma
model MyNewModel {
  id        String   @id @default(cuid())
  userId    String

  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())
  updatedAt DateTime @default(now()) @updatedAt

  @@index([userId])
  @@map("apbase_MyNewModel")  // ⚠️ 必须
}
```

### Prisma Client 使用

```typescript
import { prisma } from "@/lib/prisma"

// 查询示例
const agents = await prisma.agent.findMany({
  where: { status: "PUBLISHED" },
  include: { user: { select: { name: true, image: true } } },
  orderBy: { totalCalls: "desc" },
  take: 10,
  skip: 0,
})

// 分页查询
const [items, total] = await prisma.$transaction([
  prisma.agent.findMany({ where, take, skip }),
  prisma.agent.count({ where }),
])
```

### 常用 Enum 值

```typescript
// UserRole
"USER" | "DEVELOPER" | "ADMIN"

// AgentStatus
"DRAFT" | "PENDING_REVIEW" | "PUBLISHED" | "SUSPENDED" | "DELETED"

// AgentCategory
"QA" | "TRANSLATION" | "CODING" | "WRITING" | "ANALYSIS" | "CREATIVITY" | "AUTOMATION" | "OTHER"

// PricingModel
"FREE" | "PER_CALL" | "PER_TOKEN" | "SUBSCRIPTION"

// AppStatus
"ACTIVE" | "SUSPENDED" | "DELETED"
```

---

## API 路由规范

### 路径约定

```
GET    /api/v1/agents            Agent 列表（支持分页）
POST   /api/v1/agents            创建 Agent
GET    /api/v1/agents/:id        Agent 详情
PUT    /api/v1/agents/:id        更新 Agent
DELETE /api/v1/agents/:id        删除 Agent
GET    /api/v1/agents/:id/stats  Agent 统计
```

### 统一响应格式

```typescript
// 成功响应
{ "success": true, "data": { ... } }

// 分页成功响应
{ "success": true, "data": { "items": [...], "total": 100, "page": 1, "pageSize": 10 } }

// 错误响应
{ "success": false, "error": "错误描述" }
```

### 完整 API Route 模板

```typescript
import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/lib/auth"
import { prisma } from "@/lib/prisma"
import { z } from "zod"

const ok = (data: unknown) => NextResponse.json({ success: true, data })
const err = (message: string, status = 400) =>
  NextResponse.json({ success: false, error: message }, { status })

const createSchema = z.object({
  name: z.string().min(1, "名称不能为空"),
  description: z.string().optional(),
})

export async function GET(request: NextRequest) {
  const session = await auth()
  if (!session) return err("请先登录", 401)

  const { searchParams } = new URL(request.url)
  const page = parseInt(searchParams.get("page") ?? "1")
  const pageSize = parseInt(searchParams.get("pageSize") ?? "10")

  try {
    const where = { userId: session.user.id }
    const [items, total] = await prisma.$transaction([
      prisma.agent.findMany({ where, take: pageSize, skip: (page - 1) * pageSize }),
      prisma.agent.count({ where }),
    ])
    return ok({ items, total, page, pageSize })
  } catch (error) {
    console.error("[route] GET error:", error)
    return err("服务器错误", 500)
  }
}

export async function POST(request: NextRequest) {
  const session = await auth()
  if (!session) return err("请先登录", 401)

  try {
    const body = await request.json()
    const parsed = createSchema.safeParse(body)
    if (!parsed.success) return err(parsed.error.errors[0].message)

    const item = await prisma.agent.create({
      data: { ...parsed.data, userId: session.user.id },
    })
    return ok(item)
  } catch (error) {
    console.error("[route] POST error:", error)
    return err("服务器错误", 500)
  }
}
```

---

## shadcn/ui 组件速查

| 组件 | 导入路径 | 用途 |
|------|---------|------|
| Button | `@/components/ui/button` | 按钮 |
| Input | `@/components/ui/input` | 输入框 |
| Card | `@/components/ui/card` | 卡片容器 |
| Table | `@/components/ui/table` | 数据表格 |
| Badge | `@/components/ui/badge` | 标签 |
| Dialog | `@/components/ui/dialog` | 弹窗 |
| Form | `@/components/ui/form` | 表单（配合 react-hook-form） |
| Select | `@/components/ui/select` | 下拉选择 |
| Avatar | `@/components/ui/avatar` | 头像 |
| Tabs | `@/components/ui/tabs` | 标签页 |
| Skeleton | `@/components/ui/skeleton` | 加载占位 |

---

## 环境变量

```env
# 数据库
DATABASE_URL="postgresql://..."

# NextAuth
NEXTAUTH_URL="https://www.agentpit.io"
NEXTAUTH_SECRET="..."

# OAuth 提供商
GITHUB_CLIENT_ID="..."
GITHUB_CLIENT_SECRET="..."
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."

# Redis
REDIS_URL="redis://localhost:6379"

# 环境
NODE_ENV="production"
```

---

## Redis 使用

```typescript
import { redis } from "@/lib/redis"

// 缓存数据
await redis.set("key", JSON.stringify(data), "EX", 300) // 300 秒过期

// 读取缓存
const cached = await redis.get("key")
if (cached) return JSON.parse(cached)

// 删除缓存
await redis.del("key")
```

---

## 常见错误与解决

| 错误 | 原因 | 解决方案 |
|------|------|---------|
| `PrismaClientKnownRequestError P2002` | 唯一约束冲突 | 检查 unique 字段是否重复 |
| `PrismaClientKnownRequestError P2025` | 记录不存在 | 先用 findUnique 检查是否存在 |
| `auth() returns null` | 用户未登录或 Token 过期 | 返回 401 或重定向到 /login |
| `NEXT_REDIRECT` 错误 | 在 try/catch 中调用 redirect() | 将 redirect() 放在 try/catch 外面 |
| Prisma model 表不存在 | 未运行 db push | 运行 `npx prisma db push` |

---

## 开发命令速查

```bash
pnpm dev                    # 启动开发服务器
pnpm build                  # 构建生产版本
npx prisma studio           # 打开数据库可视化界面
npx prisma db push          # 同步 schema 到数据库（开发用）
npx prisma generate         # 更新 Prisma Client
npx prisma migrate dev      # 创建正式迁移（生产用）
```
