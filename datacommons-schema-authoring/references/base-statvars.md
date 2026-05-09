# StatVar Authoring Rules

Read this for every StatisticalVariable proposal.

## Required Field Decisions

- `MUST`: Every StatVar proposal must decide `populationType`, `measuredProperty`, and `statType`.
- `MUST`: Represent dimensions as explicit properties, not only as words in the DCID or `name`.
- `MUST`: Use `measurementDenominator` when the incoming value is a percentage, share, per-capita value, per-GDP value, or otherwise divided by another measurable quantity.
- `MUST`: Put dataset dimensions that define the measured population as constraint properties on the StatVar.
- `MUST`: Do not put observation date, observation place, source URL, or unit in the StatVar constraints.
- `PREFER`: Use `statType: dcid:measuredValue` for direct measurements and counts.
- `PREFER`: Use `measurementQualifier` for nominal, real, adjusted, seasonal, monthly, annual, or method-like qualifiers when bundled examples do so.
- `OBSERVED`: Generated StatVars often use `dcid:` while older/manual examples may use `dcs:` for the same core nodes.

## Do Not Rules

- `MUST`: Do not encode subgroup dimensions only in the DCID or `name`; add explicit constraint properties. Evidence: `EX-DEMO-AGE-GENDER-COUNT-001`.
- `MUST`: Do not put observation date, observation place, source URL, raw file name, or unit in StatVar constraints.
- `MUST`: Do not put denominator text in `name` or `description` without `measurementDenominator` when the value is a rate, share, percent, or per-value metric. Evidence: `EX-DEMO-LITERACY-FRACTION-001`.
- `PREFER`: Do not use `measurementQualifier` for true population slices; use constraint properties. Evidence: `EX-EDU-STUDENT-ENROLLMENT-001`.
- `PREFER`: Do not leave placeholders, free-text constraints, or unresolved raw source labels in final MCF.

## Field Mapping

Use this decomposition before writing MCF:

| Incoming field kind | StatVar location |
| --- | --- |
| What is being counted/measured | `measuredProperty` |
| Population or event being measured | `populationType` |
| Aggregation/statistical form | `statType` |
| Subgroup dimensions | constraint properties |
| Seasonality, real/nominal, method, source adjustment | `measurementQualifier` or `measurementMethod` |
| Percent/share/per value denominator | `measurementDenominator` |

## Common StatVar Properties

- `populationType`: class being counted or measured, such as `Person`, `Student`, `EconomicActivity`, `ConsumerGoodsAndServices`, `MedicalConditionIncident`, `HousingUnit`.
- `measuredProperty`: the measured quantity, such as `count`, `amount`, `grossDomesticProduct`, `consumerPriceIndex`, `assessmentScore`, `temperature`.
- `statType`: how the measured values are summarized, such as `measuredValue`, `meanValue`, `medianValue`, `growthRate`, `marginOfError`, `sampleSize`, or percentile values.
- Constraint properties: semantic dimensions such as `age`, `gender`, `race`, `schoolGradeLevel`, `consumerGoodsCategory`, `naics`, `medicalCondition`, `causeOfDeath`, `tradePartner`.

## Choosing Constraint Properties

- `PREFER`: If the source field is a categorical slice of the population, model it as a constraint property. Evidence: `EX-DEMO-AGE-GENDER-COUNT-001`, `EX-EDU-STUDENT-ENROLLMENT-001`.
- `PREFER`: If the source field is a measurement method or qualifier, use `measurementMethod` or `measurementQualifier` rather than a constraint. Evidence: `EX-ECON-GDP-AMOUNT-001`, `EX-PRICE-CPI-LEVEL-001`.
- `PREFER`: If the source field names a denominator, create or reuse a denominator StatVar and use `measurementDenominator`. Evidence: `EX-DEMO-LITERACY-FRACTION-001`, `EX-ENV-EMISSIONS-PER-PERSON-001`.
- `PREFER`: Use range-compatible enum/value nodes. For example, age constraints should point to quantity range nodes such as `Years7Onwards`, not free text. Evidence: `EX-DEMO-LITERACY-FRACTION-001`.
- `OBSERVED`: Person StatVars commonly constrain by `age`, `gender`, `race`, `educationalAttainment`, `literacyStatus`, `placeOfResidenceClassification`.
- `OBSERVED`: Education StatVars commonly constrain by `schoolGradeLevel`, `schoolSubject`, `schoolType`, `gender`, `race`, `schoolLocationType`, `disabilityStatus`.
- `OBSERVED`: CPI StatVars commonly constrain by `consumer`, `consumerGoodsCategory`, and sometimes place-of-residence-style categories.

## Proposal Template

```mcf
Node: dcid:<Dcid>
typeOf: dcid:StatisticalVariable
name: "<optional readable name>"
populationType: dcid:<PopulationType>
measuredProperty: dcid:<MeasuredProperty>
statType: dcid:<StatType>
<constraintProperty>: dcid:<ConstraintValue>
measurementQualifier: dcid:<Qualifier>
measurementDenominator: dcid:<DenominatorStatVar>
```

Remove fields that do not apply. Do not include placeholders in final candidate MCF.

## Confidence

- `high`: all major fields match a close bundled example.
- `medium`: shape is clear, but one constraint or qualifier needs a new entity.
- `low`: population type, denominator, or measured property is ambiguous.
