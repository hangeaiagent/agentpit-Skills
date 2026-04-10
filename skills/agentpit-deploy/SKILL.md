---
name: agentpit-deploy
description: 重构 AgentPit 智能体导入向导的"集成部署"步骤 — 在已克隆到目标服务器的项目里注入 SSO 自动登录、用户下拉菜单、One API 网关替换、Token 消费上报，然后构建并部署到子域名 + 自动 SSL
user-invocable: true
---

# AgentPit 集成开发部署（重构 deploy 路由）

> **本 skill 在 AgentPit 主项目内执行。** 它**重构** `app/api/v1/admin/agents/[id]/deploy/route.ts`，把原来的"裸部署"扩展为"代码包装 + 部署 + 验证"七阶段流程。
>
> 目标：让被部署的子项目变成一个真正的 "AgentPit 子应用"（用主站账号自动登录、统一走 One API、消费回写到主站）。

**适用前提：** 当前工作目录是 AgentPit 主项目（`D:\vspython\agentpit` 或等价路径），且 `Agent` 表里某条记录已经走完导入向导前 4 步（`importStep >= 4`）。

**工具使用：** `Read` / `Edit` / `Write` / `Grep` 用于编辑 AgentPit 主项目代码；远程注入与部署通过 `Bash`（在远程通过 SSH 执行 base64-编码后的脚本）。

---

## 现状摸底（必读，避免重复造轮子）

进入实现前先确认这些**已存在**的事实，**不要试图新建/绕开**：

### 已存在的 Prisma 字段（`prisma/schema.prisma`）

`Agent` model 已经包含：

```prisma
sourceGithubUrl String? @db.Text   // 原始 GitHub 地址
clonedGithubUrl String? @db.Text   // 我们 fork 后的地址
serverRepoPath  String? @db.Text   // 服务器上的代码目录
serverIp        String?
serverUser      String?
serverPassword  String?            // 明文，部署时直接用
subdomain       String? @unique    // 子域名前缀
importStep      Int     @default(0) // 0未导入 1已克隆 2服务器配置 3子域名 4注册 5已部署
applicationId   String?            // 关联 Application（含 clientId/clientSecret）
```

`Application` model 已包含 `clientId`、`clientSecret`、`callbackUrls`、`allowedOrigins`，**这就是子应用的 OAuth 凭据**。

### 已存在的 API 路由

| 路径 | 用途 | 何时引用 |
|------|------|----------|
| `POST /api/v1/admin/agents/[id]/deploy` | **本 skill 要重构的文件** | — |
| `POST /api/v1/admin/agents/[id]/register` | 第 4 步注册时**已经把 callbackUrls 写成 `${webUrl}/api/auth/agentpit/callback`** | SSO 回调路径必须用这个 |
| `GET  /api/oauth/authorize` | 已支持已登录用户**静默授权**直接回跳 | SSO 入口指向它 |
| `POST /api/oauth/token` | 标准 OAuth2 token 交换 | 注入的回调端点用它 |
| `GET  /api/oauth/userinfo` | 拿当前用户信息 | 注入的回调端点用它 |
| `POST /api/v1/partner/report-usage` | **Token 上报端点已存在** | 注入的 token 上报代码指向它 |

> ⚠️ doc/20260410-按skill重构部署逻辑开发方案.md 第 234 行说"需要确认 token 上报端点是否已实现" —— **它已经实现了**，就是 `/api/v1/partner/report-usage`。**不要新建 `/api/v1/tokens/report`。**

### 已存在的部署脚本

`app/api/v1/admin/agents/[id]/deploy/route.ts` 里的 `buildDeployScript()` 已经包含 7 个步骤（释放 443 / 装环境 / 克隆代码 / 装依赖 / 构建 / PM2 启动 / Nginx + certbot）。**这套脚本要保留**，本 skill 在它前面追加新阶段，并适度修改"装依赖"和"构建"部分让它能用 `.env`。

---

## 数据库变更（最小补丁）

只新增 3 个字段，不要重命名已有字段：

```prisma
model Agent {
  // ... 已有字段保持不变 ...
  deployStage String?            // pending|stack|sso|menu|oneapi|tokens|build|verify|done|failed
  deployLog   String?  @db.Text  // 最后一次完整日志，截断到 50KB
  deployedAt  DateTime?
}
```

