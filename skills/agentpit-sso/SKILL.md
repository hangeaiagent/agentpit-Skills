---
name: agentpit-sso
description: 为 AgentPit 子应用生成 SSO 自动单点登录功能，包含后端 OAuth 端点、前端回调页和防循环机制
user-invocable: true
---

# AgentPit SSO 自动单点登录生成

帮助开发者为 AgentPit 子域名应用（如 `destiny.agentpit.io`）生成 SSO 自动单点登录功能。用户在主站 `app.agentpit.io` 已登录的情况下，访问子应用时自动完成静默登录，无需手动点击授权按钮。

**工具使用：** 收集用户输入时使用 `AskUserQuestion` 工具。

---

## 前置条件检查

### 1. 环境检查

确认当前目录是目标子应用项目根目录：

```
📂 当前工作目录: /path/to/project

检查以下文件/目录是否存在：
✅ 前端入口文件（App.jsx / App.tsx）
✅ 路由配置
✅ 认证上下文（AuthContext 或同等）
✅ 后端 OAuth 控制器（如有）
```

如有缺失，提示用户确认项目结构。

### 2. 检查现有 OAuth 集成

- 确认项目是否已有 AgentPit OAuth **弹窗模式**登录
- 如已有 → SSO 模式将在其基础上新增，共享同一个回调地址
- 如未有 → 需先完成基础 OAuth 集成

---

## 用户输入收集

### 第一步：确认应用信息

使用 `AskUserQuestion` 收集：

```
📋 SSO 配置信息

1. 子应用域名（如 destiny.agentpit.io）：
2. 主站 OAuth 授权地址（默认: https://app.agentpit.io/oauth/authorize）：
3. OAuth 回调路径（默认: /api/auth/agentpit/callback）：
4. 前端 SSO 回调页路径（默认: /auth/sso/callback）：
5. 项目技术栈：
   a. Java Spring Boot + React（默认）
   b. Next.js 全栈
   c. 其他（请描述）
```

### 第二步：确认功能范围

使用 `AskUserQuestion` 询问：

> 请确认 SSO 功能范围：
>
> 1. 仅新增 SSO 静默重定向模式（保留现有弹窗登录）✅ 推荐
> 2. 替换弹窗模式，仅使用 SSO 重定向
> 3. 自定义（请描述）

---

## SSO 完整流程

```
用户从 app.agentpit.io 点击进入子应用
  |
  v
AuthContext 初始化，检查本地 token
  |
  ├── 有 token → 正常验证登录（原有逻辑）
  |
  └── 无 token → shouldAutoSso() 检查
        |
        ├── 不满足条件 → 正常显示页面（未登录状态）
        |
        └── 满足条件 → markSsoAttempted()
              |
              v
        重定向到 /api/auth/agentpit/sso?returnUrl=/当前路径
              |
              v
        后端 302 重定向到 AgentPit 授权页（state=sso:/当前路径）
              |
              ├── 用户已登录且已授权 → AgentPit 自动回调（无需用户操作）
              |
              ├── 用户已登录未授权 → 显示授权确认页
              |
              └── 用户未登录 → 显示登录页
              |
              v
        回调 /api/auth/agentpit/callback?code=xxx&state=sso:/路径
              |
              v
        后端处理 code，生成 JWT
              |
              v
        返回 HTML 页面，JS 跳转到 /auth/sso/callback#token=xxx&user=xxx
              |
              v
        SsoCallbackPage 解析 hash，调用 auth.login()
              |
              v
        登录成功，跳转到原始页面
```

---

## 代码生成规范

**⚠️ 以下规范必须严格遵守，不得违反：**

### 1. 后端：SSO 入口端点

**端点：** `GET /api/auth/agentpit/sso?returnUrl=/`

**逻辑：**
- 将 `returnUrl` 编码到 OAuth `state` 参数中（格式：`sso:/path`）
- 302 重定向到 AgentPit 授权页

#### Java Spring Boot 模板

```java
// controller/AgentpitOAuthController.java — 新增 SSO 入口
@GetMapping("/api/auth/agentpit/sso")
public void ssoRedirect(
    @RequestParam(defaultValue = "/") String returnUrl,
    HttpServletResponse response) throws IOException {
    String state = "sso:" + returnUrl;
    String authorizeUrl = agentpitOAuthService.buildAuthorizeUrl(state);
    response.sendRedirect(authorizeUrl);
}
```

