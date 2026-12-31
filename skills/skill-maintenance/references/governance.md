# 治理与体检

本文件是 [SKILL.md](../SKILL.md) 的按需附录。日常改 skill 只读 SKILL.md。核对分组、发现面、本地与云端差异，或改完后体检时，再读本文件。生成脚本、activate / sync / bootstrap 契约见 [toolchain.md](toolchain.md)。

## 1. 治理边界

1. **源仓是真源**：`<agents-repo>`（可由 `~/.agents/skills/` 链接反推，或由 `AGENTS_REPO` 指定）按环境分组存放全局 skill。不在 `~/.agents/skills/` 里建真实目录。
2. **activate 负责安装**：按 `profiles.json` 把对应分组装到 `~/.agents/skills/`，并写入 `.version`（Git short SHA）。
3. **sync 负责同步**：改完后刷新本机安装、提交并推送。
4. **bootstrap 负责自举**：新环境或项目接入时拉齐全局 skill；`.version` 一致则跳过，已有 profile 不降级。
5. **项目 skill 隔离**：只放 `<repo>/.agents/skills/`，不写进全局目录；同名时项目版优先。

对外分享以本 skill、本文件与 [toolchain.md](toolchain.md) 为准。本 skill 负责生成项目自举；项目里的 `bootstrap-skills` 负责执行，运行时不回读本目录。

## 2. 发现面

| 发现面 | 路径 | 看见什么 |
|---|---|---|
| 本地 | `~/.agents/skills/` | 当前 profile 选出的分组 |
| 云端 | 源仓 `.agents/skills/` | 固定 `common` + `cloud`，不跟本机 profile 走 |
| 项目 | `<repo>/.agents/skills/` | 仅该项目自己的 skill |

常见 profile：

- `mac-work`：`common` + `local-macos` + `work` + `cloud`
- `mac-personal`：`common` + `local-macos`
- `linux-work`：`common` + `work`
- `cloud`：`common` + `cloud`

云端挂载源仓后，按仓内 `.agents/skills/` 这份清单加载。该清单由 activate 维护成相对链接。

## 3. 按需体检

不建常驻校验脚本。按下面检查项直接核对；需要批量扫描时，再按当前系统临时生成一次性命令，用完即弃。

### 范围

先定位源仓 `skills/`：环境变量 `AGENTS_REPO`，否则从 `~/.agents/skills/` 里已有链接反推。

扫描这些根目录，跳过名字以 `.` 开头的项：

- 源仓下每个分组目录（找不到源仓时，退回扫描 `~/.agents/skills/`）
- 当前项目的 `.agents/skills/`（若存在）

每个 skill 是一个目录，入口文件必须是 `SKILL.md`。扫描分组目录时：条目自身有 `SKILL.md` 就用它；没有则向下一层找，若下一层仍是容器再向下一层找。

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