执行：
```bash
npx prisma db push
npx prisma generate
```

---

## 目录布局（在 AgentPit 主项目里新建）

```
lib/agentpit-deploy/
├── templates/                          # 注入到子项目的代码模板
│   ├── nextjs/
│   │   ├── ssoCallback.route.ts.tpl    # GET /api/auth/agentpit/callback
│   │   ├── ssoEntry.route.ts.tpl       # GET /api/auth/agentpit/sso
│   │   ├── ssoCallback.page.tsx.tpl    # /auth/sso/callback 前端页
│   │   ├── userMenu.tsx.tpl            # 顶栏下拉菜单
│   │   └── tokenReporter.ts.tpl        # POST /api/v1/partner/report-usage 客户端
│   ├── react-vite/                     # 纯 SPA 用 — 把 callback 放后端 BFF
│   │   ├── ssoHelper.ts.tpl
│   │   ├── SsoCallbackPage.tsx.tpl
│   │   ├── UserMenu.tsx.tpl
│   │   └── tokenReporter.ts.tpl
│   ├── python-fastapi/
│   │   ├── sso_router.py.tpl
│   │   ├── token_reporter.py.tpl
│   │   └── user_menu.html.tpl
│   └── README.md                       # 模板使用约定
├── stack-detector.ts                   # 远程探测 package.json/requirements.txt
├── sso-injector.ts
├── menu-injector.ts
├── api-key-replacer.ts
├── token-reporter-injector.ts
├── remote-fs.ts                        # SSH base64 写文件 / 读文件 / sed 工具
├── deploy-orchestrator.ts              # 7 阶段总编排
└── env-builder.ts                      # 拼装注入到远程 .env 的内容
```

> 这是 doc/20260410 已经定下来的结构，**直接采用**，不要再问。

---

## 重构后的 deploy 路由总流程

完整替换 `app/api/v1/admin/agents/[id]/deploy/route.ts` 的 `POST` 方法。请求体新增 `mode` 参数：

```typescript
type DeployBody = {
  appPort?: number     // 默认 3000
  mode?: "first" | "redeploy"  // 默认 "first"
}
```

执行流程：

```
[阶段 0] 读 Agent + Application，校验 importStep >= 4，准备远程 SSH 上下文
         ↓ 写 Agent.deployStage = "pending"
[阶段 1] 技术栈检测  → deployStage = "stack"
[阶段 2] SSO 自动登录注入  → deployStage = "sso"
[阶段 3] 用户下拉菜单注入  → deployStage = "menu"
[阶段 4] 替换 LLM API Key → One API  → deployStage = "oneapi"
[阶段 5] Token 上报注入  → deployStage = "tokens"
[阶段 6] 服务器构建 + 启动 + Nginx + SSL  → deployStage = "build"
[阶段 7] 端到端验证  → deployStage = "verify"
         ↓
         deployStage = "done"
         importStep = 5
         deployedAt = now()
```

任意阶段失败：
- `deployStage = "failed"`
- `deployLog` 写入完整日志（截断 50KB）
- 返回 500 + JSON `{ error, stage, logs }`
- 已经成功的阶段**不回滚**（保留服务器上的修改）

整个 POST 用 **完整日志返回**，**不上 SSE**（doc 作者把它列为后续优化，先做最小可用版本）。

---

## 阶段细节

### 阶段 0：上下文准备

```typescript
const agent = await prisma.agent.findUnique({
  where: { id },
  include: {
    application: {
      select: { clientId: true, clientSecret: true, callbackUrls: true },
    },
  },
})
if (!agent || !agent.serverIp || !agent.subdomain || !agent.serverPassword) {
  return NextResponse.json({ error: "请先完成前 4 步" }, { status: 400 })
}
if (!agent.application) {
  return NextResponse.json({ error: "智能体未注册 OAuth 应用" }, { status: 400 })
}

const ctx: DeployContext = {
  agentId:       agent.id,
  domain:        `${agent.subdomain}.agentpit.io`,
  ip:            agent.serverIp,
  user:          agent.serverUser || "a1",
  password:      agent.serverPassword,
  repoDir:       agent.serverRepoPath || `/home/${agent.serverUser || "a1"}/${agent.subdomain}`,
  clonedRepo:    agent.clonedGithubUrl || agent.sourceGithubUrl || "",
  clientId:      agent.application.clientId,
  clientSecret:  agent.application.clientSecret,
  appPort:       body.appPort || 3000,
  mode:          body.mode || "first",
}

await prisma.agent.update({ where: { id }, data: { deployStage: "pending", deployLog: null } })
```

