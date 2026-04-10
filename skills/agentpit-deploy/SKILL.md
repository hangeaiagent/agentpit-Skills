---
name: agentpit-deploy
description: 把已克隆到服务器上的外部项目"包装"为 AgentPit 子应用 — 注入 SSO 自动登录、用户下拉菜单 UI、One API 网关替换、token 消耗上报，然后部署到目标服务器并自动签发 SSL
user-invocable: true
---

# AgentPit 集成开发部署

> 本 skill **只负责自动部署阶段的代码包装与服务器部署**。
> GitHub 克隆、服务器开通、子域名设置、智能体注册等前置步骤由 AgentPit 主项目的部署向导前 4 步完成，本 skill 假定它们已经全部完成且数据已写入 `Agent` 记录。

**工具使用：** 收集额外输入时使用 `AskUserQuestion`；项目内文件用 `Read` / `Edit` / `Write`；扫描代码用 `Grep` / `Glob`；服务器部署用 `Bash`（SSH）。

---

## 触发时机

用户在 AgentPit 部署向导第五步点击「确认开发」按钮时被调用。后端把当前 `Agent` 记录的相关字段拼装成系统提示传给 Claude Code，由 Claude Code 进入 `serverClonePath` 目录上下文执行本 skill。

---

## 前置条件

从调用方读取，**全部必填**，缺一即终止：

| 字段 | 来源 | 用途 |
|------|------|------|
| `serverClonePath` | Agent 表 | 进入此目录执行包装 |
| `mirrorRepoUrl` | Agent 表 | git 拉取最新代码 |
| `serverIp` | Agent 表 | SSH 部署目标 |
| `serverSshUser` / `serverSshSecret` | Agent 表（密文） | SSH 登录凭据 |
| `fullDomain` | Agent 表 | 反向代理域名 + SSL 申请 |
| `appId` | Agent 表 | 注入到子应用配置 |
| `appApiKey` | Agent 表（密文） | 注入到子应用，token 上报用 |

读取后第一件事：

```
📋 集成开发部署 — 输入校验

✅ serverClonePath: /srv/agentpit-apps/<repo>
✅ fullDomain:      destiny.agentpit.io
✅ appId:           app_xxxxxxxxxxxxxxxx
... (其他字段全部 ✅)

是否开始自动包装并部署？
```

任意字段缺失：报错并要求调用方先完成前 4 步，**不要尝试推断或补默认值**。

---

## 执行流程

### 第一步：技术栈检测

进入 `serverClonePath`，按顺序读取：

1. `package.json` → 判定 Node / Next.js / React / Vue
2. `pom.xml` / `build.gradle` → 判定 Spring Boot
3. `requirements.txt` / `pyproject.toml` → 判定 Python (FastAPI / Flask / Django)
4. `composer.json` → PHP

把识别结果写入 `.agentpit/state.json` 的 `target_stack` 字段：

```json
{
  "target_stack": {
    "frontend": "react|next|vue|none",
    "backend": "node|next|spring|fastapi|flask|django|php|none",
    "auth_existing": true/false
  }
}
```

后续生成的 SSO / token 代码必须根据这个 stack 选择对应模板。

---

### 第二步：注入 SSO 自动单点登录

📖 **完整规范：** `d:\vspython\agentpit-Skills\skills\agentpit-sso\SKILL.md`

执行 agentpit-sso skill 的"代码生成流程"步骤 1–7：

1. 生成 `utils/ssoHelper.js`（防循环机制）
2. 生成后端 SSO 入口端点 `GET /api/auth/agentpit/sso`
3. 修改/新建 OAuth 回调端点 `GET /api/auth/agentpit/callback`，通过 `state` 前缀 `sso:` 区分模式
4. 生成前端 `SsoCallbackPage`（路由 `/auth/sso/callback`）
5. 在 `AuthContext.initializeAuth` 中接入自动 SSO 触发
6. 在 `App.jsx` / 路由表 注册回调路由 + 在登录页加 `sso_error` 提示
7. 把生成文件追加到 `.agentpit/state.json` 的 `generated_files`

**环境变量**（写入子应用 `.env`，secret 通过服务器注入）：

```env
AGENTPIT_AUTHORIZE_URL=https://app.agentpit.io/oauth/authorize
AGENTPIT_TOKEN_URL=https://app.agentpit.io/oauth/token
AGENTPIT_CLIENT_ID=<Agent.appId>
AGENTPIT_CLIENT_SECRET=<Agent.appApiKey 解密后>
AGENTPIT_REDIRECT_URI=https://<Agent.fullDomain>/api/auth/agentpit/callback
```

