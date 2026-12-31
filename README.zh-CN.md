# skill-maintenance

[English](README.md) | 简体中文

维护 Agent Skill 的通用规范：判断该不该写、放哪、怎么写，以及安装、同步、自举和体检。

日常改 skill 读 `skills/skill-maintenance/SKILL.md`。初始化、换系统、生成脚本或项目自举时，读 `references/toolchain.md`。核对分组、发现面或体检时，读 `references/governance.md`。架构与数据流图见 [docs/runtime.html](docs/runtime.html)。

本仓分享的是 skill 契约。`activate` / `sync` / `bootstrap` 由 Git 仓库按环境生成：优先用当前环境已经能直接执行的脚本，不为实现安装依赖。生成后放在 `<agents-repo>/scripts/` 复用。

## Quick Start（让 AI 引导）

不用手动搭目录。按下方安装本 skill（或直接让 Agent 读取本仓库）后，粘贴下面这类指令即可：

**已经有 Git 仓库（例如 `personal-agents`）：**

> 请用 skill-maintenance 帮我完成接入：检查当前环境，在不降级已有 profile 的前提下自举全局 skill，并报告最终的 profile、Git 仓库路径和 `.version`。

**从零开始：**

> 请用 skill-maintenance 从零帮我搭一个管理 skill 的 Git 仓库。只问必要的问题（Git 仓库位置和远端、需要哪些环境/profile、已有 skill 怎么分组），然后创建 `profiles.json` 和 `skills/` 结构，按当前系统生成 `activate` / `sync` / `bootstrap`，执行激活并验证结果。不要安装依赖，不要提交敏感信息。

初始化完成后，日常只需要说：

> 帮我新增或更新 xxx 的 skill，然后 sync。

## 前提条件

- 一个管理全局 skill 的 Git 仓库：包含 `profiles.json`（如 `cloud` → `common` + `cloud`）、`skills/` 和 `rules/`；缺少 `scripts/` 时由 skill 按 [toolchain.md](skills/skill-maintenance/references/toolchain.md) 生成。
- 各环境有 Git 访问权限：跑 `sync` 的机器需要免交互 push，云环境需要仓库读权限。支持私有仓库，认证说明在 [toolchain.md](skills/skill-maintenance/references/toolchain.md)。
- 状态文件 `~/.agents/.personal-agents-profile` 是为兼容已有安装保留的历史文件名，并不要求 Git 仓库必须叫 `personal-agents`。
- Agent 能发现本 skill（按下方安装，或挂载 Git 仓库）。

## 安装本 skill

```bash
# 通用 CLI
npx skills add zshcool/skill-maintenance --skill skill-maintenance

# GitHub CLI
gh skill install zshcool/skill-maintenance skill-maintenance
```

手动安装时，把整个 `skills/skill-maintenance/` 放到目标位置，并保持它是指向源目录的链接，或作为项目 skill 提交：

```bash
git clone https://github.com/zshcool/skill-maintenance.git

# 当前项目
mkdir -p .agents/skills
cp -R skill-maintenance/skills/skill-maintenance .agents/skills/skill-maintenance

# 本机全局：链到源目录，不要在 ~/.agents/skills/ 里新建真实目录
ln -s "$(pwd)/skill-maintenance/skills/skill-maintenance" ~/.agents/skills/skill-maintenance
```

若本机已经用 Git 仓库里的 `activate` 装过全局 skill，这份治理 skill 通常已经在 `common` 分组里，不必再装一份。

## 各场景用法

### 1. 日常改一个已有 skill

1. 读 `SKILL.md`，确认该改全局还是项目 skill。
2. 只改 Git 仓库里的 `skills/<分组>/<name>/`，或项目 `.agents/skills/<name>/`。
3. 全局改完后，在 Git 仓库执行 `./scripts/sync.sh "说明"`，刷新本机安装并推送。

### 2. 新增 skill

1. 先过筛子：代码能直接看出来的不写；每次都要用的硬规则放 `AGENTS.md`；原理和口径放文档；高频固定流程才写成 skill。
2. 全局 skill 放进对应分组：`common`、`local-macos`、`work`、`cloud`。
3. 项目 skill 只放 `<repo>/.agents/skills/<kebab>/`。
4. 目录名等于 frontmatter `name`。`description` 只写做什么、触发词和互斥边界。

### 3. 本机第一次启用全局 skill

在 `<agents-repo>` 这个 Git 仓库执行（本分享仓不含脚本；Git 仓库缺少入口时按契约生成，优先用环境已能直接执行的脚本，不安装依赖）：

```bash
./scripts/activate.sh --list
./scripts/activate.sh mac-work --link-claude
```

按机器选 profile：工作 Mac 用 `mac-work`，个人 Mac 用 `mac-personal`，Linux 工作机用 `linux-work`。`activate` 会按 profile 把对应分组链到 `~/.agents/skills/`，并写入 `.version` 与 `.src_path`。

### 4. 改完后同步到本机和远端

在 `<agents-repo>` 这个 Git 仓库根目录执行：

```bash
./scripts/sync.sh "feat(skill): update xxx"
```

它会先按当前 profile 刷新链接，再提交、`pull --rebase`、再次刷新、推送。不要对 `main` 做 force push。

### 5. 新机器或云端自举

新环境执行 Git 仓库的 `bootstrap` 入口。未指定 profile 时：已有本机 profile 就沿用，没有才默认 `cloud`。已有本机 profile 不会被降级。版本一致则跳过。

云端只加载 `common` + `cloud`。Git 仓库根目录下的 `.agents/skills/` 由 `activate` 维护成指向这两组的相对链接，云端挂载 Git 仓库后按这份清单发现 skill。

### 6. 给业务仓接入自举

让 Agent 读取本 skill，生成：

- `<repo>/.agents/skills/bootstrap-skills/SKILL.md`
- `<repo>/AGENTS.md` 中的写死动作：未初始化或需要同步时，立即读取并执行该 `SKILL.md`

之后在该项目里由 `bootstrap-skills` 执行自举，运行时不再回读本 skill 的 references。

### 7. 体检

改完 skill 后读 `references/governance.md` 的体检节，核对 name、description、死链、重名、本机悬空链接和路由重叠。不建常驻校验脚本。

### 8. 项目专属 skill

只提交在该业务仓的 `.agents/skills/`。同名时项目版优先。不要把项目 skill 写进 `~/.agents/skills/`。

## 目录

```text
skills/skill-maintenance/
├── SKILL.md                    # 日常维护：该不该写、放哪、怎么写、改完同步
└── references/
    ├── governance.md           # 治理边界、发现面与体检
    └── toolchain.md            # 生成脚本与 activate / sync / bootstrap 契约
docs/runtime.html            # 工作原理图：架构、数据流、sync 与 bootstrap 流程
```

## 许可

MIT
