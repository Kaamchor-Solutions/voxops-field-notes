---
title: "Building the graphify knowledge graph for this repo"
date: 2026-08-04
category: developer-experience
module: repository-tooling
problem_type: developer_experience
component: tooling
severity: low
root_cause: incomplete_setup
resolution_type: tooling_addition
applies_when:
  - "Running /graphify on this repository for the first time or refreshing an existing graph"
  - "A graphify run reports that .sql files contributed nothing to the graph"
  - "An extraction subagent reports failure and you are deciding whether to re-dispatch it"
  - "Deciding whether graphify-out/ belongs in version control"
symptoms:
  - "15 .sql migration files silently contribute zero nodes on a default run"
  - "Drizzle snapshot JSONs are reported as producing zero nodes"
  - "An extraction subagent dies on a session limit after its work is already on disk"
  - "graphify-out/ shows as untracked in git status at ~4.7MB before being ignored"
  - "An --update after installing a language extra reports no files changed"
tags:
  - graphify
  - knowledge-graph
  - repo-tooling
  - ast-extraction
  - subagent-recovery
  - gitignore
---

# Building the graphify knowledge graph for this repo

## Context

A first full `/graphify` run over this repository produced a 1,953-node,
4,152-edge graph across 129 communities, written to `graphify-out/`
(`graph.json`, `graph.html`, `GRAPH_REPORT.md`). The run surfaced four
repo-specific facts that are not obvious from the skill's own documentation
and that will otherwise be rediscovered on every subsequent run.

Detection classified the corpus as 250 supported files / ~370,368 words:
205 code (`.ts` 143, `.json` 21, `.sql` 15, `.sh` 11, `.tsx` 8, `.mjs` 6,
`.cjs` 1), 40 documents (`.md` 35, `.yml` 4, `.html` 1), and 5 images.
`infra/azure/secret-names.json` was skipped as sensitive, which is the
correct outcome — it is a name manifest, and the skip is a signal the
sensitivity filter is working, not a gap to fix.

## Guidance

### 1. Only the docs cost tokens; code extraction is free

Code is extracted structurally by AST with no LLM call at all. Of the 250
files, 205 went through the free path and produced 1,670 of the 1,954
pre-build nodes. Only the 45 doc/image files needed semantic extraction,
dispatched as four parallel subagents. Budget a graphify run by its
*document* count, not its file count.

### 2. `.sql` needs an optional dependency this repo actually uses

A default run prints:

```
warning: 15 .sql file(s) contributed nothing to the graph because a
dependency is missing: tree_sitter_sql not installed.
Install it with: pip install "graphifyy[sql]" (#1745)
```

Those 15 files are `drizzle/postgres/` — the migration history, which is
load-bearing schema knowledge in a repo whose CLAUDE.md gates deployability
on migration state. The dependency is now installed and the migrations are
in the graph, contributing 60 nodes and 55 edges: table names, the
`prevent_ai_report_terminal_update()` trigger, and per-migration
communities.

If graphify is installed as a `uv` tool (check with `which graphify`), `pip
install` fails with `No module named pip` because the tool environment has
no pip. Use `uv` and re-install with the extra:

```bash
uv tool install --force 'graphifyy[sql]'
```

**A capability gain is not a file change, so `--update` will not re-queue
those files.** `detect_incremental` diffs the manifest against file
contents; the `.sql` files were already stamped by the first run and are
byte-identical, so an ordinary `--update` reports them as unchanged and the
graph stays incomplete. Force them by writing the `.sql` paths into
`.graphify_detect.json`'s `files.code` explicitly before running the AST
step. Any newly-installed language extra has this same shape.

### 3. `graphify-out/` is 4.7MB of regenerable build output

The directory is dominated by two large artifacts (`graph.json` 2.2MB,
`graph.html` 1.9MB) and is fully regenerable from the corpus. It is now
ignored via `/graphify-out/` in `.gitignore`, alongside the other
generated-output entries (`/dist/`, `/outputs/`, `/work/`).

### 4. Check chunk files on disk before re-dispatching a "failed" subagent

One of the four extraction subagents terminated on a session limit and was
reported as `failed`. Its output was nevertheless complete on disk: 118
nodes and 135 edges covering all 13 of its assigned files. The agent had
finished its `Write` and died during the final summarization step.

The skill's own design anticipates this — the artifact-on-disk pattern
exists precisely so that a subagent's work survives a lost inline return.
So the failure signal to trust is **the file**, not the agent status:

```bash
for f in graphify-out/.graphify_chunk_*.json; do
  python3 -c "import json;d=json.load(open('$f'));print('$f',len(d['nodes']),'nodes')"
done
```

Re-dispatching on the status alone would have burned a second full agent's
worth of tokens — against a session limit that had just been hit — to
regenerate output that was already sitting in the run directory.

## Why This Matters

The first three points were one-time setup costs that would otherwise
silently degrade every future run: an incomplete graph missing the schema
layer, and 4.7MB of churn-prone artifacts one `git add -A` away from the
history. Both are now fixed; the value of recording them is the failure
*shape* — a missing optional dependency reports as a warning about files
that are simply absent from the output, never as an error, and a manifest
keyed on file contents cannot see that the extractor got smarter.

The fourth is the expensive one. A subagent's terminal status describes the
*agent*, not the *work*. Treating the two as the same thing converts a
recoverable partial failure into a full re-run, and does so exactly when
budget is scarcest — a session limit is the most likely cause of the death
in the first place.

## When to Apply

- Before the first `/graphify` run on a fresh clone (points 2 and 3)
- Whenever a graphify run reports a missing-dependency warning — the warning
  names files that are simply absent from the graph, not files that failed loudly
- Any time a parallel subagent reports failure and its contract includes
  writing an artifact to disk

## Examples

**Verifying a chunk before deciding to retry** — the check that showed the
"failed" agent had in fact covered all 13 of its files:

```bash
python3 -c "
import json, collections
from pathlib import Path
d = json.load(open('graphify-out/.graphify_chunk_02.json'))
c = collections.Counter(n['source_file'] for n in d['nodes'])
for k, v in sorted(c.items()): print(v, Path(k).name)
"
```

**Known-acceptable zero-node warnings.** 18 files produced no nodes and this
is correct, not a failure: the `drizzle/postgres/meta/*_snapshot.json`
files are serialized schema state, i.e. data rather than structure. Do not
chase these.

**Graph health is reported, not enforced.** The diagnostic pass flagged 141
dangling-endpoint edges, 1 self-loop, and 23 collapsed undirected edges. The
graph is still usable; the flags mean some edges reference endpoints that
never materialized as nodes, mostly from semantic extraction naming a symbol
the AST pass did not emit. Treat the count as a quality signal to watch
across runs rather than a gate.

## Related

- `docs/solutions/developer-experience/media-capture-needs-https-dev-origin.md`
  — the other case in this repo where a capability was silently absent
  rather than failing loudly, and the fix was environment setup rather than code
