# Governance and Audits

This file is the on-demand appendix to [SKILL.md](../SKILL.md). For day-to-day skill edits, read only SKILL.md. Read this file when checking groups, discovery surfaces, local vs cloud differences, or auditing after changes. See [toolchain.md](toolchain.md) for script generation and the activate / sync / bootstrap contracts.

## 1. Governance boundaries

1. **The Git repo is the source of truth**: `<agents-repo>` (can be inferred from links in `~/.agents/skills/`, or specified by `AGENTS_REPO`) stores global skills grouped by environment. Do not create real directories in `~/.agents/skills/`.
2. **activate handles installation**: installs the groups selected by `profiles.json` into `~/.agents/skills/`, and writes `.src_path` (Git repo root) and `.version` (Git short SHA).
3. **sync handles synchronization**: after changes, refresh the local installation, commit, and push.
4. **bootstrap handles bootstrapping**: aligns global skills in a new environment or when onboarding a project; skips when `.version` and profile match; never downgrades an existing profile.
5. **Project skills are isolated**: keep them only in `<repo>/.agents/skills/`, not in the global directory; on name conflicts, the project version wins.

External sharing is governed by this skill, this file, and [toolchain.md](toolchain.md). This skill generates project bootstrap; the project's `bootstrap-skills` executes it and does not read back this directory at runtime.

## 2. Discovery surfaces

| Discovery surface | Path | What it sees |
|---|---|---|
| Local | `~/.agents/skills/` | Groups selected by the current profile |
| Cloud | Git repo `.agents/skills/` | Fixed `common` + `cloud`, does not follow the local profile |
| Project | `<repo>/.agents/skills/` | Only that project's own skills |

Common profiles:

- `mac-work`: `common` + `local-macos` + `work` + `cloud`
- `mac-personal`: `common` + `local-macos`
- `linux-work`: `common` + `work`
- `cloud`: `common` + `cloud`

After the cloud mounts the Git repo, it loads skills from the repo's `.agents/skills/` manifest. `activate` maintains this manifest as relative links.

## 3. On-demand audit

Do not create a permanent validation script. Check directly against the items below; for batch scans, generate a one-off command for the current system and discard it after use.

### Scope

Locate the Git repo's `skills/` first: use the `AGENTS_REPO` environment variable, otherwise infer it from existing links in `~/.agents/skills/`.

Scan these roots, skipping entries whose names start with `.`:

- Each group directory under the Git repo (if the Git repo cannot be found, fall back to scanning `~/.agents/skills/`)
- The current project's `.agents/skills/` (if present)

Each skill is a directory whose entry file must be `SKILL.md`. When scanning a group directory: if the entry itself has `SKILL.md`, use it; otherwise look one level down; if that level is still a container, look one more level down.

### Checks

For each skill directory:

1. Missing `SKILL.md` -> report missing file and stop checking that directory.
2. Frontmatter `name` is empty or does not equal the directory name -> report invalid name.
3. Missing `description` -> report missing field.
4. `description` is clearly too long after stripping quotes (guideline: over about 140 characters) -> report too long. This is a hint, not a hard failure.
5. **Duplicate names within the same scope** (across global groups counts as one scope; within a project counts as another scope). A global skill and a project skill with the same name are not duplicates; the project version wins.
6. A relative link in the body (ignoring code blocks, `http`/`https`, `~`, absolute paths, anchors, and `mailto:`) points to a file that does not exist -> report dead link. Resolve relative paths against the skill directory.
7. The body appears to hard-code line numbers (such as `#L12`, `file.py:34`) -> report a hint. IP:port and version numbers are not line numbers; exclude false positives manually.

For the local `~/.agents/skills/`:

8. A link exists but its target does not -> report dangling link.
9. Not a link but a real directory -> report an unmanaged directory that is not in the repo. Ignore dotfiles and state files (such as `.version` and `.src_path`). Project bootstrap skills should appear only in the project's `.agents/skills/`.

Manual spot checks:

10. If `~/.claude/skills` exists, it should point to `~/.agents/skills`.
11. Spot-check `description` for multi-routing collisions, especially near-synonym skills such as upgrade/SSH/release, and `skill-maintenance` vs `bootstrap-skills`.

### Output

Print issues one by one, and finish with the number of skills scanned. Even if there are no issues, explicitly state that the audit is complete.

Fix issues before syncing; explain false positives in the reply rather than changing the skill for them.