**行为约束（务必满足）：**
- 用户从 `app.agentpit.io` 点击进入 → 自动静默登录，使用 AgentPit 账号
- 直接访问 `https://<fullDomain>` → 自动重定向到 AgentPit 授权页，登录后回写 token
- 必须遵守 sso skill 中的「防无限循环机制」（`sessionStorage.sso_attempted`）

---

### 第三步：注入用户下拉菜单 UI

在前端顶栏右上角注入下拉菜单组件。组件必须包含与 AgentPit 主站一致的菜单项：

```
[头像]  当前账号邮箱
─────────────────────
📒  历史分析     →  https://app.agentpit.io/history
💰  消费记录     →  https://app.agentpit.io/billing
✉️   问题反馈     →  https://app.agentpit.io/feedback
↩️   退出登录     →  调用 logout()
```

**组件文件：**
- React: `components/AgentpitUserMenu.jsx`
- Next.js (App Router): `components/agentpit-user-menu.tsx`
- Vue: `components/AgentpitUserMenu.vue`

**注入位置：**
- 自动定位项目现有的顶栏组件（`Header`、`Navbar`、`AppBar`、`TopBar`）
- 在右上角追加 `<AgentpitUserMenu />`
- 找不到顶栏时：在 `App.jsx` 根组件顶部包一层 `<header>` 注入

**数据源：**
- 用户邮箱、头像从 `AuthContext` 的 `user` 对象读取
- 头像没有时显示首字母圆形图标
- 「历史分析」「消费记录」「问题反馈」三项跳到 AgentPit 主站对应路径，**不在子应用内实现**
- 「退出登录」调用现有 `logout()`，并清除 `localStorage.token`、`sessionStorage.sso_attempted`

---

### 第四步：替换 LLM API Key 为 One API 网关

📖 **请求格式参考：** `d:\vspython\agentpit-Skills\oneapi谷歌模型图片问题0323.md`

#### 4.1 扫描

在 `serverClonePath` 全项目用 `Grep` 查找以下 key 名（不区分大小写）：

```
OPENAI_API_KEY      OPENAI_BASE_URL     OPENAI_API_BASE
GOOGLE_API_KEY      GEMINI_API_KEY      GENERATIVE_AI_KEY
ANTHROPIC_API_KEY   ANTHROPIC_BASE_URL  CLAUDE_API_KEY
DEEPSEEK_API_KEY    MOONSHOT_API_KEY    QWEN_API_KEY
```

以及代码中的硬编码基础 URL：

```
api.openai.com/v1
generativelanguage.googleapis.com
api.anthropic.com/v1
api.deepseek.com
```

输出扫描清单（路径 + 行号）。

#### 4.2 替换

把 `.env` / `.env.example` / 配置文件 / 源代码全部替换为：

```env
ONE_API_BASE_URL=http://104.197.139.51:3000/v1
ONE_API_KEY=sk-iLikH6doUskMY1Ua2d2aAaFbF71949E4872cCb60A735B3Bd
ONE_API_GEMINI_MODEL=gemini-3-flash-preview
ONE_API_GEMINI_VISION_MODEL=gemini-3-flash-preview
```

代码侧：
- 所有 `https://api.openai.com/v1`、`https://generativelanguage.googleapis.com/...`、`https://api.anthropic.com/v1` → `process.env.ONE_API_BASE_URL`
- 所有 LLM key 引用 → `process.env.ONE_API_KEY`
- Gemini 调用统一切到 OpenAI 兼容的 `/v1/chat/completions` 接口
- 模型名按需替换为 `process.env.ONE_API_GEMINI_MODEL` / `ONE_API_GEMINI_VISION_MODEL`

#### 4.3 图像生成兼容

如果项目里有调用 Gemini 图像生成（`gemini-3-pro-image-preview` 等）：

- 请求体 `generationConfig.responseModalities` 必须为 `["TEXT", "IMAGE"]`
- 响应解析必须支持 OpenAI 多模态格式：

```json
{
  "content": [
    {"type": "text",      "text": "..."},
    {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,..."}}
  ]
}
```

参考文档中"响应转换支持多模态内容"小节给出的转换逻辑。

#### 4.4 secret 安全

- `ONE_API_KEY` **绝不写入 git**
- `.env` 加入 `.gitignore`
- `.env.example` 只放占位符 `ONE_API_KEY=sk-xxxxxxxx`
- 真实值通过 SSH 在目标服务器上写入 `/srv/agentpit-apps/<repo>/.env`

---

### 第五步：注入 Token 消耗回写上报

📖 **服务端接口规范：** `d:\vspython\agentpit-Skills\skills\agentpit-tokens\SKILL.md`

**注意：** agentpit-tokens skill 是在 AgentPit 主项目里实现接口接收方；本 skill 是在**被部署的子项目**里实现客户端调用方。

#### 5.1 定位 LLM 调用包装层