`mode === "redeploy"` 时所有注入器要先删除带 `// AGENTPIT-INJECTED v1` 标记的旧文件，再重新生成。

### 阶段 1：技术栈检测

`lib/agentpit-deploy/stack-detector.ts`：通过 SSH 远程读取项目根的几个标志文件，返回：

```typescript
type Stack = {
  frontend: "nextjs" | "react-vite" | "vue" | "none"
  backend:  "nextjs" | "node-express" | "fastapi" | "flask" | "django" | "spring" | "none"
  pkgManager: "pnpm" | "npm" | "yarn" | "pip" | "mvn"
  hasDocker: boolean
  envFiles: string[]    // 找到的 .env / .env.local / .env.example 路径
}
```

检测规则：
- 远端 `cat package.json` 解析 `dependencies`：有 `next` → nextjs；有 `react-router-dom` → react-vite
- `cat requirements.txt` 含 `fastapi` → fastapi；含 `flask` → flask；含 `Django` → django
- `find . -name pom.xml -maxdepth 2` 有结果 → spring
- `ls Dockerfile docker-compose.yml` 任一存在 → hasDocker = true
- `find . -maxdepth 3 -name '.env*'` 收集 envFiles

把结果写到远端 `<repoDir>/.agentpit/state.json`：

```json
{
  "stack": { ... },
  "deployedBy": "agentpit-deploy@1.0",
  "deployedAt": "2026-04-10T..."
}
```

如果 `frontend === "none"` 且 `backend === "none"` → 报错 `unknown stack`，进入 failed。

### 阶段 2：SSO 自动单点登录注入

📖 上下文规范：`d:\vspython\agentpit-Skills\skills\agentpit-sso\SKILL.md`

> 📌 **路径强约束：** 因为 AgentPit 的 register 路由把 OAuth 回调地址硬编码成 `${webUrl}/api/auth/agentpit/callback`，所以注入到子项目里的回调路径**必须**是 `/api/auth/agentpit/callback`，不要改成别的。

#### 2.1 Next.js 子项目模板

注入文件（每个文件第一行写 `// AGENTPIT-INJECTED v1` 用于幂等清理）：

| 文件 | 作用 |
|------|------|
| `app/api/auth/agentpit/sso/route.ts` | SSO 入口，重定向到 `https://app.agentpit.io/api/oauth/authorize` |
| `app/api/auth/agentpit/callback/route.ts` | 收 code → 调 `/api/oauth/token` 换 access_token → 调 `/api/oauth/userinfo` 拿用户 → 写 cookie/JWT → 跳回 `returnUrl` |
| `app/auth/sso/callback/page.tsx` | 仅在前后端分离场景使用，从 hash 取 token 写 localStorage |
| `lib/agentpit-sso.ts` | `shouldAutoSso()` / `markSsoAttempted()` / `clearSsoAttempted()` 三个 helper |

授权页 URL 模板（注意是 `/api/oauth/authorize` 不是 `/oauth/authorize`）：

```
https://app.agentpit.io/api/oauth/authorize
  ?client_id={AGENTPIT_CLIENT_ID}
  &redirect_uri={AGENTPIT_REDIRECT_URI}
  &response_type=code
  &scope=openid+profile+email
  &state=sso:{returnUrl}
```

#### 2.2 React + Vite 子项目模板

由于 SPA 没有后端，回调端点必须由子项目自己的 BFF（Express/FastAPI）实现，路径仍然是 `/api/auth/agentpit/callback`。前端只放 `SsoCallbackPage` 处理 hash。

#### 2.3 Python FastAPI 子项目模板

`sso_router.py.tpl` 注册到主 app 上：

