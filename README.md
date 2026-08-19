# dev-build

**Edit your Claude Code skills without breaking the versions you rely on.**

If you build your own skills, you've hit this: the moment you start improving a skill,
the broken half-edited version *is* the one your sessions load. So you make a copy to
work on — and now two copies drift apart until you can't tell which one is real.

dev-build fixes both problems. Your work-in-progress version installs as a **separate
skill** with `-dev` on its name — `/notion-digest` keeps working untouched while
`/notion-digest-dev` is your test bench — and a session-start check warns you the moment
a deployed dev version falls behind your actual source. When the skill is ready, one
command promotes it to stable and cleans the dev version up.

## The model

Your skill repo works like a tiny two-environment deployment:

- **Stable branch (`main`) = production.** Whatever install path you use — plugin,
  symlinks, copies — serves this branch. Every session runs it.
- **`dev` branch = the only place you edit.** Work in progress lives here.
- **A dev build** is a generated copy of a dev-branch skill, installed as
  `<skill>-dev`. It's stamped with the commit it came from, it only answers when you
  explicitly call it (it can never hijack requests meant for the stable version), and
  you never edit it directly — you edit the branch and regenerate.
- **Dev builds are temporary**, like preview environments: deployed while you're
  testing, removed at promotion, recreated whenever work resumes.
- **Promotion** merges one skill's folder to stable, runs whatever release steps your
  repo needs (manifest entry, catalog row, bundle), and removes the dev build.

Because the dev version is a *differently-named skill*, nothing about your normal
sessions changes while you develop — a broken experiment on the dev branch cannot leak
into real work.

## Install

Two commands inside Claude Code:

```text
/plugin marketplace add chzylee/dev-build
```

```text
/plugin install dev-build@dev-build
```

That installs the `/dev-build` skill once, globally. It works against whichever repo
your session is in.

## Set up a repo

Open a session in your skill repo and say:

```text
/skill-dev-rig
```

It writes a small config file (where your skills live, your branch names, what a
release needs to update in your repo), adds the session-start freshness check, and
creates the dev branch. Three small files, all committed to your repo so clones and
teammates get the same setup. (Prefer doing it by hand? The same files live in
[`skill-dev-rig/`](skill-dev-rig/) with a template to copy.)

## Use it

```text
/dev-build deploy notion-digest    # work-in-progress version becomes /notion-digest-dev
/dev-build status                  # what's deployed, what's stale, what's ahead of stable
/dev-build promote notion-digest   # dev branch → stable, release steps, dev build removed
```

The loop: edit the skill on the dev branch → `deploy` → try `/notion-digest-dev` next
to the stable one → iterate → `promote` when it's ready. If you forget to redeploy
after editing, the session-start check tells you the dev build is stale.

## The rules that make it work

- **A skill has one editable home: the dev branch.** The dev build is a generated
  artifact — never edit it directly. The staleness warning exists to make slips
  visible.
- **Dev builds never auto-trigger.** They answer explicit `/<skill>-dev` calls only,
  so they can't win routing over stable.
- **Deploy deliberately, per skill.** Only what you're actively testing gets a dev
  build; everything else adds zero noise to your sessions.
- On Windows, dev builds are real directory copies (Claude Code currently has open
  bugs around symlinked/junctioned skills).

## Provenance

Extracted from my own [skill-library](https://github.com/chzylee/skill-library) after
the pattern proved itself across two differently-shaped repos. MIT licensed — fork it,
rig your own repos, make it yours.
