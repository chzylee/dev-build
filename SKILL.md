---
name: dev-build
description: 'Dev-vs-prod lifecycle tooling for Claude Code skill repos: set a repo up for the dev-build pattern, then manage dev builds — the *-dev skills deployed from the repo''s dev branch — and promote finished skills to the stable branch. Four operations: "/dev-build rig" (set up the current repo: config, freshness hook, dev branch), "/dev-build deploy <skill>" (generate/refresh a dev build into ~/.claude/skills/<skill>-dev), "/dev-build status" (deployed builds, staleness, orphans, ahead-of-stable), "/dev-build promote <skill>" (per-skill promotion: folder + the repo''s release steps, then tear down the dev build). Triggers on "dev-build", "rig this repo for dev builds", "set up dev-build here", "deploy a dev build of X", "dev build status", "promote X to main/stable", or /dev-build. deploy/status/promote require a rigged repo (.dev-build.conf present); refuse plainly elsewhere and offer rig.'
---

# dev-build — deploy · status · promote

Lifecycle tooling for the dev-build pattern: a skill under active development is
deployed as a **separate installed skill** named `<skill>-dev`, generated from the
repo's dev branch, so dev work can never shadow or break the stable installed version.
Dev builds are **ephemeral**: deployed on demand while work is active, torn down at
promotion, respun if development resumes.

Two invariants this skill exists to protect:

1. **In git, a skill has ONE name.** The `-dev` suffix and the generation stamps exist
   only in the deployed copy, never in the repo — so promotion is a plain merge of
   content, not a rename.
2. **A deployed build is an artifact, never a workbench.** Edits happen on the `dev`
   branch; the build is regenerated. Never edit `~/.claude/skills/<skill>-dev` directly.

**Target repo = the current project directory.** This skill serves any repo rigged for
the pattern, not just its home repo. On invocation, read `.dev-build.conf` at the target
repo's root — a plain sh `KEY="value"` file:

- `skills_root` — directory holding the skill folders (`"."` for repo-root layout,
  `"skills"` for a skills/ subdir). Default `"."`.
- `stable_branch` / `dev_branch` — defaults `"main"` / `"dev"`.
- `release_steps` — prose list of what promotion must update in this repo beyond moving
  the folder (manifests, catalog rows, bundles). Default: nothing beyond the commit.

No `.dev-build.conf` → this repo isn't rigged; for deploy/status/promote say so, stop,
and offer `/dev-build rig`. All paths below mean `<skills_root>/<skill>`; all branch
names mean the configured ones. Never force-push. Never touch any repo other than the
current project.

## `/dev-build rig`

Set up the current repo for the pattern. The template files ship with this skill —
resolve them from this skill's own base directory (`rig/` sits beside this SKILL.md).

1. Already rigged (`.dev-build.conf` exists)? Say so and stop — offer to show status.
2. Confirm it's a git repo with a remote and identify where skills live (folders with
   `SKILL.md` at the root, or under `skills/`). Ask only if genuinely ambiguous.
3. Write `.dev-build.conf` at the repo root from `rig/dev-build.conf.template`, filling
   `skills_root`, the current default branch as `stable_branch`, `dev_branch` (default
   `dev`), and asking the maintainer what `release_steps` their repo needs (offer what
   you can see: plugin manifest? README catalog table? bundles dir?).
4. Copy `rig/dev-build-check.sh` to `scripts/dev-build-check.sh` in the repo.
5. Merge `rig/settings.snippet.json` into the repo's `.claude/settings.json` — create
   the file if absent; if it exists, add only the SessionStart entry, never removing
   anything.
6. Create the dev branch if it doesn't exist (`git branch <dev_branch>`); push it only
   with the maintainer's OK.
7. Report what was written, and say plainly: cloners of this repo will get one approval
   prompt for the hook, and the maintainer should commit the rig files.

## `/dev-build deploy <skill>`

Generate or refresh the dev build for one skill.

