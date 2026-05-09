# Common Rules

Read this file for every Data Commons schema authoring task.

## Core Principles

- `MUST`: Propose schema only after existing Data Commons matching has failed.
- `MUST`: Keep observation place, observation date, provenance, and unit handling outside the StatVar unless the concept itself requires them.
- `MUST`: Cite bundled internal example IDs for each non-obvious modeling choice.
- `MUST`: Use bundled examples as frozen guidance. Do not depend on live schema files, source file paths, or line numbers at runtime.
- `PREFER`: Reuse existing classes, properties, enum classes, enum values, measurement methods, and qualifiers before proposing new ones.
- `PREFER`: Use compact MCF nodes. Add `name` and `description` when they disambiguate a new entity or when close examples do so.
- `OBSERVED`: Many StatVar examples omit `name`; many entity examples include `name` and often `description`.

## Do Not Rules

- `MUST`: Do not cite live schema file paths, line numbers, or source-anchor strings as agent-facing evidence.
- `MUST`: Do not make a proposal depend on runtime access to the schema repo.
- `MUST`: Do not present an `OBSERVED` pattern as a hard schema requirement.
- `PREFER`: Do not create a new node when an existing bundled example shows a reusable class, property, enum, method, qualifier, or StatVar shape.
- `PREFER`: Do not copy every source dimension into a StatVar; include only dimensions that define the measured concept.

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
- `PREFER`: Use `dcid:` or `dcs:` consistently inside a proposed node. Bundled examples show both for Data Commons nodes.
- `PREFER`: Use `schema:` for schema.org classes/properties already present in Data Commons examples, such as `schema:Person` or `schema:HousingUnit`.
- `OBSERVED`: Source-specific code nodes may use path-like IDs for external code systems. Evidence: `EX-ENTITY-SOURCE-CODE-001`.

## DCID Naming

- `PREFER`: Build StatVar DCIDs from semantic tokens in this order: metric/stat cue, measured property or activity, population type, major constraints, denominator or qualifier.
- `PREFER`: Use existing enum/property names as tokens instead of raw source labels.
- `PREFER`: Keep source prefixes only when the concept is source-specific and not a reusable semantic concept.
- `OBSERVED`: Ratio StatVars often include `AsAFractionOf` plus the denominator StatVar in the DCID. Evidence: `EX-DEMO-LITERACY-FRACTION-001`, `EX-HEALTH-MORTALITY-FRACTION-001`.
- `OBSERVED`: CPI StatVars include tokens such as `ConsumerPriceIndex_ConsumerGoodsAndServices_*`. Evidence: `EX-PRICE-CPI-LEVEL-001`, `EX-PRICE-CPI-GROWTH-001`.
- `OBSERVED`: Some generated StatVars have long DCIDs for every constraint combination. Do not copy that breadth unless the input requires a specific combination.

## Evidence Standard

Each proposal should include evidence like:

```text
PREFER: literacy rates use count over denominator with literacyStatus constraint.
Evidence: EX-DEMO-LITERACY-FRACTION-001
```

Use `references/example-index.md` to find example IDs and load only the example file needed for the proposal.
