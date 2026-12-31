# 工具链契约

本文件是 [SKILL.md](../SKILL.md) 的按需附录。日常维护以 SKILL.md 的闭环为准：源仓是真源，activate 安装，sync 同步，bootstrap 自举，项目 skill 隔离。

仅在初始化、换系统、生成脚本/项目自举 skill 或体检时读取本文件。生成时一次读完 activate / sync / bootstrap / 项目接入，不要拆开猜。体检只执行文末检查项。

本 skill 可单独分享。源仓脚本按需生成，生成后放在 `<agents-repo>/scripts/` 复用。项目自举由生成出的 `bootstrap-skills` 执行；该 skill 必须自带完整步骤，运行时不回读本文件。

## 1. 何时生成

1. 判定当前运行时：`darwin` / `linux` / `windows`。WSL、Git Bash 会话按 `linux` 处理。
2. 先定位 `<agents-repo>`，再查看 `<agents-repo>/scripts/` 是否已有当前系统能直接执行的入口：
   - 已有且满足对应契约 → **复用，不重写**。
   - 缺失、解释器不存在、或契约不满足 → 按下面规则生成。
3. 生成后立刻跑通：`--list` 或 `--help`、一次 activate、一次 bootstrap 跳过路径。失败则改生成物，不改契约。

## 2. 生成规则

- **优先 Python 3**（标准库即可）。Windows 原生、跨平台、以及 bash 不可用时必须用 Python。
- Unix 且已有可用 bash 实现时，可以继续用 bash；不要把 bash 脚本丢给原生 PowerShell。
- 逻辑名固定为 `activate` / `sync` / `bootstrap`；扩展名跟运行时走（`.py` 或 `.sh`）。
- 先有可用的 `activate`，再生成 `sync` 和 `bootstrap`。
- 项目自举入口是 skill：`<repo>/.agents/skills/bootstrap-skills/SKILL.md`。写清执行逻辑即可，不要求附带跨环境脚本。
- `AGENTS.md` 必须写死执行动作：立即读取并执行 `.agents/skills/bootstrap-skills/SKILL.md`。禁止只写“使用 bootstrap-skills”而不给出动作。
- 链接：先尝试 symlink / junction；失败则复制，并在后续 activate 时按「受管副本」刷新。Windows 无开发人员模式时按复制处理。
- 受管副本：skill 目录写入 `.managed-from`（一行源路径）；rule 文件用 `~/.agents/rules/.managed-from.json` 记录源路径。activate 只管理指向本仓 `skills/`、`rules/` 的链接，以及带上述标记的副本。
- `<agents-repo-id>` 默认取源仓目录名；缓存目录为 `~/.cache/<agents-repo-id>`。
- 路径一律用当前用户家目录和仓库相对路径，不写死某台机器的绝对路径。
- 密钥、Token、Cookie 不写进脚本或 skill；私有仓鉴权只读环境变量（如 `GH_TOKEN` / `GITHUB_TOKEN`）或已登录的 `gh`。

## 3. activate

把 `<agents-repo>` 里指定 profile 的 skill / rule 安装到本机用户目录，并记录当前 profile 与版本。必须幂等。

### 输入

| 参数 | 含义 |
|---|---|
| `<profile>` | `profiles.json` 中的名字 |
| `--list` / `--help` | 列出可用 profile 后退出；`--help` 须同时列出 profile |
| `--dry-run` | 只打印将要做的变更 |
| `--link-claude` | 若 `~/.claude/` 已存在且 `~/.claude/skills` 不存在，则链到 `~/.agents/skills` |

未知 profile → 非 0 退出。

### 读取

- `<agents-repo>/profiles.json`：每个 profile 含 `skill_groups`、`rule_groups`。
- `<agents-repo>/skills/<group>/`：每个 skill 是目录。
- `<agents-repo>/rules/<group>/`：每个 rule 是文件。
- 跳过名字以 `.` 开头的项。

### 写入

| 路径 | 内容 |
|---|---|
| `~/.agents/skills/<name>` | 指向源仓对应 skill 目录（或受管副本） |
| `~/.agents/rules/<name>` | 指向源仓对应 rule 文件（或受管副本） |
| `<agents-repo>/.agents/skills/<name>` | 仅当仓库可写且存在 `cloud` profile：相对链接到 `skills/<group>/<name>`，供云端只发现 `common` + `cloud` |
| `~/.agents/.personal-agents-profile` | 当前 profile 名，一行 |
| `~/.agents/skills/.version` | `git rev-parse --short HEAD`；失败则写 `unknown` |

