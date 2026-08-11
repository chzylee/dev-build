# dev-build

**A dev-vs-prod lifecycle for Claude Code skill repos.** Work-in-progress skills deploy
as separate `<skill>-dev` skills that can never shadow your stable versions; a
session-start check warns when a deployed dev build goes stale; promotion to stable is
one per-skill move with automatic teardown.

Born in [chzylee/skill-library](https://github.com/chzylee/skill-library), proven on a
second differently-shaped repo ([ship-pipeline](https://github.com/chzylee/ship-pipeline)),
then extracted here. As far as public search could find (Aug 2026), nothing else ships
this combination — parallel-named dev copies, branch-per-environment promotion, and
`--plugin-dir` loops all exist as *manual* practices; the automation didn't.

## The model

| Piece | Role |
|---|---|
| stable branch + your install path (plugin, symlinks…) | **production** — what every session runs |
| `dev` branch | the only editable home for work in progress |
| `<skill>-dev` in `~/.claude/skills/` | a **dev build**: generated artifact, stamped with its source commit, explicit-invocation-only (`disable-model-invocation: true`) — never hand-edited |
| session-start hook (repo-scoped) | warns when a deployed build is stale or orphaned |
| `/dev-build promote` | per-skill move to stable + your repo's release steps + build teardown |

Dev builds are **ephemeral**, like preview environments: deployed while you're actively
testing a skill, torn down at promotion, respun when work resumes. No name overlap with
stable means broken dev work can never leak into real sessions — and for a brand-new
skill, the `-dev` build is simply its pre-release form.

## Install the skill (once, globally)

```text
/plugin marketplace add chzylee/dev-build
```

```text
/plugin install dev-build@dev-build
```

One installed skill serves every rigged repo — it reads each repo's own config.

## Rig a repo (per repo, three small files + a branch)

1. Copy [`rig/dev-build.conf.template`](rig/dev-build.conf.template) to your repo root
   as `.dev-build.conf` and set: `skills_root` (`"."` or `"skills"`), `stable_branch`,
   `dev_branch`, and `release_steps` (what promotion updates in *your* repo — manifest
   entries, catalog rows, bundles; empty is fine).
2. Copy [`rig/dev-build-check.sh`](rig/dev-build-check.sh) to `scripts/` in your repo.
3. Merge [`rig/settings.snippet.json`](rig/settings.snippet.json) into your repo's
   `.claude/settings.json` (create it if absent). Cloners get one approval prompt for
   the hook — it's a short, read-only, advisory script; declining costs only the
   warnings.
4. Create the dev branch: `git checkout -b dev && git push -u origin dev`.

Then, inside that repo:

```text
/dev-build deploy <skill>     # test it as /<skill>-dev, side by side with stable
/dev-build status             # deployed · stale · orphaned · ahead-of-stable
/dev-build promote <skill>    # to stable + release steps + teardown
```

## Rules the tooling enforces (and the one it can't)

- In git, a skill has **one name** — the `-dev` suffix and stamps exist only in the
  generated build, so promotion is a plain content move, never a rename.
- Dev builds never auto-trigger — explicit `/<skill>-dev` calls only.
- Deployment is deliberate, per skill; ambient context stays near zero.
- Windows: builds are real directory copies, not junctions/symlinks (Claude Code has
  open bugs around junctioned skills).
- The one rule only you can keep: **edit the dev branch, never the deployed build.**
  The staleness warning exists to make breaking this rule visible, not survivable.

## License

MIT — see [LICENSE](LICENSE). © 2026 chzylee.