1. Verify `<skill>/` exists on the `dev` branch (`git cat-file -e dev:<skill>/SKILL.md`).
   Missing → say so and stop; suggest `/dev-build status` for what's available.
2. Read the dev-branch version of the folder (`git show dev:<path>` per file — do NOT
   check branches out; the working tree may be on main with uncommitted work).
3. Write it to `~/.claude/skills/<skill>-dev/` as a **real directory** (no junctions or
   symlinks — they have open Claude Code bugs on Windows). Replace wholesale if it
   already exists.
4. In the copy's `SKILL.md` frontmatter only:
   - `name: <skill>-dev`
   - `disable-model-invocation: true`  (dev builds answer only explicit `/<skill>-dev`
     calls — they must never win auto-routing over the stable version)
   - `generated-from: <full sha of dev HEAD>`
   - `generated-by: dev-build`
5. Report: skill, target path, source sha, and a reminder to restart or open a new
   session so the build loads.

## `/dev-build status`

Read-only. Report three lists:

- **Deployed builds** — every `~/.claude/skills/*-dev` directory whose SKILL.md carries
  `generated-by: dev-build`, with its `generated-from` sha and verdict:
  **current** (skill's files unchanged between that sha and `dev` HEAD — use
  `git diff --quiet <sha> dev -- <skill>/`), **stale** (changed since generation), or
  **orphan** (the skill no longer exists on `dev`, or no longer differs from `main`).
- **Ahead of main** — top-level skill folders that differ between `main` and `dev`
  (`git diff --name-only main dev`), i.e. candidates for a dev build or for promotion.
- **Strays** — `*-dev` directories in `~/.claude/skills/` *without* the
  `generated-by: dev-build` marker: flag them as unmanaged, do not touch them.

## `/dev-build promote <skill>`

Per-skill promotion `dev` → `main`. **Show the full plan and get a yes before step 1.**
This is deliberately NOT a whole-branch merge — promoting one skill must never drag
other unfinished dev skills to main.

1. Working tree must be clean on the stable branch (stash nothing silently — if dirty,
   stop and say what's in the way).
2. `git checkout <dev_branch> -- <skills_root>/<skill>/` and commit on the stable
   branch ("Promote <skill> from dev").
3. Execute the repo's `release_steps` from `.dev-build.conf` — e.g. for skill-library:
   add `"./<skill>"` to the `skills` array in `.claude-plugin/plugin.json`; draft the
   README catalog row (shown for the maintainer's edit before inserting); build
   `dist/<skill>.skill` (zip via python `zipfile`, `PYTHONUTF8=1` on Windows; skip
   with a note for hook-installer skills). A repo with no release steps skips straight
   to validation.
4. If the repo has plugin manifests: `claude plugin validate .` must pass before pushing.
5. Commit the release-step changes and push the stable branch.
6. **Tear down the dev build**: delete `~/.claude/skills/<skill>-dev/`. Note that other
   machines tear theirs down on their next status check (it will show as an orphan).
7. Report every step taken, and remind the maintainer if their catalog (e.g. a Notion
   index) tracks skills — the catalog update is theirs, not this skill's.

## Notes

- The SessionStart hook (`dev-build-check.sh`, wired in each rigged repo's
  `.claude/settings.json` — templates live in this repo's `rig/`) is the
  automatic-awareness half: it prints stale/orphan warnings at session start, only
  inside that repo. This skill is the acting half.
- Deployment is **deliberate, per skill** — never auto-deploy everything that's ahead
  of stable; ambient context stays near zero.
- Rigging a new repo = copy the three dev-prod files from `rig/`
  (`dev-build.conf.template`, `dev-build-check.sh`, `settings.snippet.json`),
  fill `.dev-build.conf`, create the dev branch. See this repo's README. The
  other files in `rig/` (`local-ui.mjs`, `config-form.mjs`, their docs) belong
  to the `/rig` skill and are vendored per skill, not copied per repo.
