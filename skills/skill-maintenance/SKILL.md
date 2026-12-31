---
name: skill-maintenance
description: Initialize/maintain/refactor/migrate/audit Agent Skills; generate bootstrap-skills. Use for .agents/skills or SKILL.md governance.
---

# Skill Maintenance Guidelines (General)

Write only cross-project methods and criteria; for repo-specific conventions, see the project's `AGENTS.md` / docs index. Do not create duplicate skills with the same name (if the differences are substantial, the project version should describe only the differences and link back to this file).

For day-to-day skill edits, read only this file. For initialization, switching systems, generating scripts, or project bootstrap, read [references/toolchain.md](references/toolchain.md). When checking groups, discovery surfaces, or running an audit, read [references/governance.md](references/governance.md).

Edit global skills only in the Git repo `<agents-repo>`; never create real directories in `~/.agents/skills/`. Project skills live only in `<repo>/.agents/skills/`; on name conflicts, the project version wins. After changing global skills, run the Git repo's sync entry point.

## 0. First-time initialization (AI-guided)

If the user is new, or the setup is not initialized (no `<agents-repo>`, `profiles.json`, `scripts/`, or `~/.agents/skills/.version`), guide the user through initialization instead of assuming an existing layout:

1. **Inspect first without writing**: check `AGENTS_REPO` / `PERSONAL_AGENTS_DIR`, existing links under `~/.agents/skills/`, the current repo for `profiles.json` / `skills/` / `scripts/`, and where this skill is installed. Summarize what you found.
2. **Read [references/toolchain.md](references/toolchain.md) in full** before generating or editing scripts. For private repos, follow its "Private repo access" section.
3. **Ask only what cannot be inferred**:
   - Use a new Git repo, an existing repo, or the current repo?
   - Which environments / profiles are needed (`mac-work`, `mac-personal`, `linux-work`, `cloud`, etc.)?
   - Which existing skills belong to which group, and does any project need bootstrap onboarding?
   - Git remote and private-repo auth if cloud or sync is needed.
4. **Create the minimal layout**:
   - `<agents-repo>/profiles.json` with the needed profiles (at least a `cloud` profile if cloud will be used)
   - `<agents-repo>/skills/<group>/<kebab>/SKILL.md` and `rules/<group>/` as needed
   - generate `scripts/activate`, `scripts/sync`, and `scripts/bootstrap` per `toolchain.md` for the current runtime; install no dependencies
   - commit the `<agents-repo>/.agents/skills/` cloud manifest when a `cloud` profile exists
5. **Verify before declaring done**: run `activate --list`, then `activate <profile>` (or `--dry-run` first) and the `bootstrap` skip path; confirm `~/.agents/skills/<name>` links point to the Git repo, `~/.agents/.personal-agents-profile` is written, and `.version` equals the Git repo short SHA. Report the final profile, Git repo path, `.version`, and next step.
6. **Never commit secrets**; keep tokens, cookies, and keys in environment variables or credential stores. If auth fails, report the missing auth setup instead of retrying blindly.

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
- **Private repo auth**: private repos are supported, but tokens and credentials must never be committed. If clone, pull, or push fails due to missing auth or read permission (for example `401`/`403`, `Permission denied`, `could not read Username`, or `Repository not found` on a private repo), stop and clearly report which auth is missing (logged-in `gh`, `GH_TOKEN`/`GITHUB_TOKEN`, git credential helper, or SSH key); do not retry blindly or silently switch repos. See "Private repo access" in [references/toolchain.md](references/toolchain.md) for per-environment setup.

## 3. Writing and anti-rot

- **Naming**: directory name = frontmatter `name` (kebab-case).
- **`description`** (always loaded into context; shorter is better, aim for <= 120 characters): state only "what it does + core triggers + mutually exclusive boundaries"; keep aliases or symptom words the model cannot guess (such as `gitc`, `eARC 无声`, `GLIBC 报错`), do not pile on synonyms, do not spoil body steps, and avoid routing overlap.
- **Body**: one-sentence goal -> prerequisites/prohibitions -> steps -> Checklist -> related entry points; split large references into `references/` for on-demand reading; do not repeat `AGENTS.md` or existing docs.
- **Anti-rot**: do not hard-code line numbers or volatile paths/versions (if unavoidable, mark "subject to code"); use relative paths when referencing docs; after major refactors, run a real task to check for rot and delete stale steps.

## 4. Daily maintenance

1. **Read before editing**: check `<agents-repo>/skills/*`, the project's `.agents/skills`, and `AGENTS.md` first; prefer editing or merging existing skills to avoid multiple copies on the same topic.
2. **Check routing and references**: tune `description` to avoid one phrase hitting multiple skills; after renaming/moving/deleting, grep the whole repo and update all references; when something conflicts with code, treat code as truth and confirm before changing.
3. **Sync**: after global changes, run the Git repo's sync entry point. If pull or push fails because a private repo lacks authentication or permission, stop and report the missing auth setup; do not retry blindly or change the remote.
4. **Initialization and bootstrap**: read [references/toolchain.md](references/toolchain.md) only when the Git repo lacks scripts, existing scripts cannot run on the current system, a new environment is being enabled for the first time, or a project needs bootstrap onboarding.
5. **On-demand audit**: after changes, read the audit section of [references/governance.md](references/governance.md) and check against its items.

## 5. Checklist

- [ ] Ownership and group are correct, no sensitive information is committed, and `AGENTS.md` / docs are not repeated.
- [ ] Directory name = `name`; `description` is concise with no routing conflicts; the body has steps/red lines and no hard-coded line numbers.
- [ ] After moves/renames/deletions, all references across the repo are updated; code conflicts are confirmed with code as truth.
- [ ] Git repo sync has been run; the audit passes; changes are committed and pushed.
