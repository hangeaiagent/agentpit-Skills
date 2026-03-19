# AgentPit Skills

AgentPit 项目专属 Cursor AI 开发工作流 Skills 集合，帮助开发者在 AgentPit 代码库中快速创建新功能模块。

## 包含的 Skills

| Skill | 命令 | 说明 |
|-------|------|------|
| agentpit | `/agentpit` | 一站式创建功能模块，依次执行初始化、需求定义、代码生成 |
| agentpit-init | `/agentpit-init` | 初始化功能模块配置，生成 state.json |
| agentpit-prd | `/agentpit-prd` | 通过对话定义产品需求 |
| agentpit-dev | `/agentpit-dev` | 基于配置生成 AgentPit 规范代码 |
| agentpit-reference | `/agentpit-reference` | AgentPit 技术架构与开发规范参考 |
| agentpit-tokens | `/agentpit-tokens` | 在 AgentPit 项目中生成 token 消耗上报接口 |

## 安装方式

将 `skills/` 目录下的文件夹复制到你的 AgentPit 项目的 `.cursor/skills/` 目录：

```bash
cp -r skills/* /path/to/agentpit/.cursor/skills/
```

或克隆后软链接：

```bash
git clone https://github.com/hangeaiagent/agentpit-Skills.git
ln -s $(pwd)/agentpit-Skills/skills/agentpit /path/to/agentpit/.cursor/skills/agentpit
ln -s $(pwd)/agentpit-Skills/skills/agentpit-init /path/to/agentpit/.cursor/skills/agentpit-init
ln -s $(pwd)/agentpit-Skills/skills/agentpit-prd /path/to/agentpit/.cursor/skills/agentpit-prd
ln -s $(pwd)/agentpit-Skills/skills/agentpit-dev /path/to/agentpit/.cursor/skills/agentpit-dev
ln -s $(pwd)/agentpit-Skills/skills/agentpit-reference /path/to/agentpit/.cursor/skills/agentpit-reference
ln -s $(pwd)/agentpit-Skills/skills/agentpit-tokens /path/to/agentpit/.cursor/skills/agentpit-tokens
```

## 使用方式

在 Cursor 中打开 AgentPit 项目，在对话框中输入命令：

```
# 完整工作流（推荐）
/agentpit

# 快速模式（跳过需求定义）
/agentpit --quick

# 单独执行某个阶段
/agentpit-init        # 仅初始化
/agentpit-prd         # 仅定义需求
/agentpit-dev         # 仅生成代码
/agentpit-reference   # 查看技术参考
/agentpit-tokens      # 生成 token 上报接口
```

## 工作流示意

```
完整模式 (/agentpit)
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  初始化     │ →  │  需求定义   │ →  │  代码生成   │
│ agentpit-   │    │ agentpit-   │    │ agentpit-   │
│ init        │    │ prd         │    │ dev         │
└─────────────┘    └─────────────┘    └─────────────┘
       ↓                  ↓                  ↓
  state.json          state.json         生成代码文件
  stage: init         stage: prd         stage: ready
```

## 状态文件

工作流状态保存在项目根目录的 `.agentpit/state.json`，记录当前功能模块的配置和需求。建议将 `.agentpit/` 加入 `.gitignore`。

## 适用技术栈

- Next.js 15 + App Router
- NextAuth.js v5
- Prisma 6 + PostgreSQL
- shadcn/ui + Tailwind CSS 4
- TypeScript Strict Mode

## 目录结构

```
agentpit-Skills/
├── README.md
├── LICENSE
├── CLAUDE.md
└── skills/
    ├── agentpit/SKILL.md
    ├── agentpit-init/SKILL.md
    ├── agentpit-prd/SKILL.md
    ├── agentpit-dev/SKILL.md
    ├── agentpit-reference/SKILL.md
    └── agentpit-tokens/SKILL.md
```

## 许可证

MIT