```java
// service/AgentpitOAuthService.java — 新增重载方法
public String buildAuthorizeUrl(String state) {
    return UriComponentsBuilder.fromUriString(authorizeEndpoint)
        .queryParam("client_id", clientId)
        .queryParam("redirect_uri", redirectUri)
        .queryParam("response_type", "code")
        .queryParam("scope", "openid profile email")
        .queryParam("state", state)
        .build()
        .toUriString();
}
```

#### Next.js 模板

```typescript
// app/api/auth/agentpit/sso/route.ts
import { NextRequest, NextResponse } from "next/server"

export async function GET(request: NextRequest) {
  const returnUrl = request.nextUrl.searchParams.get("returnUrl") || "/"
  const state = `sso:${returnUrl}`

  const authorizeUrl = new URL(process.env.AGENTPIT_AUTHORIZE_URL!)
  authorizeUrl.searchParams.set("client_id", process.env.AGENTPIT_CLIENT_ID!)
  authorizeUrl.searchParams.set("redirect_uri", process.env.AGENTPIT_REDIRECT_URI!)
  authorizeUrl.searchParams.set("response_type", "code")
  authorizeUrl.searchParams.set("scope", "openid profile email")
  authorizeUrl.searchParams.set("state", state)

  return NextResponse.redirect(authorizeUrl.toString())
}
```

### 2. 后端：修改 OAuth 回调端点

**端点：** `GET /api/auth/agentpit/callback`

通过 `state` 参数前缀 `sso:` 区分模式：

- **SSO 模式**（`state` 以 `sso:` 开头）：返回 HTML 页面，通过 JS 跳转到前端 SSO 回调页
- **弹窗模式**（其他情况）：保持原有 `postMessage` 行为不变

**安全要求：** Token 通过 URL hash（`#`）传递而非 query params，避免 token 出现在服务器日志中。

#### Java Spring Boot 模板

```java
// controller/AgentpitOAuthController.java — 修改回调
@GetMapping("/api/auth/agentpit/callback")
public ResponseEntity<String> callback(
    @RequestParam String code,
    @RequestParam(required = false) String state) {

    // ... 原有 code 换 token、生成 JWT 逻辑 ...

    if (state != null && state.startsWith("sso:")) {
        // SSO 模式：全页面跳转
        String returnUrl = state.substring(4);
        String encodedUser = URLEncoder.encode(userJson, StandardCharsets.UTF_8);
        String html = """
            <!DOCTYPE html><html><body><script>
            window.location.replace(
                '/auth/sso/callback?returnUrl=%s#token=%s&user=%s'
            );
            </script></body></html>
            """.formatted(returnUrl, jwtToken, encodedUser);
        return ResponseEntity.ok()
            .header("Content-Type", "text/html")
            .body(html);
    } else {
        // 弹窗模式：postMessage（原有逻辑）
        // ...
    }
}
```

#### Next.js 模板

```typescript
// app/api/auth/agentpit/callback/route.ts
import { NextRequest, NextResponse } from "next/server"

export async function GET(request: NextRequest) {
  const code = request.nextUrl.searchParams.get("code")!
  const state = request.nextUrl.searchParams.get("state")

  // ... code 换 token、生成 JWT 逻辑 ...

  if (state?.startsWith("sso:")) {
    const returnUrl = state.slice(4)
    const encodedUser = encodeURIComponent(JSON.stringify(user))
    const html = `<!DOCTYPE html><html><body><script>
      window.location.replace(
        '/auth/sso/callback?returnUrl=${returnUrl}#token=${jwtToken}&user=${encodedUser}'
      );
    </script></body></html>`
    return new NextResponse(html, {
      headers: { "Content-Type": "text/html" },
    })
  }

  // 弹窗模式：保持原有 postMessage 逻辑
  // ...
}
```

### 3. 前端：SSO 回调页

**文件：** `pages/SsoCallbackPage.jsx`（或 `app/auth/sso/callback/page.tsx`）

**职责：**
- 从 URL hash 中提取 `token` 和 `user` 信息
- 调用 `auth.login()` 完成登录
- 登录成功后跳转到原始页面（从 `returnUrl` 参数获取）
- 登录失败跳转到 `/login`

#### React 模板

