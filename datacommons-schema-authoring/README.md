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
8. Cite bundled `EX-*` IDs in the output evidence.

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

- `base-common.md`: common MCF, DCID, evidence, and proposal rules.
- `base-statvars.md`: StatVar anatomy and field-decision rules.
- `base-entities.md`: class, property, enum, unit, method, and qualifier rules.

### Metric Files

Metric files answer: what numeric shape is this?

- `metric-counts.md`: counts and totals.
- `metric-amounts.md`: money, value, production, consumption, trade, rent.
- `metric-indexes-growth.md`: CPI, price indexes, growth rates, inflation.
- `metric-fractions-denominators.md`: percentages, rates, shares, per-capita values.
- `metric-scores-uncertainty.md`: scores, margins of error, confidence intervals.

### Domain Files

Domain files answer: what vocabulary and modeling conventions apply?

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
