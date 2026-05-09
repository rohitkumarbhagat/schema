# Data Commons Schema Authoring Skill Guide

This README explains how the skill is organized and how to reason about the current frozen-example design.

The runtime entry point remains `SKILL.md`. Agents should not start from this README when producing schema proposals; this file is for humans maintaining or reviewing the skill.

## Mental Model

The skill has five layers:

1. `SKILL.md`: dispatcher and output contract.
2. `references/base-*.md`: rules that apply broadly.
3. `references/metric-*.md`: rules based on numeric shape.
4. `references/domain-*.md`: rules based on semantic domain.
5. `references/examples-*.md`: frozen MCF examples cited by internal `EX-*` IDs.

The goal is progressive disclosure. An agent should load only the files needed for the current unresolved concept, not the entire skill.

## Runtime Loading Flow

For every unresolved input concept:

1. Classify it as `entity`, `statvar`, or `both`.
2. Load `references/base-common.md`.
3. If it is a StatVar, load `references/base-statvars.md`.
4. If it is an entity, load `references/base-entities.md`.
5. Pick one metric guide if the concept has a numeric value shape.
6. Pick one domain guide based on the concept vocabulary.
7. Use `references/example-index.md` to find the smallest concrete example file.
8. Check the `Do Not Rules` sections in the loaded files.
9. Cite bundled `EX-*` IDs in the output evidence and list avoided anti-patterns in `do_not_rules_applied`.

Example routing:

| Input concept | Load |
| --- | --- |
| female literacy rate | `base-common.md`, `base-statvars.md`, `metric-fractions-denominators.md`, `domain-demographics.md`, `examples-statvars-demographics.md` |
| CPI inflation month over month | `base-common.md`, `base-statvars.md`, `metric-indexes-growth.md`, `domain-prices.md`, `examples-statvars-prices.md` |
| nominal GDP | `base-common.md`, `base-statvars.md`, `metric-amounts.md`, `domain-economy.md`, `examples-statvars-economy.md` |
| new controlled code value | `base-common.md`, `base-entities.md`, `examples-core-entities.md` |

## File Roles

### Base Files

Base files are always-applicable instruction files.

- `base-common.md`: common MCF, DCID, evidence, proposal, and do-not rules.
- `base-statvars.md`: StatVar anatomy, field-decision, and do-not rules.
- `base-entities.md`: class, property, enum, unit, method, qualifier, and do-not rules.

### Metric Files

Metric files answer: what numeric shape is this, and what shape mistakes must be avoided?

- `metric-counts.md`: counts and totals.
- `metric-amounts.md`: money, value, production, consumption, trade, rent.
- `metric-indexes-growth.md`: CPI, price indexes, growth rates, inflation.
- `metric-fractions-denominators.md`: percentages, rates, shares, per-capita values.
- `metric-scores-uncertainty.md`: scores, margins of error, confidence intervals.

### Domain Files

Domain files answer: what vocabulary and modeling conventions apply, and what domain mistakes must be avoided?

They cover demographics, economy, prices, education, health, environment, energy, trade, housing, infrastructure, crime, and safety.

### Example Files

Example files contain compact frozen MCF snippets. They are the evidence layer for agent outputs.

Each example has:

- a stable `EX-*` ID
- a short "Use for" description
- supported rule labels
- a minimized MCF snippet

The agent should cite example IDs, not live source file paths.

## Evidence Model

Evidence now means an internal bundled example ID.

Good:

```text
PREFER: Model literacy rates as count numerator plus measurementDenominator.
Evidence: EX-DEMO-LITERACY-FRACTION-001
```

Avoid:

```text
Evidence: live schema file path plus line number
```

This makes the skill usable without access to the schema repo and prevents outputs from breaking when source files move or line numbers change.

## What Was Delinked

The previous structure used many live source anchors as evidence. The current structure replaced those with bundled examples.

This preserves:

- the main modeling rules
- representative MCF shapes
- stable evidence handles for agents
- progressive disclosure by metric and domain

This intentionally removes from runtime agent files:

- exact source line references
- dependency on live schema files
- broad source-anchor lists as evidence

## Current Compression Tradeoff

The current frozen pack is curated, not source-complete.

Some detail was compressed:

- many old anchors became one representative `EX-*` example
- source-family breadth is represented by selected examples, not every old anchor
- provenance is currently global, not mapped per example

This means the skill is safer for runtime use, but less complete as a maintainer audit trail.

## Recommended Maintenance Model

When adding or restoring data:

1. Add a new bundled example only when it teaches a new pattern.
2. Use a stable ID such as `EX-DOMAIN-PATTERN-NNN`.
3. Add the ID to `references/example-index.md`.
4. Put the compact MCF snippet in the right `references/examples-*.md` file.
5. Cite the new ID from the relevant metric or domain guide.
6. Update `references/maintainer-provenance.md` with source snapshot notes.

