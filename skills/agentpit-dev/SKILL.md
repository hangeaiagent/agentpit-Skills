---
name: agentpit-dev
description: 基于配置和需求在 AgentPit 项目中生成代码，支持 --quick 快速模式跳过 PRD 检查
user-invocable: true
argument-hint: [--quick]
---

# AgentPit 代码生成

基于 `/agentpit-init` 的配置和 `/agentpit-prd` 的需求，在现有 AgentPit 代码库中生成完整的功能模块代码。

---

## 前置条件检查

### 1. 检查 state.json

- **不存在** → 提示：`请先运行 /agentpit-init 初始化功能配置`
- **存在** → 继续

### 2. 检查执行模式

**快速模式 (`--quick`)**：跳过 stage 检查，直接生成代码。

**标准模式**：
- `stage == "init"` → 提示：`请先运行 /agentpit-prd 定义需求，或使用 /agentpit-dev --quick 快速生成`
- `stage >= "prd"` → 继续

---

## 读取配置

从 `.agentpit/state.json` 读取所有配置，包括：

```json
{
  "feature_name": "agent-detail",
  "config": {
    "route_group": "(platform)",
    "api_prefix": "/api/v1",
    "requires_auth": true,
    "requires_role": "USER",
    "new_models": [],
    "api_routes": []
  },
  "prd": {
    "summary": "...",
    "features": [],
    "design_preference": "简约现代"
  }
}
```

---

## 代码生成规范

**⚠️ 以下规范必须严格遵守，不得违反：**

### 1. Prisma Model 规范

```prisma
model NewModel {
  id        String   @id @default(cuid())
  userId    String
  // 其他字段...

  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  createdAt DateTime @default(now())
  updatedAt DateTime @default(now()) @updatedAt

  @@index([userId])
  @@map("apbase_NewModel")  // ⚠️ 必须加 apbase_ 前缀
}
```

### 2. NextAuth v5 用法

```typescript
// ✅ 正确：Server Component 或 API Route 中获取 session
import { auth } from "@/lib/auth"

const session = await auth()
if (!session) {
  return NextResponse.json({ error: "请先登录" }, { status: 401 })
}
const userId = session.user.id

// ❌ 错误：不要使用 getServerSession 或 next-auth/react 中的 useSession 在 Server Component 中
```

### 3. API 路由规范

```typescript
// app/api/v1/[feature]/route.ts
import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/lib/auth"
import { prisma } from "@/lib/prisma"
import { z } from "zod"

// 统一响应格式
const ok = (data: unknown) => NextResponse.json({ success: true, data })
const err = (message: string, status = 400) =>
  NextResponse.json({ success: false, error: message }, { status })

export async function GET(request: NextRequest) {
  const session = await auth()
  if (!session) return err("请先登录", 401)

  try {
    // 业务逻辑...
    return ok(data)
  } catch (error) {
    console.error("[feature] GET error:", error)
    return err("服务器错误", 500)
  }
}
```

### 4. 页面路由结构

```
app/
├── (platform)/            # 需要登录的功能
│   └── dashboard/
│       └── [feature]/
│           └── page.tsx   # Server Component（默认）
├── (marketing)/           # 公开页面
│   └── [feature]/
│       └── page.tsx
└── api/
    └── v1/
        └── [feature]/
            └── route.ts
```

### 5. 组件规范

```typescript
// Server Component（默认，无需标注）
export default async function FeaturePage() {
  const session = await auth()
  // 直接查询数据库
  const data = await prisma.agent.findMany({ ... })
  return <div>...</div>
}

// Client Component（需要交互时才使用）
"use client"
export function InteractiveComponent() {
  const [state, setState] = useState(...)
  return <div>...</div>
}
```

### 6. UI 规范

- 使用 shadcn/ui 组件库：`@/components/ui/button`、`@/components/ui/card` 等
- Tailwind CSS 4 样式
- 中文界面：所有用户可见文字使用中文
- 亮色主题：不使用暗色主题

