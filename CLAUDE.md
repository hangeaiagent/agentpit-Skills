# AgentPit Skills — 安装与使用指南

## 项目概述

本仓库包含 AgentPit 项目的 Cursor AI 开发工作流 Skills，帮助开发者快速在 AgentPit 代码库中添加新功能模块。

## 可用命令

| 命令 | 说明 |
|------|------|
| `/agentpit` | 一站式工作流（init → prd → dev） |
| `/agentpit --quick` | 快速模式（init → dev，跳过 PRD） |
| `/agentpit-init` | 仅初始化功能模块配置 |
| `/agentpit-prd` | 仅定义产品需求 |
| `/agentpit-dev` | 仅执行代码生成 |
| `/agentpit-dev --quick` | 跳过 PRD 检查直接生成 |
| `/agentpit-reference` | 查看技术参考文档 |
| `/agentpit-tokens` | 生成 token 消耗上报接口 |
| `/agentpit-sso` | 生成 SSO 自动单点登录功能 |
| `/agentpit-deploy` | 自动化部署向导（克隆 → 服务器 → 子域名 → 注册 → 包装部署） |

## 安装到 AgentPit 项目

```bash
# 复制 skills 到 AgentPit 项目
cp -r skills/* /path/to/agentpit/.cursor/skills/
```

## 使用流程

1. 打开 AgentPit 项目
2. 在 Cursor 对话框输入 `/agentpit`
3. 按提示回答问题，完成功能模块初始化
4. 运行 `/agentpit-prd` 定义需求
5. 运行 `/agentpit-dev` 生成代码

## 技术栈要求

使用这套 Skills 的项目需满足：
- Next.js 15 + App Router
- NextAuth.js v5
- Prisma 6
- TypeScript

## Skills 文件位置

```
skills/
├── agentpit/SKILL.md
├── agentpit-init/SKILL.md
├── agentpit-prd/SKILL.md
├── agentpit-dev/SKILL.md
├── agentpit-reference/SKILL.md
├── agentpit-tokens/SKILL.md
├── agentpit-sso/SKILL.md
└── agentpit-deploy/SKILL.md
```