The best next improvement is to expand `maintainer-provenance.md` into a per-example table:

```text
EX-ID | derived source filenames | snapshot date | refresh notes
```

That would preserve maintainer traceability while keeping runtime agents fully delinked from live source anchors.

## Reusable Maintenance Prompt

Use this prompt in a future agent session when the skill needs to be regenerated from a fresh schema snapshot or updated after new schema nodes are added.

```text
You are updating the Data Commons schema authoring skill in this repo.

This is a maintainer/update prompt. Runtime agents that use the skill should still start from `datacommons-schema-authoring/SKILL.md`.

Goal:
Refresh or extend `datacommons-schema-authoring/` so it remains a self-contained frozen knowledge pack for proposing new Data Commons entities and StatVars from unresolved import concepts.

Start by reading:
- `datacommons-schema-authoring/README.md`
- `datacommons-schema-authoring/SKILL.md`
- `datacommons-schema-authoring/references/example-index.md`
- the relevant `base-*`, `metric-*`, `domain-*`, and `examples-*` files for the concepts being updated

Choose one mode:
1. Incremental update: use this when new schema nodes were added and only affected rules/examples should change.
2. Full regeneration: use this when rebuilding the frozen pack from a fresh schema snapshot.

Important constraints:
- Do not make runtime agent files depend on live schema files.
- Do not cite source paths or line numbers as agent-facing evidence.
- Runtime evidence must use internal example IDs like `EX-DEMO-LITERACY-FRACTION-001`.
- `core/` and `stat_vars/` source filenames may appear only in `references/maintainer-provenance.md`.
- Do not remove existing examples unless they are clearly obsolete or replaced, and document the replacement.
- Preserve progressive disclosure:
  - `SKILL.md` is the dispatcher and output contract.
  - `base-*` files hold broad rules.
  - `metric-*` files route by numeric shape.
  - `domain-*` files route by semantic vocabulary.
  - `example-index.md` maps example IDs to files.
  - `examples-*` files contain compact frozen MCF snippets.

Corpus extraction:
- Search and summarize `core/` and `stat_vars/`; do not load the whole repo into context.
- Prefer structured extraction of MCF nodes and properties over ad hoc reading.
- For each candidate pattern, capture the node shape, fields used, nearby related nodes, and whether the pattern is repeated.
- Distinguish rules from observations:
  - `MUST`: required by schema structure or skill output contract.
  - `PREFER`: dominant convention in bundled examples.
  - `OBSERVED`: useful repeated pattern, not a hard rule.

When adding examples:
- Assign a stable ID using `EX-<DOMAIN>-<PATTERN>-<NNN>`.
- Add the ID to `references/example-index.md`.
- Add a compact example entry to the correct `references/examples-*.md` file.
- Include:
  - Use for
  - Rules supported
  - Minimized MCF snippet
- Cite the new example from the relevant metric/domain/base guide only if it supports a rule.
- Update `references/maintainer-provenance.md` with snapshot date and source filenames. If possible, maintain a per-example provenance table with `EX-ID`, source filenames, snapshot date, and refresh notes.

When updating rules:
- Keep rules short and agent-actionable.
- Do not add broad prose that belongs in examples.
- Do not duplicate the same rule across many files unless it is needed for routing.
- Preserve and update `Do Not Rules` when a new pattern introduces a likely anti-pattern.
- If a new pattern crosses domains, choose the primary domain and add cross-reference examples only where needed.

Validation before finishing:
- `rg "\.mcf:[0-9]+" datacommons-schema-authoring` must return nothing.
- `rg "core/|stat_vars/" datacommons-schema-authoring/references --glob '!maintainer-provenance.md'` must return nothing.
- Every `references/*.md` file named in `SKILL.md` must exist.
- Every `EX-*` ID cited anywhere must be defined exactly once in an `examples-*.md` file.
- Spot-check the updated concepts by confirming their domain guide, metric guide, example entry, and example-index row agree.

Final response:
- Summarize what changed.
- List new or updated example IDs.
- Report validation results.
- Call out any known coverage gaps or provenance limitations.
```

## How To Check The Skill

After edits, run these checks:

```sh
rg "\.mcf:[0-9]+" datacommons-schema-authoring
rg "core/|stat_vars/" datacommons-schema-authoring/references --glob '!maintainer-provenance.md'
rg "EX-[A-Z0-9-]+-[0-9]{3}" datacommons-schema-authoring
```

Expected result:

- no line-number schema anchors
- no source repo paths outside maintainer provenance
- every cited `EX-*` ID defined in exactly one example file