---

## 代码生成流程

### 1. 新增 Prisma Model（如需要）

在 `prisma/schema.prisma` 末尾追加新 model，然后提示：

```bash
npx prisma db push   # 同步 schema 到数据库
npx prisma generate  # 更新 Prisma Client
```

### 2. 生成 API 路由

根据 `state.json` 中的 `api_routes` 列表生成：

**文件位置**：`app/api/v1/[feature]/route.ts`（或带参数的 `[id]/route.ts`）

**必须包含**：
- Session 验证（非公开接口）
- Zod 输入校验
- 统一响应格式 `{ success: true, data: {...} }` 或 `{ success: false, error: "..." }`
- try/catch 错误处理

### 3. 生成页面

根据 `config.route_group` 确定路径：

| 路由组 | 文件路径 |
|--------|---------|
| `(platform)` | `app/(platform)/dashboard/[feature]/page.tsx` |
| `(marketing)` | `app/(marketing)/[feature]/page.tsx` |
| `(platform)/admin` | `app/(platform)/admin/[feature]/page.tsx` |

**页面文件必须包含**：
- 权限校验（`await auth()` + 重定向）
- Loading 状态（配套 `loading.tsx`）
- 错误处理（配套 `error.tsx`）

### 4. 生成组件

根据 PRD 需求生成对应的 UI 组件，放置于 `components/[feature]/`：

- 列表组件：使用 shadcn/ui `Table` 或卡片网格
- 详情组件：使用 shadcn/ui `Card`
- 表单组件：使用 `react-hook-form` + `zod` + shadcn/ui `Form`

### 5. 更新 state.json

```json
{
  "stage": "ready",
  "generated_files": [
    "prisma/schema.prisma（已更新）",
    "app/api/v1/[feature]/route.ts",
    "app/(platform)/dashboard/[feature]/page.tsx",
    "components/[feature]/FeatureList.tsx"
  ]
}
```

---

## 代码模板

### API 路由模板（带 ID 参数）

```typescript
// app/api/v1/agents/[id]/route.ts
import { NextRequest, NextResponse } from "next/server"
import { auth } from "@/lib/auth"
import { prisma } from "@/lib/prisma"

const ok = (data: unknown) => NextResponse.json({ success: true, data })
const err = (message: string, status = 400) =>
  NextResponse.json({ success: false, error: message }, { status })

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await auth()
  if (!session) return err("请先登录", 401)

  const { id } = await params

  try {
    const agent = await prisma.agent.findUnique({
      where: { id },
      include: { user: { select: { name: true, image: true } } },
    })

    if (!agent) return err("Agent 不存在", 404)

    return ok(agent)
  } catch (error) {
    console.error("[agents/:id] GET error:", error)
    return err("服务器错误", 500)
  }
}
```

### 页面模板（Server Component）

```typescript
// app/(platform)/dashboard/[feature]/page.tsx
import { auth } from "@/lib/auth"
import { redirect } from "next/navigation"
import { prisma } from "@/lib/prisma"

export default async function FeaturePage() {
  const session = await auth()
  if (!session) redirect("/login")

  const data = await prisma.agent.findMany({
    where: { userId: session.user.id },
    orderBy: { createdAt: "desc" },
  })

  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-2xl font-bold mb-6">功能标题</h1>
      {/* 组件内容 */}
    </div>
  )
}
```

---

## 输出结果

```
✅ AgentPit 功能代码已生成！

已生成文件：
- prisma/schema.prisma（已更新，需运行 npx prisma db push）
- app/api/v1/[feature]/route.ts
- app/(platform)/dashboard/[feature]/page.tsx
- components/[feature]/FeatureCard.tsx

下一步：
1. npx prisma db push（如有新增 model）
2. pnpm dev
3. 访问 http://localhost:3000/dashboard/[feature] 验证
```