### 行为

1. 同一 profile 内，不同分组出现同名 skill 或同名 rule → 报错退出。
2. 分组目录不存在 → 警告并跳过该组。
3. 只管理「指向本仓库 `skills/` 或 `rules/`」的链接/副本。删除已不在目标集合中的受管项，或目标已变化的受管项。
4. 目标位置已有**非受管**实体 → 警告，不覆盖。
5. 目标已是正确链接 → 保持不动。
6. `--dry-run` 不创建目录、不写状态文件、不改链接。
7. `~/.claude/` 存在时检查 `~/.claude/skills`：已指向 `~/.agents/skills` 则通过；不存在则提示，有 `--link-claude` 才创建；指向别处则警告。
8. 仓库只读时跳过写入 `<agents-repo>/.agents/skills/`。

### 验收

- 再跑一次，结果不变。
- `--list` 能列出 `profiles.json` 全部 profile。
- `.version` 与源仓 short SHA 一致（仓是 git 仓库且已有 commit 时）；否则为 `unknown`。
- 未把项目专属 skill 写进 `~/.agents/skills/`。

## 4. sync

在 `<agents-repo>` 内提交本地改动、拉取远端、推送，并在前后刷新本机安装。必须可重复执行。依赖 activate。

### 输入

- 可选提交说明；缺省用一条 chore 说明。
- 在源仓根目录执行。

### 步骤

1. 若 `~/.agents/.personal-agents-profile` 有非空 profile，先跑一次 activate。
2. 工作区有改动：暂存全部改动并提交。提交说明用传入值。
3. 已配置 `origin`：
   1. `git pull --rebase`
   2. 再跑一次 activate（处理远端新增/删除）
   3. 若 activate 改了仓内文件（例如云端 `.agents/skills/` 清单），再提交一次
   4. `git push`
4. 未配置 `origin`：跳过 pull/push，并明确说明。

### 禁止

- 不 `push --force`，不改 git config，不跳过 hook。
- pull --rebase 失败时停止，把冲突留给用户，不自动选边。
- 不把 `~/.agents/` 里的本机状态文件提交进源仓。

### 验收

- 成功后源仓工作区干净，本机 `.version` 已更新。
- 无远端时不报成已推送。

## 5. bootstrap

在新环境或项目里确保全局 skills 可用。必须幂等、可离线降级。依赖 activate。源仓脚本可按需生成。

### 输入

| 参数 | 含义 |
|---|---|
| `[profile]` | 显式指定则用它 |
| `--force` | 忽略版本一致，强制刷新 |
| `--help` | 打印用法后退出 |

未指定 profile 时：已有 `~/.agents/.personal-agents-profile` 则沿用；否则用 `cloud`。**已有本机 profile 不得被项目自举降级。**

### 定位源仓

按顺序取第一个看起来像源仓的目录（存在 `profiles.json` 或 `skills/`）：

1. 环境变量 `AGENTS_REPO` 或 `PERSONAL_AGENTS_DIR`
2. 从 `~/.agents/skills/` 里已有链接反推源仓根
3. 调用方提供的额外候选路径（本机开发仓、云端挂载点等，由生成时按环境写入，不写进本契约）
4. 受管缓存目录 `~/.cache/<agents-repo-id>`

找到源仓后，若当前系统没有可运行的 activate 入口，且该目录可写：按本契约生成 `activate` / `sync` / `bootstrap`，再继续。只读且缺入口：改用可写缓存目录；缓存也没有则浅克隆到缓存后再生成。

克隆地址优先读 `AGENTS_REPO_URL` / `PERSONAL_AGENTS_URL`；生成物可写入当前环境已知的默认远端。token 只走环境变量。

只有受管缓存目录允许自动 `fetch` + `reset --hard`。本地开发仓和只读挂载仓禁止 reset。

### 流程