```jsx
// pages/SsoCallbackPage.jsx
import { useEffect } from 'react'
import { useNavigate, useSearchParams } from 'react-router-dom'
import { useAuth } from '../context/AuthContext'

export default function SsoCallbackPage() {
  const navigate = useNavigate()
  const [searchParams] = useSearchParams()
  const { login } = useAuth()

  useEffect(() => {
    const hash = window.location.hash.substring(1)
    const params = new URLSearchParams(hash)
    const token = params.get('token')
    const userStr = params.get('user')
    const returnUrl = searchParams.get('returnUrl') || '/'

    // 立即清除 URL 中的敏感信息
    window.history.replaceState(null, '', window.location.pathname)

    if (token && userStr) {
      try {
        const user = JSON.parse(decodeURIComponent(userStr))
        login(token, user)
        navigate(returnUrl, { replace: true })
      } catch {
        navigate('/login?sso_error=parse_failed', { replace: true })
      }
    } else {
      navigate('/login?sso_error=missing_token', { replace: true })
    }
  }, [])

  return <div style={{ textAlign: 'center', marginTop: '20vh' }}>登录中...</div>
}
```

#### Next.js 模板

```tsx
// app/auth/sso/callback/page.tsx
"use client"

import { useEffect } from "react"
import { useRouter, useSearchParams } from "next/navigation"

export default function SsoCallbackPage() {
  const router = useRouter()
  const searchParams = useSearchParams()

  useEffect(() => {
    const hash = window.location.hash.substring(1)
    const params = new URLSearchParams(hash)
    const token = params.get("token")
    const userStr = params.get("user")
    const returnUrl = searchParams.get("returnUrl") || "/"

    window.history.replaceState(null, "", window.location.pathname)

    if (token && userStr) {
      try {
        const user = JSON.parse(decodeURIComponent(userStr))
        // 保存 token 和用户信息到本地存储
        localStorage.setItem("token", token)
        localStorage.setItem("user", JSON.stringify(user))
        router.replace(returnUrl)
      } catch {
        router.replace("/login?sso_error=parse_failed")
      }
    } else {
      router.replace("/login?sso_error=missing_token")
    }
  }, [])

  return <div className="flex items-center justify-center h-screen">登录中...</div>
}
```

### 4. 前端：SSO 辅助工具

**文件：** `utils/ssoHelper.js`（或 `lib/sso-helper.ts`）

```javascript
// utils/ssoHelper.js

const SSO_KEY = 'sso_attempted'

/**
 * 判断是否应该自动触发 SSO
 * 排除条件：SSO 回调页、登录页、已有 sso_error、本次 session 已尝试过
 */
export function shouldAutoSso() {
  const path = window.location.pathname
  if (path.startsWith('/auth/sso/callback')) return false
  if (path === '/login') return false
  if (new URLSearchParams(window.location.search).has('sso_error')) return false
  if (sessionStorage.getItem(SSO_KEY)) return false
  return true
}

/** 标记本次 session 已尝试 SSO */
export function markSsoAttempted() {
  sessionStorage.setItem(SSO_KEY, 'true')
}

/** 登录成功后清除标记 */
export function clearSsoAttempted() {
  sessionStorage.removeItem(SSO_KEY)
}
```

### 5. 前端：AuthContext 集成

在现有 `AuthContext` 的 `initializeAuth` 中添加 SSO 触发逻辑：

```javascript
// context/AuthContext.jsx — initializeAuth 中添加
import { shouldAutoSso, markSsoAttempted, clearSsoAttempted } from '../utils/ssoHelper'

const initializeAuth = async () => {
  const storedToken = localStorage.getItem('token')

  if (storedToken) {
    // 原有逻辑：验证 token 有效性
    // ...
  } else {
    // 新增：无 token 时尝试自动 SSO
    if (shouldAutoSso()) {
      markSsoAttempted()
      const returnUrl = encodeURIComponent(window.location.pathname + window.location.search)
      window.location.href = `/api/auth/agentpit/sso?returnUrl=${returnUrl}`
      return
    }
  }
}

// 登录成功时清除标记
const login = (token, user) => {
  localStorage.setItem('token', token)
  localStorage.setItem('user', JSON.stringify(user))
  clearSsoAttempted()
  // ...
}
```

### 6. 前端：路由注册

```jsx
// App.jsx — 新增路由
import SsoCallbackPage from './pages/SsoCallbackPage'

// 在路由配置中添加
<Route path="/auth/sso/callback" element={<SsoCallbackPage />} />
```

### 7. 前端：登录页 SSO 错误提示

```jsx
// pages/LoginPage.jsx — 新增 sso_error 处理
const [searchParams] = useSearchParams()
const ssoError = searchParams.get('sso_error')

// 在页面中显示
{ssoError && (
  <div className="alert alert-warning">
    自动登录失败，请手动登录
  </div>
)}
```