```python
from fastapi import APIRouter, Request, Response
import httpx, os

router = APIRouter(prefix="/api/auth/agentpit", tags=["agentpit-sso"])

@router.get("/sso")
async def sso_entry(returnUrl: str = "/"):
    # 302 to AGENTPIT_AUTHORIZE_URL with state=sso:{returnUrl}
    ...

@router.get("/callback")
async def sso_callback(code: str, state: str = "", response: Response = ...):
    # exchange code -> token -> userinfo -> set cookie -> redirect
    ...
```

#### 2.4 注入要写入的环境变量

通过 `env-builder.ts` 拼装一段，**追加**到 `<repoDir>/.env`（已有的同名 key 用 `sed -i '/^KEY=/d'` 先删后写）：

```env
# === AGENTPIT-INJECTED v1: SSO ===
AGENTPIT_AUTHORIZE_URL=https://app.agentpit.io/api/oauth/authorize
AGENTPIT_TOKEN_URL=https://app.agentpit.io/api/oauth/token
AGENTPIT_USERINFO_URL=https://app.agentpit.io/api/oauth/userinfo
AGENTPIT_CLIENT_ID={Application.clientId}
AGENTPIT_CLIENT_SECRET={Application.clientSecret}
AGENTPIT_REDIRECT_URI=https://{subdomain}.agentpit.io/api/auth/agentpit/callback
```

#### 2.5 不修改用户业务代码

- 只**新增**文件
- 路由注册：Next.js 自动发现，不需要改 `app.ts`
- React Vite 例外：在 `App.tsx` / `main.tsx` 里要插入路由，使用带 `// AGENTPIT-INJECTED v1` 的标记块，重新部署时按标记替换

### 阶段 3：用户下拉菜单注入

注入一个独立组件文件 + 一段挂载代码。组件外观：

```
[头像] {邮箱}
─────────────
📒 历史分析  → https://app.agentpit.io/dashboard/usage
💰 消费记录  → https://app.agentpit.io/dashboard/billing
✉️  问题反馈  → https://app.agentpit.io/feedback
↩️  退出登录  → 调 logout()
```

数据源：从 SSO 阶段写入 cookie/localStorage 的 `agentpit_user`。

挂载策略：
- **Next.js**：在 `app/layout.tsx` 顶部插入 `<AgentpitUserMenu />`，用 `<!-- AGENTPIT-INJECTED v1 START -->`...`<!-- END -->` 标记包裹
- **React Vite**：在 `src/App.tsx` 根组件 return 的最外层 `<div>` 第一行插入
- **FastAPI + Jinja**：注入一个 `templates/_agentpit_menu.html` partial，并在 base 模板顶部 `{% include %}`
- **找不到挂载点**：跳过本阶段并记录到日志，**不报错**

### 阶段 4：替换 LLM API Key 为 One API 网关

📖 请求/响应格式参考：`d:\vspython\agentpit-Skills\oneapi谷歌模型图片问题0323.md`

#### 4.1 扫描

`lib/agentpit-deploy/api-key-replacer.ts` 通过 SSH 在远端项目执行：

```bash
grep -rEn --include='*.env*' --include='*.py' --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' --include='*.yaml' --include='*.yml' --include='*.json' \
  -e 'OPENAI_API_KEY|OPENAI_BASE_URL|OPENAI_API_BASE' \
  -e 'GOOGLE_API_KEY|GEMINI_API_KEY|GENERATIVE_AI_KEY' \
  -e 'ANTHROPIC_API_KEY|ANTHROPIC_BASE_URL|CLAUDE_API_KEY' \
  -e 'DEEPSEEK_API_KEY|MOONSHOT_API_KEY|QWEN_API_KEY' \
  -e 'api\.openai\.com/v1' \
  -e 'generativelanguage\.googleapis\.com' \
  -e 'api\.anthropic\.com' \
  .
```

把命中清单收集到日志。

#### 4.2 替换原则（**安全优先，宁可不改也不要改坏**）

