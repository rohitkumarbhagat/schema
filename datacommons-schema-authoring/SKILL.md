---
name: datacommons-schema-authoring
description: Use when an import agent must propose new Data Commons schema entities, enum values, properties, classes, or StatisticalVariables in MCF after existing concept/code matching has failed.
---

# Data Commons Schema Authoring

Use this skill only after upstream matching has failed to find existing Data Commons concepts. The job is to propose new schema nodes, not to perform entity matching, clean input data, or write directly to the schema repo.

## Required Workflow

1. Classify each unresolved input as `entity`, `statvar`, or `both`.
2. For every task, read `references/base-common.md`.
3. For StatVars, also read `references/base-statvars.md`, then one metric-shape file and one domain file.
4. For entities, also read `references/base-entities.md`, then the most relevant domain file.
5. Produce a proposal with MCF, field rationale, evidence, confidence, and unresolved questions.

Do not invent a new class, property, enum, or StatVar shape when an existing bundled example is close enough. Prefer the narrowest proposal that models the input concept.

## Rule Labels

- `MUST`: Required by core schema definitions or by this skill's output contract.
- `PREFER`: Dominant convention in the bundled examples; follow unless there is a concrete reason not to.
- `OBSERVED`: Repeated pattern that is useful for analogy but not a hard rule.

When giving rationale, preserve the label. Do not present an `OBSERVED` pattern as a schema requirement.

## Metric Routing

Load exactly the metric guide that best describes the numeric value. Load a second metric guide only when the input combines shapes.

| Incoming shape | Read |
| --- | --- |
| Counts, totals, number of people/events/items | `references/metric-counts.md` |
| Money, value, revenue, wages, debt, production, consumption amounts | `references/metric-amounts.md` |
| CPI, price index, index point, inflation, rate of change, GDP growth | `references/metric-indexes-growth.md` |
| Percent, percentage, share, rate-as-fraction, per capita, per GDP | `references/metric-fractions-denominators.md` |
| Scores, ranks, percentiles, margins of error, confidence limits, sample sizes | `references/metric-scores-uncertainty.md` |

## Domain Routing

Load one primary domain guide. Load a second domain guide only when the source concept genuinely crosses domains.

| Input cues | Read |
| --- | --- |
| population, person, household, age, gender, race, literacy | `references/domain-demographics.md` |
| GDP, income, wages, debt, revenue, finance, national accounts | `references/domain-economy.md` |
| CPI, prices, inflation, consumer goods, index base period | `references/domain-prices.md` |
| student, school, enrollment, grade, subject, assessment, teacher | `references/domain-education.md` |
| disease, mortality, birth, prevalence, incidence, medical condition | `references/domain-health.md` |
| climate, weather, emissions, pollution, hazards, rainfall, temperature | `references/domain-environment-climate.md` |
| fuel, electricity, energy consumption, generation, capacity | `references/domain-energy.md` |
| imports, exports, trade partner, commodity, product, sector | `references/domain-trade-commerce.md` |
| housing, rent, civic structure, infrastructure, school facilities | `references/domain-housing-infrastructure.md` |
| crash, crime, incident, safety, disaster event | `references/domain-crime-safety.md` |

Use `references/evidence-index.md` when you need more example anchors or want to find the bundled evidence source for a rule.

## Output Contract

For each proposed node, return:

1. `input_concept`: the original unresolved concept or code.
2. `classification`: `entity`, `statvar`, or `both`.
3. `references_loaded`: the reference files used.
4. `candidate_mcf`: one or more MCF nodes.
5. `field_rationale`: why each major field was chosen.
6. `evidence`: source anchors from bundled reference examples, with rule labels.
7. `confidence`: `high`, `medium`, or `low`.
8. `open_questions`: only questions that block a reliable proposal.

Use this MCF skeleton for a StatVar unless a metric guide shows a stronger pattern:

```mcf
Node: dcid:ExampleStatVar
typeOf: dcid:StatisticalVariable
populationType: dcid:ExamplePopulation
measuredProperty: dcid:exampleProperty
statType: dcid:measuredValue
```

Do not include observation geography, time period, source file names, or raw input column names as StatVar constraints unless they are part of the measured concept itself.
