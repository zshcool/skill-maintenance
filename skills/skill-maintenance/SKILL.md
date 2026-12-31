---
name: skill-maintenance
description: 维护、新增、重构、迁移与体检 Agent Skill。生成项目 bootstrap-skills；执行自举见该 skill。涉及 .agents/skills 或 SKILL.md 治理时使用。
---

# Skill 维护规范（通用）

只写跨项目通用的方法与判据；仓库专属约定看项目 `AGENTS.md` / 文档索引。不重复建同名 skill（确有大量差异时，项目版只写差异并指回本文件）。

日常改 skill 只读本文件。初始化、换系统、生成脚本/项目自举 skill 或体检时，再读 [references/toolchain.md](references/toolchain.md)。

## 维护闭环

全局 skill 只改源仓，不在 `~/.agents/skills/` 里建真实目录。

1. **源仓是真源**：`<agents-repo>`（可由 `~/.agents/skills/` 链接反推，或由 `AGENTS_REPO` 指定）按环境分组存放全局 skill。
2. **activate 负责安装**：按 `profiles.json` 把对应分组装到 `~/.agents/skills/`，并写入 `.version`（Git short SHA）。
3. **sync 负责同步**：改完后刷新本机安装、提交并推送。
4. **bootstrap 负责自举**：新环境或项目接入时拉齐全局 skill；`.version` 一致则跳过，已有 profile 不降级。
5. **项目 skill 隔离**：只放 `<repo>/.agents/skills/`，不写进全局目录；同名时项目版优先。

对外分享以本 skill 与 [references/toolchain.md](references/toolchain.md) 为准。`activate` / `sync` / `bootstrap` 是按环境生成的产物：入口缺失或当前系统跑不了时按契约生成，放到 `<agents-repo>/scripts/` 后复用。

本 skill 负责生成；项目里的 `bootstrap-skills` 负责执行自举。生成后的 `bootstrap-skills` 自带完整步骤，运行时不再回读本 skill 的 references。

## 1. 该不该写 skill

过筛子：只看代码/注释/git log 能不能得出？能则不写。不能时按类型归属：
- 每次任务必用的硬规则/边界 → `AGENTS.md`（常驻）
- 系统原理、架构 why、口径、踩坑 → 文档（`docs/` 或 `ai_refs/`）
- 高频、有固定步骤/易错点的操作流程 → **skill**（一次性任务不写）

## 2. 放哪：全局源仓 vs 项目

- **全局通用** → `<agents-repo>/skills/<分组>/<kebab>/SKILL.md`：
  - `common/`：全环境通用（本地 + Linux + 云端）
  - `local-macos/`：仅本机 macOS 桌面/局域网/代理/本机发布
  - `work/`：仅公司内网/工作流程
  - `cloud/`：仅云端沙箱/远程环境
- **本机兼容**：需兼容 Claude Code 时，让 `~/.claude/skills` 指向 `~/.agents/skills`，不维护双份。
- **项目专属** → `<repo>/.agents/skills/<kebab>/SKILL.md`。附带脚本放同目录并用相对路径引用。
- **红线**：API Key、Token、Cookie、密码、明文内网凭据严禁入库（改用环境变量或 `~/.config/`）。

## 3. 编写与防腐

- **命名**：目录名 = frontmatter `name`（kebab-case）。
- **`description`**（全量常驻上下文，越短越好，建议 ≤ 120 字）：只写「做什么 + 核心触发词 + 互斥边界」；保留模型猜不到的别名/现象词（如 `gitc`、`eARC 无声`、`GLIBC 报错`），不堆同义词、不剧透正文步骤、避免路由重叠。
- **正文**：一句话目标 → 前置/禁止项 → 步骤 → Checklist → 相关入口；大段参考拆到 `references/` 按需读；不复述 `AGENTS.md` 和文档内容。
- **防腐**：不写死行号和易漂移路径/版本（必须写时标「以代码为准」）；引用文档用相对路径；大重构后跑真实任务验腐，过期步骤直接删。

## 4. 日常维护

1. **先读后改**：先查 `<agents-repo>/skills/*`、项目 `.agents/skills` 与 `AGENTS.md`，优先改已有或合并，避免同主题多份。
2. **查路由与引用**：调整 `description` 避免一句多命中；改名/移动/删除后全仓 grep 更新所有引用；与代码冲突时以代码为准，先确认再改。
3. **同步生效**：全局改完跑源仓 sync 入口；云端通过挂载 `<owner>/personal-agents` 自动加载 `common` + `cloud`。
4. **初始化与自举**：仅在源仓缺脚本、现有脚本不能在当前系统运行、新环境首次启用、或给项目接入自举时，读取 [references/toolchain.md](references/toolchain.md)。不手写变体，不把其他系统的脚本直接拷过来。已有入口且当前系统能执行、契约满足时直接复用。
   - 源仓入口按需生成到 `<agents-repo>/scripts/`。
   - 项目自举生成到 `<repo>/.agents/skills/bootstrap-skills/`，并在 `<repo>/AGENTS.md` 写死执行动作：未初始化（`~/.agents/skills/.version` 不存在）或需同步最新 skills 时，立即读取并执行 `.agents/skills/bootstrap-skills/SKILL.md`；离线时直接遵循 `AGENTS.md` 与 `.agents/skills/`。
5. **按需体检**：改动后读 [references/toolchain.md](references/toolchain.md) 的体检节，按检查项核对，再人工抽查 `.claude/skills` 链接与路由重叠。

## 5. Checklist

- [ ] 归属与分组正确，无敏感信息入库，不复述 `AGENTS.md` / 文档。
- [ ] 目录名 = `name`，`description` 精简无路由冲突，正文有步骤/红线且未写死行号。
- [ ] 移动/改名/删除后已全仓更新引用；与代码冲突处已以代码为准确认。
- [ ] 已跑当前系统的 activate / sync 入口刷新安装与 `.version`，体检通过并已提交推送。