- **`.env*` 文件**：直接替换 key 的值为占位符 `__USE_ONE_API__`，并在文件末尾追加：

  ```env
  # === AGENTPIT-INJECTED v1: One API ===
  ONE_API_BASE_URL=http://104.197.139.51:3000/v1
  ONE_API_KEY=sk-iLikH6doUskMY1Ua2d2aAaFbF71949E4872cCb60A735B3Bd
  ONE_API_GEMINI_MODEL=gemini-3-flash-preview
  ONE_API_GEMINI_VISION_MODEL=gemini-3-flash-preview

  # 兼容老代码：把这些环境变量同时绑到 ONE_API
  OPENAI_API_KEY=${ONE_API_KEY}
  OPENAI_BASE_URL=${ONE_API_BASE_URL}
  ANTHROPIC_API_KEY=${ONE_API_KEY}
  ANTHROPIC_BASE_URL=${ONE_API_BASE_URL}
  GOOGLE_API_KEY=${ONE_API_KEY}
  GEMINI_API_KEY=${ONE_API_KEY}
  ```

  **关键设计：** 不修改业务代码里的 `process.env.OPENAI_API_KEY` 等引用 — 通过 .env 把它们重新绑到 ONE_API。`OPENAI_BASE_URL` 已经是 OpenAI 官方 SDK 支持的覆盖项，绝大多数 SDK 会直接生效。

- **YAML / JSON 配置**：仅当能识别到 `api_key:` / `apiKey:` / `base_url:` 字段时替换值，不动结构
- **源代码（.py/.ts/.js）**：**默认不动**。只在硬编码了 `https://api.openai.com/v1` 这种字面 URL 时，用 sed 替换为 `http://104.197.139.51:3000/v1`，其它一律跳过

#### 4.3 secret 不入 git

- 只写到远端 `<repoDir>/.env`，`chmod 600`，所有者改为 `serverUser`
- **不**改 `.env.example`，**不**触发 git 提交
- 部署前先 `cp .env .env.bak.$(date +%s)`

### 阶段 5：Token 消费上报注入

📖 服务端规范：`d:\vspython\agentpit-Skills\skills\agentpit-tokens\SKILL.md`（**仅供参考语义**，agentpit-tokens 描述的"新建表 + 新建端点"在 AgentPit 已经用 `UsageLog` + `/api/v1/partner/report-usage` 实现了，**不要重新建**）

#### 5.1 注入工具文件

| Stack | 文件 | 函数签名 |
|-------|------|---------|
| Next.js / Node | `lib/agentpitTokenReporter.ts` | `reportTokenUsage(params)` |
| Python | `agentpit_token_reporter.py` | `def report_token_usage(params): ...` |

调用目标（**用 partner 端点，不是 tokens 端点**）：

```
POST https://app.agentpit.io/api/v1/partner/report-usage
Content-Type: application/json

{
  "client_id":      process.env.AGENTPIT_CLIENT_ID,
  "client_secret":  process.env.AGENTPIT_CLIENT_SECRET,
  "access_token":   <SSO 阶段拿到的 user JWT，可选>,
  "agent_id":       process.env.AGENTPIT_AGENT_ID,
  "input_tokens":   <number>,
  "output_tokens":  <number>,
  "model_name":     <string>,
  "request_path":   "/api/<子项目接口>",
  "response_time_ms": <number>,
  "response_status": 200
}
```

> ⚠️ 字段名是 **snake_case** (`input_tokens` / `client_id`)，因为这是现有 partner 端点的契约 — 看 `app/api/v1/partner/report-usage/route.ts` 第 25-36 行确认。

#### 5.2 注入新环境变量到远端 .env

```env
# === AGENTPIT-INJECTED v1: Token Report ===
AGENTPIT_AGENT_ID={Agent.id}
AGENTPIT_REPORT_USAGE_URL=https://app.agentpit.io/api/v1/partner/report-usage
```

`AGENTPIT_CLIENT_ID` / `AGENTPIT_CLIENT_SECRET` 已在 SSO 阶段写入。

#### 5.3 调用点注入

`token-reporter-injector.ts` 用 `grep -rn` 在子项目里查 LLM 调用入口，命中后**只在文件顶部**插入 `import` 语句和提示注释，**不自动改 LLM 调用代码**：

