---
name: skill-maintenance
description: Route skills across local and cloud. Init/maintain/audit SKILL.md. Generate bootstrap-skills; that skill executes.
---

# Skill Maintenance Guidelines (General)

Write only cross-project methods and criteria; for repo-specific conventions, see the project's `AGENTS.md` / docs index. Do not create duplicate skills with the same name (if the differences are substantial, the project version should describe only the differences and link back to this file).

For day-to-day skill edits, read only this file. For initialization, switching systems, generating scripts, or project bootstrap, read [references/toolchain.md](references/toolchain.md). When checking groups, discovery surfaces, or running an audit, read [references/governance.md](references/governance.md).

Edit global skills only in the Git repo `<agents-repo>`; never create real directories in `~/.agents/skills/`. Project skills live only in `<repo>/.agents/skills/`; on name conflicts, the project version wins. After changing global skills, run the Git repo's sync entry point.

If the user is new, or the setup is not initialized (no `<agents-repo>`, `profiles.json`, `scripts/`, or `~/.agents/skills/.version`), read [references/toolchain.md](references/toolchain.md) and follow first-time initialization. Do not assume an existing layout.

## 1. Should it be a skill?

Run the filter: can it be derived just by reading code/comments/git log? If yes, do not write it. If not, classify it by type:
- Hard rules/boundaries needed on every task -> `AGENTS.md` (always loaded)
- System principles, architecture why, conventions, gotchas -> docs (`docs/` or `ai_refs/`)
- High-frequency workflows with fixed steps or easy-to-miss points -> **skill** (do not write for one-off tasks)

## 2. Where: global Git repo vs project

- **Global and general** -> `<agents-repo>/skills/<group>/<kebab>/SKILL.md`:
  - `common/`: all environments (local + Linux + cloud)
  - `local-macos/`: only local macOS desktop, LAN, proxy, and local releases
  - `work/`: only company intranet and company workflows
  - `cloud/`: only cloud sandboxes and remote environments
- **Local compatibility**: to share skills with Claude Code, point `~/.claude/skills` to `~/.agents/skills`; do not maintain two copies.
- **Project-specific** -> `<repo>/.agents/skills/<kebab>/SKILL.md`. Put bundled scripts in the same directory and reference them by relative path.
- **Red lines**: API keys, tokens, cookies, passwords, and plaintext intranet credentials must never be committed (use environment variables or `~/.config/`).
- **Private repos**: supported. If clone, pull, or push fails due to missing auth or permission, stop and report the missing setup; do not retry blindly or switch repos. Per-environment setup is in "Private repo access" in [references/toolchain.md](references/toolchain.md).

## 3. Writing and anti-rot

- **Naming**: directory name = frontmatter `name` (kebab-case).
- **`description`** (always loaded into context; shorter is better, aim for <= 120 characters): state only "what it does + core triggers + mutually exclusive boundaries"; keep aliases or symptom words the model cannot guess (such as `gitc`, `eARC 无声`, `GLIBC 报错`), do not pile on synonyms, do not spoil body steps, and avoid routing overlap.
- **Body**: one-sentence goal -> prerequisites/prohibitions -> steps -> Checklist -> related entry points; split large references into `references/` for on-demand reading; do not repeat `AGENTS.md` or existing docs.
- **Anti-rot**: do not hard-code line numbers or volatile paths/versions (if unavoidable, mark "subject to code"); use relative paths when referencing docs; after major refactors, run a real task to check for rot and delete stale steps.

## 4. Daily maintenance

1. **Read before editing**: check `<agents-repo>/skills/*`, the project's `.agents/skills`, and `AGENTS.md` first; prefer editing or merging existing skills to avoid multiple copies on the same topic.
2. **Check routing and references**: tune `description` to avoid one phrase hitting multiple skills; after renaming/moving/deleting, grep the whole repo and update all references; when something conflicts with code, treat code as truth and confirm before changing.
3. **Sync**: after global changes, run the Git repo's sync entry point. If pull or push fails because a private repo lacks authentication or permission, stop and report the missing auth setup; do not retry blindly or change the remote.
4. **Initialization and bootstrap**: read [references/toolchain.md](references/toolchain.md) when the setup is not initialized, the Git repo lacks scripts, existing scripts cannot run on the current system, a new environment is being enabled for the first time, or a project needs bootstrap onboarding.
5. **On-demand audit**: after changes, read the audit section of [references/governance.md](references/governance.md) and check against its items.
6. **Brief update notice**: after updating and syncing a skill, tell the user in a short reply (2–4 lines): which skill changed, the core rule change, and the commit/sync result (commit hash, pushed or failure). Do not paste the full diff or a long changelog unless asked.

## 5. Checklist

- [ ] Ownership and group are correct, no sensitive information is committed, and `AGENTS.md` / docs are not repeated.
- [ ] Directory name = `name`; `description` is concise with no routing conflicts; the body has steps/red lines and no hard-coded line numbers.
- [ ] After moves/renames/deletions, all references across the repo are updated; code conflicts are confirmed with code as truth.
- [ ] Git repo sync has been run; the audit passes; changes are committed and pushed.
- [ ] A brief update notice was given to the user (skill name, core change, commit/sync status).
