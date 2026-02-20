---
name: agentpit
description: 一站式创建 AgentPit 新功能模块，依次执行初始化、需求定义、代码生成
user-invocable: true
argument-hint: [--quick]
---

# AgentPit 一站式功能开发工作流

将 `agentpit-init` → `agentpit-prd` → `agentpit-dev` 三个步骤合并为一个完整流程。

**工具使用：** 收集用户输入时使用 `AskUserQuestion` 工具。

---

## 参数说明

| 参数 | 说明 |
|------|------|
| (无参数) | 完整流程：初始化 → PRD → 代码生成 |
| `--quick` | 快速流程：初始化 → 跳过 PRD → 代码生成 |

---

## 执行流程

### 环境检查（首次执行前）

显示当前工作目录，确认是 AgentPit 项目根目录：

```
📂 当前工作目录: /path/to/agentpit

⚠️  请确认当前目录是 AgentPit 项目根目录，包含 package.json、prisma/、app/ 等目录。
```

检查关键文件是否存在：
- `prisma/schema.prisma`
- `lib/auth.ts`
- `app/` 目录

如果不存在，提示用户切换到正确目录。

---

### 阶段 0：检测当前状态

检查 `.agentpit/state.json` 是否存在：

**如果存在**，读取 `stage` 字段判断进度：

| stage | 说明 | 操作 |
|-------|------|------|
| `init` | 已完成初始化 | 询问：从 PRD 阶段继续，还是重新开始？ |
| `prd` | 已完成 PRD | 询问：直接生成代码，还是重新定义 PRD？ |
| `ready` | 代码已生成 | 询问：开发新功能，还是全部重新开始？ |

**如果不存在**，从阶段 1 开始。

---

### 阶段 1：功能模块初始化

执行 `agentpit-init` 的完整流程：

1. 收集功能名称和模块类型
2. 确认所属路由组和 API 路由
3. 确认权限要求
4. 生成 `.agentpit/state.json`

**完成标志：** `stage` 设为 `"init"`

---

### 阶段 2：产品需求定义

**如果使用 `--quick` 参数**：跳过此阶段，直接进入阶段 3。

**否则**，执行 `agentpit-prd` 的完整流程：

1. 展示 AgentPit 已有数据模型能力
2. 收集功能目标和目标用户
3. 根据功能类型针对性提问
4. 收集 UI 设计偏好
5. 确认需求摘要
6. 更新 `state.json` 的 `prd` 字段

**完成标志：** `stage` 设为 `"prd"`

---

### 阶段 3：代码生成

执行 `agentpit-dev` 的完整流程：

1. 读取 `state.json` 中的配置和 PRD
2. 根据功能类型生成对应代码
3. 如需新 Prisma model，生成 schema 片段
4. 生成 API 路由
5. 生成页面和组件

**完成标志：** `stage` 设为 `"ready"`

---

## 快速模式 vs 完整模式

```
完整模式 (/agentpit)
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  阶段 1     │ →  │  阶段 2     │ →  │  阶段 3     │
│  初始化     │    │  PRD 定义   │    │  代码生成   │
└─────────────┘    └─────────────┘    └─────────────┘

快速模式 (/agentpit --quick)
┌─────────────┐    ┌─────────────┐
│  阶段 1     │ →  │  阶段 3     │
│  初始化     │    │  代码生成   │
└─────────────┘    └─────────────┘
```

---

## 输出结果

流程完成后显示：

```
🎉 AgentPit 功能模块开发完成！

功能信息：
- 功能名称: [feature_name]
- 路由组: [route_group]
- 已生成文件: [文件列表]

下一步：
1. npx prisma db push（如有新增 model）
2. pnpm dev 启动开发服务器
3. 访问对应路由验证功能

提示：
- .agentpit/ 目录包含功能配置，可加入 .gitignore
- 如需修改配置，可单独运行 /agentpit-init
- 如需重新定义需求，可单独运行 /agentpit-prd
```

---

## 单独使用子命令

| 命令 | 说明 |
|------|------|
| `/agentpit-init` | 仅执行初始化 |
| `/agentpit-prd` | 仅执行 PRD 定义 |
| `/agentpit-dev` | 仅执行代码生成 |
| `/agentpit-dev --quick` | 跳过 PRD 检查，直接生成 |
| `/agentpit-reference` | 查看 AgentPit 技术参考 |

---

## 错误恢复

如果流程中断：
- 已完成的阶段数据保存在 `state.json`
- 重新运行 `/agentpit` 会检测进度并询问是否继续
- 可以选择从中断点继续，或重新开始某个阶段
