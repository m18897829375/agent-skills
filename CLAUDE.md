# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

这是 Vercel Labs 维护的 **Agent Skills** 集合仓库 — 为 AI 编程代理（Claude Code、Cursor、Copilot 等）提供结构化的技能包。每个技能按 [Agent Skills](https://agentskills.io/) 规范打包，包含指令、脚本和参考文档，用于扩展 AI 代理在 Vercel 项目开发中的能力。

## 项目架构

### `skills/` — 9 个技能包

每个技能遵循统一目录结构：
- `SKILL.md`（必需）— 含 frontmatter（name, description, metadata），代理按需加载
- `scripts/`（可选）— 可执行脚本，`.sh`（bash + `set -e`）或 `.mjs`（Node）
- `references/`（可选）— 按需加载的支持文档（渐进式披露）
- `lib/`（可选）— 脚本间共享代码

**技能分组**（见 `skills.sh.json`）：

| 分组 | 技能 | 用途 |
|------|------|------|
| React | `react-best-practices` | React/Next.js 性能优化（40+ 规则，8 类别） |
| React | `react-native-skills` | React Native 最佳实践（16 规则） |
| React | `react-view-transitions` | View Transition API 动画实现 |
| React | `composition-patterns` | React 组合模式（复合组件、状态提升） |
| Vercel | `deploy-to-vercel` | 一键部署应用到 Vercel（预览优先） |
| Vercel | `vercel-cli-with-tokens` | Vercel CLI 令牌管理 |
| Vercel | `vercel-optimize` | 可观测性驱动的 Vercel 成本/性能审计 |
| Design | `web-design-guidelines` | UI 审查（100+ 规则：无障碍、性能、UX） |
| — | `writing-guidelines` | 文档写作审查（80+ 规则：语气、结构、排版） |

### `packages/` — 构建与测试工具

1. **`react-best-practices-build`** — TypeScript 构建工具链
   - `pnpm build` — 构建所有 React 相关技能（先 build-agents 再 extract-tests）
   - `pnpm build-agents` — 将规则编译为代理可用格式
   - `pnpm validate` — 校验规则完整性
   - `pnpm extract-tests` — 提取测试用例
   - `pnpm migrate` — 迁移/转换工具
   
2. **`vercel-optimize-tests`** — vercel-optimize 测试套件
   - `pnpm test` — 运行全部测试（`node --test test/*.test.mjs`）
   - `pnpm check-docs` — 检查文档新鲜度
   - `pnpm check-citations` — 检查引用有效性

### `workflows/` — GitHub Actions CI

- `react-best-practices-ci.yml`：在 `skills/react-best-practices/**` 或 `packages/react-best-practices-build/**` 变更时触发，运行 `pnpm validate` → `pnpm build`

## 关键约定

### 技能设计原则

- **渐进式披露**：SKILL.md 控制在 500 行以内；详细参考放 `references/`，仅在需要时读取
- **描述即触发**：`description` frontmatter 字段决定代理何时激活技能，必须包含具体触发短语
- **脚本优先于内联代码**：脚本执行不消耗上下文窗口（仅输出消耗）
- **stderr 给日志，stdout 给机器可读输出**：脚本遵循 Unix 管道约定

### 命名规范

- 技能目录：`kebab-case`（如 `vercel-deploy`、`log-monitor`）
- SKILL.md：**始终大写**，始终此文件名
- 脚本：`kebab-case.sh` 或 `kebab-case.mjs`

### vercel-optimize 特定约定

- **可观测性优先**：建议必须从 Vercel 生产信号出发，而非全仓库搜索
- **确定性门控**：`scripts/gate-investigations.mjs` 决定哪些值得深入调查
- **候选范围绑定**：仅读取候选对象或路由导入链中命名的文件
- **版本感知引用**：仅使用 `references/docs-library.json`，版本不匹配的引用会被剥离
- **切勿在命令中暴露令牌**：不在 shell 命令中键入 `VERCEL_TOKEN=...`、`--token ...` 或 `Authorization: Bearer ...`
- 每个审计使用独立运行目录：`mktemp -d -t vercel-optimize-XXXXXX`
- 框架支持：Next.js App/Pages Router（完整）、SvelteKit（完整）、Nuxt（完整）、Astro（有限）、Hono/Remix/其他（需用户确认后继续）

### deploy-to-vercel 特定约定

- **始终部署为预览**（除非用户明确要求生产环境）
- 先收集项目状态（git remote、Vercel link、CLI 认证、团队列表），再决定部署方式

## 开发命令

```bash
# 构建 React 相关技能
cd packages/react-best-practices-build && pnpm install && pnpm build

# 校验规则
cd packages/react-best-practices-build && pnpm validate

# 运行 vercel-optimize 测试
cd packages/vercel-optimize-tests && pnpm test

# 运行单个测试文件
cd packages/vercel-optimize-tests && node --test test/gate.test.mjs

# 安装技能（用户侧）
npx skills add vercel-labs/agent-skills
# 安装单个技能
npx skills add vercel-labs/agent-skills --skill vercel-optimize
# 手动安装（Claude Code）
cp -r skills/<skill-name> ~/.claude/skills/
```

## 创建新技能

遵循 AGENTS.md 中的完整指南。简要步骤：
1. 在 `skills/<skill-name>/` 下创建目录
2. 添加 `SKILL.md`（含 frontmatter name + description）
3. 按需添加 `scripts/`、`references/`、`lib/`
4. 如需公开注册，更新 `skills.sh.json`
5. 对于 React 相关技能，在 `packages/react-best-practices-build/` 中添加构建逻辑