```typescript
// AGENTPIT-INJECTED v1: 已生成 lib/agentpitTokenReporter.ts
// 请在每次 LLM 调用结束后手动调用 reportTokenUsage(...)，
// 详见 .agentpit/INTEGRATION_NOTES.md
import { reportTokenUsage } from '@/lib/agentpitTokenReporter'
```

同时生成一份 `<repoDir>/.agentpit/INTEGRATION_NOTES.md`，列出扫描到的 LLM 调用文件清单 + 推荐插入位置。

> **为什么不强行自动注入？** AST 改写很容易把业务代码改坏。token 上报失败不影响功能，所以采用"工具就绪 + 文档引导"是更安全的折中。skill 的现状摸底约束 4 也写了"不修改用户业务代码"。

#### 5.4 上报必须 fire-and-forget

模板里的 `reportTokenUsage` 用 `try/catch + 1s 超时`，失败只打日志，**不能 await 阻塞业务请求**。

### 阶段 6：服务器构建 + 启动 + Nginx + SSL

直接复用 `route.ts` 现有的 `buildDeployScript()` 7 步逻辑，但要做两处修改：

1. **写入 .env 之后再构建**
   在 [3/7] 安装依赖 之前，从 Node 端把前面阶段拼装好的 `.env` 内容用 base64 写到 `<repoDir>/.env`，并 `chmod 600`：

   ```bash
   echo '<base64-of-env>' | base64 -d > "$REPO_DIR/.env"
   chmod 600 "$REPO_DIR/.env"
   ```

2. **重启 PM2 时 `--update-env`**
   ```bash
   pm2 delete "${domain}" 2>/dev/null || true
   pm2 start npm --name "${domain}" --update-env -- start
   ```
   保证新写入的 `.env` 生效。

其它（443 端口释放、Nginx 模板、certbot）保持不变。

### 阶段 7：端到端验证

按顺序执行，**任意一项失败即标记 deployStage = "verify_failed"**（仍然算部署成功，只是验证未通过）：

1. **HTTPS 200**
   ```bash
   curl -sI -o /dev/null -w "%{http_code}" https://${domain}
   ```
2. **SSO 入口 302**
   ```bash
   curl -sI -o /dev/null -w "%{http_code} %{redirect_url}" \
     "https://${domain}/api/auth/agentpit/sso?returnUrl=/"
   # 期望: 302 ... app.agentpit.io/api/oauth/authorize?...
   ```
3. **One API 联通**（在远程主机执行）
   ```bash
   curl -s http://104.197.139.51:3000/v1/models \
     -H "Authorization: Bearer sk-iLikH6doUskMY1Ua2d2aAaFbF71949E4872cCb60A735B3Bd" \
     | head -c 200
   ```
4. **Token 上报联通**（用 client_id/secret 发一条 dry-run 上报）
   ```bash
   curl -s -X POST https://app.agentpit.io/api/v1/partner/report-usage \
     -H 'Content-Type: application/json' \
     -d '{"client_id":"...","client_secret":"...","agent_id":"...","input_tokens":0,"output_tokens":0}'
   ```
   AgentPit 主库 `apbase_UsageLog` 表应有新记录。验证完后**必须**把这条测试记录删掉（在 deploy/route.ts 里直接 `prisma.usageLog.delete`）。

每一步的 stdout 收集到 `verify` 段日志一起返回。

### 阶段最终：写 DB

```typescript
await prisma.agent.update({
  where: { id },
  data: {
    deployStage: "done",
    deployLog:   logs.slice(0, 50_000),
    deployedAt:  new Date(),
    importStep:  5,
  },
})

return NextResponse.json({
  data: {
    status: "success",
    httpsUrl: `https://${ctx.domain}`,
    stage: "done",
    logs,
  },
})
```

---

## 前端改动（`app/(platform)/dashboard/agents/import-github/page.tsx`）

只改第 5 步 `Step 5: Deploy` 这一段，其它步骤保持不变。

### 1. 部署前提示更新

把现有那段"部署将执行以下操作"改为：

```
部署将执行以下操作：
- 释放 443 端口（如被 sshd 占用）
- 远程检测项目技术栈
- 注入 SSO 自动登录（用 AgentPit 账号）
- 注入用户下拉菜单（历史 / 账单 / 反馈 / 退出）
- 替换 LLM API Key 为 One API 网关
- 注入 Token 消费上报工具
- 安装依赖、构建、PM2 启动
- 配置 Nginx + Let's Encrypt SSL
- 端到端验证
```

### 2. "重新部署"按钮

部署完成态下增加：

```tsx
<Button variant="outline" onClick={() => handleDeploy({ mode: "redeploy" })}>
  <RefreshCw className="mr-2 h-4 w-4" /> 重新部署