1. 源仓不存在：浅克隆到可写目标目录。优先已登录的 `gh`；否则 `git clone`。私有仓若只有 token 环境变量，克隆 URL 使用该 token，不把 token 写入文件。若缺脚本则生成。然后 activate（带 `--link-claude`）。
2. 源仓已存在：用本地 short SHA 与 `~/.agents/skills/.version` 比较。
   - 受管缓存：再比远端默认分支 SHA。profile、本地 SHA、远端 SHA（远端不可达则忽略远端）都一致，且未 `--force` → 打印跳过并退出。
   - 受管缓存需要更新时：`fetch --depth=1` 后 `reset --hard` 到远端默认分支；拉取失败则沿用缓存并警告。
   - 非受管仓：profile 与本地 SHA、`.version` 一致且未 `--force` → 跳过；否则只 activate，不改仓内容。非 git 仓或尚无 commit 时，本地 SHA 与 `.version` 都按 `unknown` 比较。
3. 需要变更时跑 activate，打印 `profile`、`.version`、源仓路径。

### 项目接入

初始化某个业务仓时，由本 skill 生成，不手写变体：

1. 生成项目 skill `<repo>/.agents/skills/bootstrap-skills/SKILL.md`。`name` 必须是 `bootstrap-skills`。`description` 只写执行自举，并与本 skill 的「生成」触发词错开。
2. 把本节 bootstrap 流程写成该 skill 可独立执行的步骤，包括：定位/克隆源仓、缺脚本则按本契约生成、activate、版本一致则跳过、已有 profile 不降级、离线则停止并沿用项目现有文件。步骤里不要写“去读 skill-maintenance/references”。
3. `AGENTS.md` 不存在则新建；已存在则只补上或改写自举行，其余内容不动。自举行必须写死执行动作，例如：`~/.agents/skills/.version` 不存在，或需要同步最新 skills 时，立即读取并执行 `.agents/skills/bootstrap-skills/SKILL.md`；离线则直接遵循本文件与 `.agents/skills/`。
4. 项目专属 skill 只留在该仓 `.agents/skills/`，不写入 `~/.agents/skills/`。`bootstrap-skills` 与 `AGENTS.md` 自举行需要提交进项目仓，云端才能自举。

### 验收

- 本机已有环境再跑：跳过，profile 不变。
- 只读挂载仓能 activate；若只读且缺脚本，改走可写缓存，不因写仓失败而中断。
- 版本一致时不 fetch。
- 按 `AGENTS.md` 的写死动作执行 `bootstrap-skills` 后，全局 skills 可用。

## 6. 按需体检

不建常驻校验脚本。按下面检查项直接核对；需要批量扫描时，再按当前系统临时生成一次性命令，用完即弃。

### 范围

先定位源仓 `skills/`：环境变量 `AGENTS_REPO`，否则从 `~/.agents/skills/` 里已有链接反推。

扫描这些根目录，跳过名字以 `.` 开头的项：

- 源仓下每个分组目录（找不到源仓时，退回扫描 `~/.agents/skills/`）
- 当前项目的 `.agents/skills/`（若存在）

每个 skill 是一个目录，入口文件必须是 `SKILL.md`。

### 检查项

对每个 skill 目录：

1. 缺少 `SKILL.md` → 报缺文件，停止检查该目录。
2. frontmatter 的 `name` 为空，或不等于目录名 → 报 name 异常。
3. 缺少 `description` → 报缺字段。
4. `description` 去掉引号后明显偏长（参考：超过约 140 字）→ 报偏长。这是提示，不是硬失败。
5. **同一作用域内**重名（全局分组之间算同一作用域；项目内算另一作用域）。全局与项目同名不算重名，项目版优先。
6. 正文相对链接（忽略代码块、`http`/`https`、`~`、绝对路径、锚点、`mailto:`）指向的文件不存在 → 报死链。相对路径按该 skill 目录解析。
7. 正文疑似写死行号（如 `#L12`、`file.py:34`）→ 报提示。IP:端口、版本号不算行号，需人工排除误报。

对本机 `~/.agents/skills/`：

8. 链接存在但目标不存在 → 报悬空链接。
9. 不是链接、却是真实目录 → 报未入库游离目录。点文件和状态文件（如 `.version`）忽略。项目自举 skill 只应出现在项目 `.agents/skills/`。

人工补查：

10. `~/.claude/skills` 若存在，应指向 `~/.agents/skills`。
11. 抽查 `description` 是否一句多命中，尤其是升级/SSH/发版这类近义 skill，以及 `skill-maintenance` 与 `bootstrap-skills`。

### 输出

逐条打印问题，最后给出扫描到的 skill 数量。没有问题也要明确说检查完成。

发现问题先修再同步；误报在答复里说明，不为此改 skill。
