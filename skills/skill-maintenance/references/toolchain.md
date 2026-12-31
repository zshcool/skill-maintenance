# Toolchain Contract

This file is the on-demand appendix to [SKILL.md](../SKILL.md). For day-to-day skill edits, read only SKILL.md. Read this file only for initialization, switching systems, generating scripts, or project bootstrap skills. When generating, read activate / sync / bootstrap / project onboarding in full at once; do not piece them together by guessing. For groups, discovery surfaces, and audits, see [governance.md](governance.md).

`activate` / `sync` / `bootstrap` are environment-generated artifacts: when an entry point is missing or cannot run on the current system, generate it per this contract, preferring scripts the environment can already execute directly, and never install dependencies to implement them; place them in `<agents-repo>/scripts/` and reuse them. Do not hand-write variants or copy scripts from another OS directly. If an entry point already exists, runs directly on the current system, and satisfies the contract, reuse it directly.

This skill generates scripts; the project's `bootstrap-skills` runs bootstrap. The generated `bootstrap-skills` includes complete steps and does not read this file again at runtime. When onboarding a project, hard-code the action in `<repo>/AGENTS.md`: when uninitialized (`~/.agents/skills/.version` does not exist) or when the latest skills need syncing, immediately read and execute `.agents/skills/bootstrap-skills/SKILL.md`; when offline, follow `AGENTS.md` and `.agents/skills/` directly.

## 0. First-time initialization (AI-guided)

If the user is new, or the setup is not initialized (no `<agents-repo>`, `profiles.json`, `scripts/`, or `~/.agents/skills/.version`), guide the user through initialization instead of assuming an existing layout:

1. **Inspect first without writing**: check `AGENTS_REPO` / `PERSONAL_AGENTS_DIR`, existing links under `~/.agents/skills/`, the current repo for `profiles.json` / `skills/` / `scripts/`, and where this skill is installed. Summarize what you found.
2. **Read this file in full** before generating or editing scripts. For private repos, follow "Private repo access" below.
3. **Ask only what cannot be inferred**:
   - Use a new Git repo, an existing repo, or the current repo?
   - Which environments / profiles are needed (`mac-work`, `mac-personal`, `linux-work`, `cloud`, etc.)?
   - Which existing skills belong to which group, and does any project need bootstrap onboarding?
   - Git remote and private-repo auth if cloud or sync is needed.
4. **Create the minimal layout**:
   - `<agents-repo>/profiles.json` with the needed profiles (at least a `cloud` profile if cloud will be used)
   - `<agents-repo>/skills/<group>/<kebab>/SKILL.md` and `rules/<group>/` as needed
   - generate `scripts/activate`, `scripts/sync`, and `scripts/bootstrap` per this contract for the current runtime; install no dependencies
   - commit the `<agents-repo>/.agents/skills/` cloud manifest when a `cloud` profile exists
5. **Verify before declaring done**: run `activate --list`, then `activate <profile>` (or `--dry-run` first) and the `bootstrap` skip path; confirm `~/.agents/skills/<name>` links point to the Git repo, `~/.agents/.personal-agents-profile` is written, and `.version` equals the Git repo short SHA. Report the final profile, Git repo path, `.version`, and next step.
6. **Never commit secrets**; keep tokens, cookies, and keys in environment variables or credential stores. If auth fails, report the missing auth setup instead of retrying blindly.

The profile state file is named `~/.agents/.personal-agents-profile` for compatibility with existing installs. It is a historical filename, not a requirement that the Git repo be named `personal-agents`.

## 1. When to generate

1. Determine the current runtime: `darwin` / `linux` / `windows`. Treat WSL and Git Bash sessions as `linux`.
2. Locate `<agents-repo>` first, then check whether `<agents-repo>/scripts/` already has an entry point that runs directly on the current system:
   - Exists and satisfies the matching contract -> **reuse, do not rewrite**.
   - Missing, cannot run directly in the current environment, or does not satisfy the contract -> generate per the rules below. Use only interpreters already runnable in the environment; do not install dependencies to implement them.
3. After generating, verify immediately: `--list` or `--help`, one activate, and one bootstrap skip path. If anything fails, fix the generated output, not the contract.