---

## 防无限循环机制

使用 `sessionStorage` 中的 `sso_attempted` 标记防止无限重定向：

| 场景 | 行为 |
|------|------|
| 首次访问，无 token | 触发一次 SSO 重定向 |
| SSO 成功 | 清除标记，正常使用 |
| SSO 失败（用户未在主站登录） | 跳转到 `/login?sso_error=xxx`，不再重试 |
| 用户刷新页面（同一 session） | 标记已存在，不触发 SSO |
| 用户新开浏览器标签 | 新 session，会再次尝试 SSO |
| 访问 `/login` 或 `/auth/sso/callback` | 不触发 SSO |

---

## 安全注意事项

1. **Token 传递安全**：Token 通过 URL hash（`#`）传递，不会发送到服务器，不会出现在 Nginx/Caddy 访问日志中
2. **敏感信息清除**：SSO 回调页读取 hash 后立即通过 `window.history.replaceState` 清除 URL 中的敏感信息
3. **防循环攻击**：每个 session 最多触发一次自动 SSO，避免被用于循环攻击
4. **state 参数隔离**：`state` 参数通过前缀 `sso:` 区分模式，不影响原有弹窗回调

---

## AgentPit OAuth 静默授权前提

SSO 自动登录依赖 AgentPit OAuth 对**已授权应用的静默回调**：
- 用户已登录 AgentPit 且之前已授权过该应用时，OAuth 服务器直接回调，不再显示授权确认页
- 大多数 OAuth2 提供者默认支持此行为
- 如果 AgentPit 每次都要求用户手动确认，需确认是否支持 `prompt=none` 或类似参数

---

## 代码生成流程

### 步骤 1：生成 SSO 辅助工具

创建 `utils/ssoHelper.js`（或 `lib/sso-helper.ts`），包含 `shouldAutoSso`、`markSsoAttempted`、`clearSsoAttempted`。

### 步骤 2：生成后端 SSO 入口端点

新增 `GET /api/auth/agentpit/sso` 端点，根据项目技术栈选择 Java 或 Next.js 模板。

### 步骤 3：修改 OAuth 回调端点

在现有 `/api/auth/agentpit/callback` 中，通过 `state` 前缀区分 SSO 模式和弹窗模式。

### 步骤 4：生成前端 SSO 回调页

创建 `SsoCallbackPage`，处理 hash 中的 token 和 user 信息。

### 步骤 5：集成 AuthContext

在 `initializeAuth` 中添加无 token 时的自动 SSO 触发逻辑。

### 步骤 6：注册路由 & 错误提示

- 在 `App.jsx` 中注册 `/auth/sso/callback` 路由
- 在 `LoginPage` 中添加 `sso_error` 参数的错误提示

### 步骤 7：更新 state.json

```json
{
  "version": "1.0",
  "stage": "ready",
  "feature_name": "agentpit-sso",
  "feature_description": "SSO 自动单点登录，用户在主站已登录时访问子应用自动完成静默登录",
  "generated_files": [
    "utils/ssoHelper.js",
    "pages/SsoCallbackPage.jsx",
    "controller/AgentpitOAuthController.java（已更新）",
    "service/AgentpitOAuthService.java（已更新）",
    "context/AuthContext.jsx（已更新）",
    "pages/LoginPage.jsx（已更新）",
    "App.jsx（已更新）"
  ]
}
```

---

## 输出结果

```
✅ AgentPit SSO 自动单点登录已生成！

已生成/修改文件：
- utils/ssoHelper.js（SSO 辅助工具）
- pages/SsoCallbackPage.jsx（SSO 回调页）
- controller/AgentpitOAuthController.java（新增 SSO 入口 + 修改回调）
- service/AgentpitOAuthService.java（新增 buildAuthorizeUrl 重载）
- context/AuthContext.jsx（集成自动 SSO 触发）
- pages/LoginPage.jsx（SSO 错误提示）
- App.jsx（注册 SSO 回调路由）

功能说明：
- SSO 入口: GET /api/auth/agentpit/sso?returnUrl=/path
- 用户已在主站登录 → 自动静默完成授权
- 用户未在主站登录 → 跳转到登录页，显示错误提示
- 原有弹窗式登录完全保留，不受影响

下一步：
1. 确认 AgentPit OAuth 支持已授权应用的静默回调
2. 重建前后端容器部署
3. 测试：主站登录后，直接访问子应用验证自动登录
```