</Button>
```

点击弹确认对话框：

> 重新部署会覆盖远端服务器上之前注入的所有 SSO/菜单/API Key/Token 上报代码，并强制重新执行所有 7 个阶段。确定继续吗？

`handleDeploy` 增加 `mode` 参数透传给后端。

### 3. 历史列表的"重新部署"

`historyList.map(...)` 那里，对 `item.importStep >= 5` 的行，操作列额外渲染一个图标按钮：

```tsx
{item.importStep >= 5 && (
  <Button size="icon" variant="ghost" onClick={() => redeploy(item.id)}>
    <RefreshCw className="h-4 w-4" />
  </Button>
)}
```

`redeploy(id)` = 跳到向导第 5 步并立即触发 `handleDeploy({ mode: "redeploy" })`。

### 4. 部署日志可视化

部署中显示阶段进度条（用前端假进度即可，因为后端是同步返回）：

```
⏳ 正在部署 ...
   [0/7] 释放 443 端口
   [1/7] 技术栈检测
   [2/7] SSO 注入
   [3/7] 菜单注入
   [4/7] One API 替换
   [5/7] Token 上报
   [6/7] 构建启动
   [7/7] 端到端验证
```

部署完成后展开 `<details>查看完整日志</details>`，内容来自 `deployResult.logs`。

---

## 智能体编辑页"重新部署"

`app/(platform)/dashboard/agents/[id]/edit/page.tsx`（如果存在）：在保存按钮右侧加入：

```tsx
{agent.serverIp && agent.subdomain && (
  <Button variant="outline" onClick={redeploy}>
    <RefreshCw className="mr-2 h-4 w-4" /> 重新部署
  </Button>
)}
```

---

## 关键技术约束（之前踩过的坑）

### 1. SSH heredoc 转义

所有需要写到远端的文件内容**必须**用 base64 编码后传输：

```typescript
const b64 = Buffer.from(fileContent).toString("base64")
const cmd = `echo '${b64}' | base64 -d > '${remotePath}'`
```

不要用 `cat << EOF`，会被 `$`、反引号、`\` 转义弄死。

### 2. 注入幂等性（重新部署前提）

每个注入文件的第一行/第一段必须包含：

```
// AGENTPIT-INJECTED v1
```

或其它语言的等价注释。重新部署时 `find <repoDir> -type f -exec grep -l "AGENTPIT-INJECTED" {} \;` 列出来 → 全部删掉 → 重新生成。

### 3. 不修改用户业务代码

允许的修改：
- 新增文件
- 修改 `.env*`
- 在 `app/layout.tsx` / `App.tsx` / 主路由文件用 `// AGENTPIT-INJECTED v1 START` 包裹的代码块（按标记替换）

**不允许**的修改：
- 改 `package.json` 的 `dependencies`（项目作者可能锁版本）
- 改 LLM 调用代码（参数化太脆）
- 改用户的路由、控制器、视图

### 4. .env 写入顺序

`.env` 文件按顺序拼接：
1. 原文件内容（如果存在）
2. SSO 段
3. One API 段
4. Token 上报段

每段都用 `# === AGENTPIT-INJECTED v1: <name> ===` 开头。重新部署时按这个标记定位段落整段替换。

### 5. 子项目装依赖时排除 .env

**不要**在 PM2 启动前 `npm ci` 把 `.env` 删了。`.env` 必须最后一步写入并且 `chmod 600`。

---

## 错误处理矩阵