## 2. Generation rules

- **Prefer scripts the environment can already execute directly**. Probe locally available `bash` / `sh`, `python3`, PowerShell, etc., and choose an implementation that runs without extra installation.
- If an existing entry point runs directly on the current system and satisfies the contract, continue reusing it; do not rewrite it for language preference.
- Do not install Python, bash, Node, package managers, or other dependencies to generate or run these scripts. If an interpreter is missing, use another executable approach already available in the environment; if none exists, stop and explain what is missing.
- On Unix, prefer shell when a usable shell exists; on native Windows, prefer the available PowerShell. Do not give a shell script to an environment that cannot execute it.
- Only use a Python 3 standard-library implementation when the current environment already has the corresponding interpreter. Cross-platform needs alone are not a reason to install dependencies.
- Fixed logical names: `activate` / `sync` / `bootstrap`; extension follows the chosen runtime (`.sh`, `.py`, or `.ps1`).
- Have a working `activate` first, then generate `sync` and `bootstrap`.
- The project bootstrap entry is a skill: `<repo>/.agents/skills/bootstrap-skills/SKILL.md`. Write clear execution logic; cross-environment scripts are not required.
- `AGENTS.md` must hard-code the action: immediately read and execute `.agents/skills/bootstrap-skills/SKILL.md`. Do not only write "use bootstrap-skills" without an action.
- Links: try symlink / junction first; if that fails, copy, and refresh as a "managed copy" on later activate runs. Treat Windows without Developer Mode as copy mode.
- Managed copy: write `.managed-from` (one line with the source path) into the skill directory; for rule files, record the source path in `~/.agents/rules/.managed-from.json`. activate manages only links pointing into this repo's `skills/` and `rules/`, and copies carrying those markers.
- `<agents-repo-id>` defaults to the Git repo directory name; the cache directory is `~/.cache/<agents-repo-id>`.
- Always use the current user's home directory and repo-relative paths; never hard-code absolute paths from a specific machine.
- Never write secrets, tokens, or cookies into scripts or skills; private repo auth reads only environment variables (such as `GH_TOKEN` / `GITHUB_TOKEN`) or an already logged-in `gh`.

## 3. activate

Install skills / rules from the specified profile in `<agents-repo>` into the local user directory, and record the current profile and version. Must be idempotent.

### Inputs

| Argument | Meaning |
|---|---|
| `<profile>` | A name from `profiles.json` |
| `--list` / `--help` | List available profiles and exit; `--help` must also list profiles |
| `--dry-run` | Only print changes that would be made |
| `--link-claude` | If `~/.claude/` exists and `~/.claude/skills` does not, link it to `~/.agents/skills` |

Unknown profile -> non-zero exit.

### Read