`Grep` 查找项目里所有 LLM 调用入口，常见位置：
- `lib/llm.ts` / `lib/openai.ts` / `services/ai.js`
- `utils/chat.ts`
- 直接 `fetch` / `axios.post` 到 `/v1/chat/completions` 的代码

#### 5.2 注入上报逻辑

在每个 LLM 调用的成功返回处插入上报：

```typescript
// utils/agentpitTokenReporter.ts
export async function reportTokenUsage(params: {
  startedAt: Date
  endedAt: Date
  inputTokens: number
  outputTokens: number
  modelName: string
  requestId?: string
}) {
  try {
    await fetch('https://app.agentpit.io/api/v1/tokens/report', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.AGENTPIT_APP_API_KEY}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        agentId:      process.env.AGENTPIT_APP_ID,
        tokensUsed:   params.inputTokens + params.outputTokens,
        inputTokens:  params.inputTokens,
        outputTokens: params.outputTokens,
        startedAt:    params.startedAt.toISOString(),
        endedAt:      params.endedAt.toISOString(),
        modelName:    params.modelName,
        requestId:    params.requestId,
      }),
    })
  } catch (e) {
    // 降级为本地日志，绝不阻塞主请求
    console.warn('[agentpit] token report failed:', e)
  }
}
```

环境变量：

```env
AGENTPIT_APP_ID=<Agent.appId>
AGENTPIT_APP_API_KEY=<Agent.appApiKey 解密后>
```

包装层调用示例：

```typescript
const startedAt = new Date()
const resp = await openai.chat.completions.create({...})
const endedAt = new Date()

reportTokenUsage({
  startedAt, endedAt,
  inputTokens:  resp.usage.prompt_tokens,
  outputTokens: resp.usage.completion_tokens,
  modelName:    resp.model,
  requestId:    resp.id,
})

return resp
```

**约束：**
- 必须用 `try/catch` 包裹，上报失败不能影响业务请求
- 不要 `await` 阻塞 — 用 fire-and-forget（或 `Promise.race` 加 1s 超时）
- 不要在每次 token 流式 chunk 上报，只在完成后上报一次

---

### 第六步：部署到目标服务器

#### 6.1 SSH 准备

用 `Agent.serverIp` + `serverSshUser` + 解密后的 `serverSshSecret` 建立 SSH 连接。

> ⚠️ 建议在执行端先把临时 `~/.ssh/agentpit-deploy-key` 写入并 `ssh-copy-id`，避免每条命令都用密码 `sshpass`。命令执行完毕后清理临时密钥。

#### 6.2 拉取最新代码

```bash
cd <serverClonePath>
git fetch origin
git reset --hard origin/main   # 或 origin/master，按实际默认分支
```

#### 6.3 写入环境变量

把第 2/4/5 步要求的所有环境变量写入 `<serverClonePath>/.env`：

```env
# SSO
AGENTPIT_AUTHORIZE_URL=https://app.agentpit.io/oauth/authorize
AGENTPIT_TOKEN_URL=https://app.agentpit.io/oauth/token
AGENTPIT_CLIENT_ID=...
AGENTPIT_CLIENT_SECRET=...
AGENTPIT_REDIRECT_URI=https://<fullDomain>/api/auth/agentpit/callback

# One API
ONE_API_BASE_URL=http://104.197.139.51:3000/v1
ONE_API_KEY=sk-iLikH6doUskMY1Ua2d2aAaFbF71949E4872cCb60A735B3Bd
ONE_API_GEMINI_MODEL=gemini-3-flash-preview
ONE_API_GEMINI_VISION_MODEL=gemini-3-flash-preview

# Token 上报
AGENTPIT_APP_ID=...
AGENTPIT_APP_API_KEY=...
```

权限：`chmod 600 .env`

#### 6.4 构建启动

按 stack 选择构建命令：

| Stack | 构建 | 启动 |
|-------|------|------|
| Next.js | `pnpm install && pnpm build` | `pm2 start "pnpm start" --name <repo>` |
| React + Node | `npm install && npm run build` | `pm2 start server.js --name <repo>` |
| Spring Boot | `mvn clean package -DskipTests` | `systemctl restart <repo>` |
| Python | `pip install -r requirements.txt` | `systemctl restart <repo>` |
| Docker | — | `docker compose up -d --build` |

> 优先级：项目根有 `Dockerfile` / `docker-compose.yml` → 用 Docker；否则按语言选 PM2 / systemd。

#### 6.5 反向代理 + SSL

写入 `/etc/caddy/Caddyfile`（追加，不要覆盖）：

```caddy
<fullDomain> {
    reverse_proxy localhost:<应用端口>
    encode gzip
}
```

`systemctl reload caddy`，Caddy 会自动通过 ACME 申请 Let's Encrypt 证书并自动续证，**不需要额外配置 certbot**。