| 阶段 | 失败时 deployStage | 是否中断 | 备注 |
|------|-------------------|---------|------|
| 0 上下文准备 | `failed` | 中断 | 缺字段/找不到 Application |
| 1 技术栈检测 | `failed` | 中断 | 完全检测不到任何已知栈 |
| 2 SSO 注入 | `failed` | 中断 | 缺 callback 路径写权限 |
| 3 菜单注入 | `done` | 不中断 | 找不到挂载点 → 跳过并记日志 |
| 4 One API 替换 | `done` | 不中断 | 扫描出 0 个 LLM key → 跳过 |
| 5 Token 上报 | `done` | 不中断 | 找不到 LLM 调用点 → 只写工具文件 |
| 6 构建部署 | `failed` | 中断 | 构建/Nginx 出错 |
| 7 端到端验证 | `verify_failed` | 不中断 | 标 verify_failed 但 importStep 仍设 5 |

中断时返回 HTTP 500 + `{ error, stage, logs }`，前端高亮失败阶段。

---

## 实施任务清单（按顺序）

| # | 任务 | 文件 |
|---|------|------|
| 1 | Prisma 增加 `deployStage` / `deployLog` / `deployedAt`，`db push` | `prisma/schema.prisma` |
| 2 | 创建模板目录与各栈模板（先做 nextjs + react-vite + python-fastapi 三套） | `lib/agentpit-deploy/templates/**` |
| 3 | 实现 `remote-fs.ts`（base64 写文件 + 远端 grep + sed） | `lib/agentpit-deploy/remote-fs.ts` |
| 4 | 实现 `stack-detector.ts` | `lib/agentpit-deploy/stack-detector.ts` |
| 5 | 实现 `sso-injector.ts` / `menu-injector.ts` / `api-key-replacer.ts` / `token-reporter-injector.ts` | `lib/agentpit-deploy/*-injector.ts` |
| 6 | 实现 `env-builder.ts` | `lib/agentpit-deploy/env-builder.ts` |
| 7 | 实现 `deploy-orchestrator.ts`（7 阶段调度） | `lib/agentpit-deploy/deploy-orchestrator.ts` |
| 8 | 重写 `deploy/route.ts`：调用 orchestrator + 支持 `mode` 参数 + 返回 stage 日志 | `app/api/v1/admin/agents/[id]/deploy/route.ts` |
| 9 | `import-github/page.tsx` step 5 改造（提示文案、重新部署按钮、阶段进度） | `app/(platform)/dashboard/agents/import-github/page.tsx` |
| 10 | 历史列表行加"重新部署"图标按钮 | 同上 |
| 11 | 智能体编辑页加"重新部署"按钮（如存在该页） | `app/(platform)/dashboard/agents/[id]/edit/page.tsx` |
| 12 | 用 stock.agentpit.io 这条记录跑一次 `mode: "redeploy"` 验证 | — |

---

## 输出结果

```
🎉 集成开发部署完成

智能体: <name>
访问:   https://<subdomain>.agentpit.io
阶段:   done
HTTPS:  ✅
SSO:    ✅ 已注入 (callback: /api/auth/agentpit/callback)
菜单:   ✅ 已注入
One API:  ✅ 替换 N 处
Token 上报: ✅ 工具已就绪 (调用点 N 个，详见 .agentpit/INTEGRATION_NOTES.md)
验证:   ✅ HTTPS 200 / SSO 302 / One API ok / Report 200

下一步:
1. 浏览器访问 https://<subdomain>.agentpit.io 测试一遍 SSO 跳转
2. 子项目作者按 .agentpit/INTEGRATION_NOTES.md 在 LLM 调用点接入 reportTokenUsage
```

---

## 不在本 skill 范围内的事情（不要做）

- ❌ **新建 `/api/v1/tokens/report` 端点**（已用 `/api/v1/partner/report-usage`）
- ❌ **新建 `TokenUsage` Prisma model**（已用 `UsageLog`）
- ❌ **改 OAuth 回调路径**（register 路由硬编码 `/api/auth/agentpit/callback`，遵守它）
- ❌ **改前 4 步的导入向导逻辑**（克隆/服务器/子域名/注册都已工作）
- ❌ **SSE 实时日志流**（先做完整日志返回，doc 把它列在"后续可选优化"）
- ❌ **AST 改写子项目源代码**（脆且不可逆，只允许新增文件 + 改 .env）
- ❌ **commit/push 任何 secret 到 git**（ONE_API_KEY 只写到远端 .env，chmod 600）
