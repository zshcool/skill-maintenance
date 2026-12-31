# skill-maintenance

维护 Agent Skill 的通用规范：判断该不该写、放哪、怎么写，以及同步、自举和体检。

日常改 skill 读 `skills/skill-maintenance/SKILL.md`。初始化、换系统、生成脚本/项目自举 skill 或体检时，再读同目录下的 `references/toolchain.md`。

## 安装

```bash
# 通用 CLI
npx skills add zshcool/skill-maintenance --skill skill-maintenance

# GitHub CLI
gh skill install zshcool/skill-maintenance skill-maintenance

# 手动：装到本机全局目录
git clone https://github.com/zshcool/skill-maintenance.git
cp -R skill-maintenance/skills/skill-maintenance ~/.agents/skills/
```

装到当前项目时，把整个 `skills/skill-maintenance/` 目录放到 `.agents/skills/skill-maintenance/`。

## 首次自举

本仓分享的是 skill 契约。装好后若 `<agents-repo>/scripts/` 还没有当前系统能跑的入口，按 `references/toolchain.md` 按需生成。给业务仓接入时，生成项目 skill `.agents/skills/bootstrap-skills/`，并在 `AGENTS.md` 写死：立即读取并执行该 `SKILL.md`。

## 目录

```text
skills/skill-maintenance/
├── SKILL.md                 # 日常维护规范
└── references/toolchain.md  # 初始化、生成脚本与体检契约
```

## 许可

MIT