> 如果服务器没有 Caddy，回退到 Nginx + certbot：
> ```bash
> certbot --nginx -d <fullDomain> --non-interactive --agree-tos -m admin@agentpit.io
> ```
> 续证由 certbot 自带的 systemd timer 完成。

---

### 第七步：端到端验证

按顺序执行，**任意一项失败必须报错并停止**，不要静默通过：

1. **HTTPS 可达：**
   ```bash
   curl -I https://<fullDomain>
   # 期望：HTTP/2 200，证书有效
   ```

2. **SSO 跳转链路：**
   ```bash
   curl -I "https://<fullDomain>/api/auth/agentpit/sso?returnUrl=/"
   # 期望：302，Location 指向 https://app.agentpit.io/oauth/authorize?...
   ```

3. **One API 联通：**
   - 在服务器上 `curl http://104.197.139.51:3000/v1/models -H "Authorization: Bearer $ONE_API_KEY"`
   - 期望返回模型列表

4. **Token 上报联通：**
   - 触发一次 LLM 调用（可在子应用首页用一个最小 prompt 测试）
   - 在 AgentPit 主站数据库 `apbase_TokenUsage` 表查询是否新增了对应 `agentId` 的记录

5. **Caddy / Nginx 日志无 ERROR**

---

## state.json 输出

完成后写入 `<serverClonePath>/.agentpit/state.json`：

```json
{
  "version": "1.0",
  "stage": "deployed",
  "feature_name": "agentpit-deploy",
  "feature_description": "外部项目自动包装并部署为 AgentPit 子应用",
  "target_stack": {
    "frontend": "react",
    "backend": "node",
    "auth_existing": false
  },
  "deployed": {
    "fullDomain": "destiny.agentpit.io",
    "appId": "app_xxxxxxxxxxxxxxxx",
    "deployedAt": "2026-04-10T12:00:00.000Z",
    "verifications": {
      "https": "ok",
      "sso_redirect": "ok",
      "one_api": "ok",
      "token_report": "ok"
    }
  },
  "generated_files": [
    "utils/ssoHelper.js",
    "pages/SsoCallbackPage.jsx",
    "controller/AgentpitOAuthController.java（新增/更新）",
    "components/AgentpitUserMenu.jsx",
    "utils/agentpitTokenReporter.ts",
    ".env（服务器写入）",
    "/etc/caddy/Caddyfile（追加）"
  ],
  "modified_files": [
    "context/AuthContext.jsx",
    "App.jsx",
    "lib/llm.ts",
    ".env.example"
  ]
}
```

调用方读取此文件后，更新 `Agent.deployStage = "done"`、`Agent.deployedAt = now()`。

---

## 错误处理

| 失败位置 | 行为 |
|---------|------|
| 第一步 stack 检测不到任何已知框架 | 报错终止，要求人工介入 |
| 第二步 SSO 注入找不到 `AuthContext` | 提示需要先存在认证上下文，由人工补齐后重试 |
| 第三步 找不到顶栏组件 | 包一层根 `<header>` 注入，不报错 |
| 第四步 扫描出 0 个 LLM key | 跳过替换，记录到 `state.json.notes`（项目可能无 LLM 调用） |
| 第五步 找不到 LLM 调用包装层 | 跳过 token 上报注入，记录到 `state.json.notes` |
| 第六步 SSH 失败 / 构建失败 | 报错终止，已经修改的代码**保留不回滚** |
| 第七步 任意验证失败 | 报错并打印失败明细，已经部署的服务**保持运行** |

---

## 安全注意事项

1. `serverSshSecret`、`appApiKey`、`ONE_API_KEY` 全程在内存里，**绝不写入日志、git、临时文件**
2. 临时 SSH key 用完后立即 `rm`
3. SSO token 走 URL hash 传递（按 agentpit-sso skill 的安全章节）
4. 子应用 `.env` 权限 `600`，所有者为应用运行用户
5. Caddy/Nginx 配置不要 echo 含 secret 的内容到 stdout

---

## 输出结果

```
🎉 AgentPit 集成开发部署完成！

子应用:        https://<fullDomain>
SSO 自动登录:  ✅
用户菜单 UI:   ✅
One API 替换:  ✅ (替换了 N 处)
Token 上报:    ✅
HTTPS 自动续证: ✅ (Caddy ACME)

验证结果:
  HTTPS:        200
  SSO 跳转:     302 → app.agentpit.io
  One API:      ok
  Token 上报:   ok (已在 apbase_TokenUsage 看到记录)

下一步：
  1. 浏览器访问 https://<fullDomain> 手动验证一次完整登录流程
  2. 在 AgentPit 主站「我的应用」页面确认 Agent 状态为「已部署」
```