- `<agents-repo>/profiles.json`: each profile has `skill_groups` and `rule_groups`.
- `<agents-repo>/skills/<group>/`: each entry is a directory. First check whether that directory has `SKILL.md`; if not, look one level down for directories with `SKILL.md`. If that level is still a container (for example the share repo's `skills/`), look one level further. The directory found is the skill root.
- The group entry name is the install name. An entry must resolve to exactly one skill root; multiple roots -> error and exit.
- `<agents-repo>/rules/<group>/`: each rule is a file.
- Skip entries whose names start with `.`.

### Write

| Path | Content |
|---|---|
| `~/.agents/skills/<name>` | Points to the matching skill directory in the Git repo (or a managed copy) |
| `~/.agents/rules/<name>` | Points to the matching rule file in the Git repo (or a managed copy) |
| `<agents-repo>/.agents/skills/<name>` | Only when the repo is writable and a `cloud` profile exists: relative link to that skill root, so the cloud discovers only `common` + `cloud`. The skill root may be one level below the group entry |
| `~/.agents/.personal-agents-profile` | Current profile name, one line. Historical filename kept for existing installs; the Git repo does not need to be named `personal-agents` |
| `~/.agents/skills/.version` | `git rev-parse --short HEAD`; write `unknown` on failure |
| `~/.agents/skills/.src_path` | Canonical absolute path to the `<agents-repo>` Git repo root, one line |

### Behavior

1. Within the same profile, duplicate skill or rule names across different groups -> error and exit.
2. Missing group directory -> warn and skip that group.
3. Manage only links/copies that point into this repo's `skills/` or `rules/`. Delete managed items no longer in the target set, or whose target has changed.
4. There is already a **non-managed** entity at the target -> warn and do not overwrite.
5. The target is already the correct link -> leave it unchanged.
6. `--dry-run` does not create directories, write state files, or change links.
7. When `~/.claude/` exists, check `~/.claude/skills`: if it points to `~/.agents/skills`, pass; if it does not exist, hint, and create it only with `--link-claude`; if it points elsewhere, warn.
8. When the repo is read-only, skip writing `<agents-repo>/.agents/skills/`.
9. Write the resolved Git repo root (canonical absolute path) to `~/.agents/skills/.src_path`; do not write it in `--dry-run`.

### Acceptance

- Running again produces the same result.
- `--list` lists every profile in `profiles.json`.
- `.version` matches the Git repo short SHA (when the repo is a Git repo with at least one commit); otherwise it is `unknown`.
- `.src_path` contains the absolute path of the resolved Git repo root.
- Project-specific skills are not written into `~/.agents/skills/`.

## 4. sync

Commit local changes in `<agents-repo>`, pull from remote, push, and refresh the local installation before and after. Must be repeatable. Depends on activate.

### Inputs

- Optional commit message; defaults to a chore message.
- Run at the Git repo root.

### Steps

1. If `~/.agents/.personal-agents-profile` has a non-empty profile, run activate once first.
2. Working tree has changes: stage all changes and commit. Use the passed message.
3. `origin` configured:
   1. `git pull --rebase`
   2. Run activate again (handle remote additions/deletions)
   3. If activate changed files in the repo (for example the cloud `.agents/skills/` manifest), commit once more
   4. `git push`
4. No `origin`: skip pull/push and state so explicitly.

### Prohibitions

- Do not `push --force`, do not change git config, do not skip hooks.
- If pull --rebase fails, stop and leave conflicts for the user; do not choose sides automatically.
- If pull or push fails because of missing repo auth or permission (401/403, `Permission denied`, `could not read Username`, or `Repository not found` on a private repo), stop and clearly report the repo URL and missing auth setup (`gh auth login`, token env, credential helper, or SSH key); do not retry in a loop or change the remote.
- Do not commit local state files from `~/.agents/` into the Git repo.

### Acceptance

- On success, the Git repo working tree is clean and the local `.version` is updated.
- With no remote, do not report as pushed.

## 5. bootstrap

Ensure global skills are available in a new environment or project. Must be idempotent and support offline degradation. Depends on activate. Git repo scripts may be generated on demand.

### Inputs

| Argument | Meaning |
|---|---|
| `[profile]` | Use it if explicitly specified |
| `--force` | Ignore a matching version and force a refresh |
| `--help` | Print usage and exit |

When profile is unspecified: keep an existing `~/.agents/.personal-agents-profile`; otherwise use `cloud`. **An existing local profile must never be downgraded by project bootstrap.**

### Locating the Git repo

Take the first directory that looks like a Git repo (has `profiles.json` or `skills/`) in this order:

1. Environment variable `AGENTS_REPO` or `PERSONAL_AGENTS_DIR`
2. `~/.agents/skills/.src_path`: use only if the recorded path exists and looks like a Git repo (has `profiles.json` or `skills/`); ignore stale paths
3. Infer the Git repo root from existing links in `~/.agents/skills/`. If the skill root is one level below the group entry, walk up parent directories to find the Git repo root containing `profiles.json` or `skills/`; do not assume the source root is exactly two levels above the skill root
4. Extra candidate paths supplied by the caller (local dev repo, cloud mount point, etc., written by the generator for the environment; not part of this contract)
5. Managed cache directory `~/.cache/<agents-repo-id>`

After finding a valid Git repo, record its canonical absolute path in `~/.agents/skills/.src_path` (bootstrap may refresh this hint even when it later skips activation).

After finding the Git repo, if the current system has no runnable activate entry point and that directory is writable: generate `activate` / `sync` / `bootstrap` per this contract, then continue. If read-only and missing entry points: switch to a writable cache directory; if there is no cache either, shallow-clone into the cache and generate there.

Clone URLs prefer `AGENTS_REPO_URL` / `PERSONAL_AGENTS_URL`; generated output may include a default remote known in the current environment. Tokens come only from environment variables.

Only the managed cache directory may automatically `fetch` + `reset --hard`. Local dev repos and read-only mounts must never be reset.

### Private repo access

The Git repo may be private. Never commit tokens, cookies, or keys, and never write tokens into scripts or skills; pass them through environment variables or a credential store.

- The machine running `sync` needs non-interactive push access: an SSH key loaded in ssh-agent/Keychain, `gh auth login` + `gh auth setup-git`, or a git credential helper.
- A cloud environment needs read access. A read-only mounted repo needs no clone auth; if bootstrap must clone or fetch, provide one of: authenticated `gh` (`gh auth login` or `GH_TOKEN` / `GITHUB_TOKEN` with read access), a git credential helper / HTTPS credential usable by plain `git clone`, or an SSH key trusted by GitHub with `known_hosts` configured.
- If auth fails (401/403, `Permission denied`, `could not read Username`, or `Repository not found` on a private repo), stop and report the repo URL and missing auth setup instead of retrying blindly or switching repos. An already mounted repo or existing cache may still work offline; a fresh cloud environment cannot bootstrap without read access.

### Flow

1. Git repo does not exist: shallow-clone into the writable target directory. Prefer logged-in `gh`; otherwise `git clone`. For a private repo with only a token env var, use that token in the clone URL without writing the token to a file. If clone or fetch fails due to missing auth, follow "Private repo access" above; do not retry in a loop or print tokens. Generate missing scripts. Then activate (with `--link-claude`).
2. Git repo exists: compare local short SHA with `~/.agents/skills/.version`.
   - Managed cache: also compare with the remote default branch SHA. If profile, local SHA, and remote SHA (ignore remote when unreachable) all match, and `--force` is not set -> print skip and exit.
   - Managed cache needs update: `fetch --depth=1` then `reset --hard` to the remote default branch; if fetch fails, keep using the cache and warn.
   - Non-managed repo: if profile and local SHA match `.version` and `--force` is not set -> skip; otherwise only activate, do not modify repo contents. For a non-git repo or one with no commits yet, compare local SHA and `.version` as `unknown`.
3. When changes are needed, run activate (which writes `.src_path`, `.version`, and profile) and print `profile`, `.version`, and the Git repo path.

### Project onboarding

Generate via this skill when initializing a business repo; do not hand-write variants:

1. Generate project skill `<repo>/.agents/skills/bootstrap-skills/SKILL.md`. `name` must be `bootstrap-skills`. `description` only writes that it runs bootstrap, and its trigger words must not overlap this skill's "generate" triggers.
2. Write the bootstrap flow from this section as standalone steps this skill can execute, including: locate/clone the Git repo, generate missing scripts per this contract (prefer scripts the current environment can already execute; do not install dependencies), activate, skip when version matches, never downgrade an existing profile, stop offline and keep using existing project files. Steps must not say "read skill-maintenance/references".
3. If `AGENTS.md` does not exist, create it; if it exists, only add or rewrite the bootstrap line, leaving everything else untouched. The bootstrap line must hard-code the action, for example: when `~/.agents/skills/.version` does not exist or the latest skills need syncing, immediately read and execute `.agents/skills/bootstrap-skills/SKILL.md`; when offline, follow this file and `.agents/skills/` directly.
4. Project-specific skills stay only in that repo's `.agents/skills/`, never in `~/.agents/skills/`. `bootstrap-skills` and the bootstrap line in `AGENTS.md` must be committed to the project repo so the cloud can bootstrap.

### Acceptance

- Run again in an already configured local environment: skip, profile unchanged.
- `.src_path` points to the resolved Git repo root after bootstrap.
- A read-only mounted repo can still activate; if read-only and missing scripts, switch to the writable cache and do not abort because the repo is not writable.
- Do not fetch when version matches.
- After executing `bootstrap-skills` per the hard-coded action in `AGENTS.md`, global skills are available.
