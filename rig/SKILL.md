---
name: rig
description: 'Rig ONE skill with a local browser UI, a config form, and dev/prod separation — new skill or existing. Asks three questions (does the page write? must the agent know when the tab closes? read-only or read/write?), vendors the local-ui engine and optionally the config-form engine into the skill, wires the repo for dev-build, and writes the skill''s SKILL.md run section from a fixed template so the markers, summary read-back, and blocking-Bash ceiling are correct without editing. Per-SKILL; distinct from "/dev-build rig", which sets up a REPO''s dev/prod lifecycle only. Triggers on "/rig", "rig this skill", "rig <skill>", "add a UI to my skill", "give this skill a config form", "set up a local UI for X".'
---

# /rig — give one skill a UI, a config form, and dev/prod separation

This verb sets up the localhost-UI pattern for a single skill without
hand-rolling the server, the security posture, or the agent contract. The
engine (`local-ui.mjs`) and its contract (`UI-CONTRACT.md`) sit beside this
file; read `UI-CONTRACT.md` before answering questions from memory.

**Scope:** one skill per run, in the current repo. `<skill>` below is the
skill's directory; the **marker name** is the skill's name upper-snake-cased
(`my-skill` → `MY_SKILL`). Never use any other string for markers — marker
prefixes derive from the consuming skill's name, nothing else.

**Refuse to guess.** The three questions below are asked in order, one at a
time, and each answer changes what gets written. If the maintainer's intent is
genuinely ambiguous, ask — do not branch cleverly on a hunch.

## The three questions, in order

### 1. Does the page need to write anything?

- **No** → the page *can* be a **static self-contained build** opened via
  `file://` — a build script that inlines CSS/JS/data into one HTML file, no
  server at all (the `build_index.py` shape: assemble, inline, write one
  file). A `file://` page cannot write to disk, which is why writers can never
  take this branch. But close-detection is a separate question — ask question
  2 before deciding: static only fits when the answer there is also No.
- **Yes** → the page must be **served**: scaffold `<skill>/ui/`, vendor
  `local-ui.mjs` into it (keep the version-stamp header intact), and continue.

### 2. Does the agent need to know when the tab closed?

Sets `enders.close`. Yes → the page must be served even if it is read-only
(the viewer preset — there is no way to watch a `file://` tab), and the engine
injects the keepalive ping and close watchdog. No → a writer's session ends
only by Done or the clock (a form abandoned mid-fill should survive its tab
being re-found, so forms usually answer No here); a read-only page with No
here takes the static branch from question 1 — no server at all, and question
3 does not apply.

### 3. Read-only, or read/write?

- **Read-only** → no consumer routes; the page only pings.
- **Read/write** → add token-gated API routes under `/api/...`, the **server
  owns every write** (the browser only sends intent), and deletion is
  **trash-not-delete**: move to a `.trash/` folder, never unlink.

Write the consumer script with the ender set the answers produced. The named
presets, if one fits exactly:

```js
const watch   = { done: true,  close: true,  clock: 540 };  // working session
const oneshot = { done: true,  close: false, clock: 540 };  // submit-once form
const viewer  = { done: false, close: true,  clock: 540 };  // read-only view
```

Leave `clock` unset unless the maintainer asks: the engine defaults to 540 so
the blocking-Bash ceiling holds even for a consumer that reads no docs.

## The config-form question

Ask: **does this skill need user-editable configuration?** If yes:

1. Vendor `config-form.mjs` (it imports `./local-ui.mjs` — vendor both into
   the same directory).
2. Scaffold `<skill>/<skill>.schema.json` from the shape in `SCHEMA.md`
   (groups → settings + tasks). Start minimal: the settings the skill actually
   reads today.
3. Copy the `configure/SKILL.md` template in as the skill's configure verb and
   fill its two ‹ADAPT› sections (how to compute task status, how to run
   tasks).

## The dev/prod step — always

Run the existing `/dev-build rig` steps for the repo (see the root SKILL.md of
this plugin). This step is **idempotent**: if `.dev-build.conf` already exists
the repo is rigged — say so and move on; never re-write it. `/rig` on a second
skill in the same repo touches only that skill's files.

## Write the skill's SKILL.md run section — from this template, verbatim

Append (or create) the run section of the **consuming skill's** SKILL.md from
the template below. Substitute exactly two things: `<NAME>` (the marker name)
and the launch command line. Do not restyle it; every sentence is load-bearing
and the wording has been tested to survive an agent reading it cold.

```markdown
## Run it

    node "<skill-dir>/ui/<consumer>.mjs" --open

Run it from Bash and let the call block — the subprocess staying open is how
the session waits for the human.

Mind the harness ceiling: a blocking Bash call tops out around 10 minutes, so
keep the default --timeout 540 and set the Bash tool timeout to 600000. If the
user needs longer, run it in the background with a longer --timeout and poll
the <NAME>_RESULT file to learn how it ended.

It prints markers to stdout:

| Marker | Meaning |
|---|---|
| `<NAME>_URL=<url>` | server listening; browser opened |
| `<NAME>_RESULT=<path>` | JSON run record (reason, exit code, summary data) |
| `<NAME>_SUMMARY` … `<NAME>_DONE` | the user finished; summary of what happened |
| `<NAME>_CLOSED` | the user closed the tab; summary follows; exit 0 |
| `<NAME>_TIMEOUT` | nobody finished in time; exit 3 |
| `<NAME>_ERROR <msg>` | precondition failed; exit 2 |

**When it exits, read the summary block and report it to the user.** Anything
loaded into your context before the session is stale the moment the user edits
through the page, and the summary is your only account of what changed.
```

## Report

End by reporting: every file written, the ender set chosen and why, the marker
name, and — if the repo was newly rigged — the dev-build note that cloners get
one approval prompt for the SessionStart hook.
