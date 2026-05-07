# Common Rules

Read this file for every Data Commons schema authoring task.

## Core Principles

- `MUST`: Propose schema only after existing Data Commons matching has failed.
- `MUST`: Keep observation place, observation date, provenance, and unit handling outside the StatVar unless the concept itself requires them.
- `MUST`: Cite evidence for each non-obvious modeling choice.
- `PREFER`: Reuse existing classes, properties, enum classes, enum values, measurement methods, and qualifiers before proposing new ones.
- `PREFER`: Use compact MCF nodes. Add `name` and `description` when they disambiguate a new entity or when close examples do so.
- `OBSERVED`: Many StatVar files omit `name`; many core schema/entity files include `name` and often `description`.

## MCF Shape

Common node form:

```mcf
Node: dcid:ExampleNode
typeOf: dcid:SomeClass
name: "Human readable name"
description: "Short definition when needed."
```

Common StatVar form:

```mcf
Node: dcid:Count_Person_Female
typeOf: dcid:StatisticalVariable
populationType: dcid:Person
measuredProperty: dcid:count
statType: dcid:measuredValue
gender: dcid:Female
```

## Prefixes

- `MUST`: Use a stable Data Commons identifier as the node id.
- `PREFER`: Use `dcid:` or `dcs:` consistently with nearby examples. Existing files use both for Data Commons nodes.
- `PREFER`: Use `schema:` for schema.org classes/properties already present in Data Commons examples, such as `schema:Person` or `schema:HousingUnit`.
- `OBSERVED`: Source-specific code nodes sometimes use path-like IDs, such as `dcid:NAICS/321_327-339` in `core/naics_enums.mcf`.

## DCID Naming

- `PREFER`: Build StatVar DCIDs from semantic tokens in this order: metric/stat cue, measured property or activity, population type, major constraints, denominator or qualifier.
- `PREFER`: Use existing enum/property names as tokens instead of raw source labels.
- `PREFER`: Keep source prefixes only when the concept is source-specific and not a reusable semantic concept.
- `OBSERVED`: Ratio StatVars often include `AsAFractionOf` or `AsFractionOf` plus the denominator StatVar in the DCID.
- `OBSERVED`: CPI StatVars include tokens such as `ConsumerPriceIndex_ConsumerGoodsAndServices_*`.
- `OBSERVED`: Some generated files have long DCIDs for every constraint combination. Do not copy that breadth unless the input requires a specific combination.

## Evidence Standard

Each proposal should include evidence like:

```text
PREFER: literacy rates use count over denominator with literacyStatus constraint.
Evidence: stat_vars/india_literacy_statvar.mcf:317
```

Use `references/evidence-index.md` for more anchors. If a live schema repo is available, you may spot-check anchors, but this skill is designed to be usable without live repo access.
