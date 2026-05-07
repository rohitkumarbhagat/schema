# Examples: Demographic StatVars

These examples are minimized frozen MCF snippets for demographic StatVar authoring.

## EX-DEMO-POP-COUNT-001

Use for: total population, person count.

Rules supported:
- `PREFER`: Use `Person` as the population for population counts.
- `PREFER`: Use `count` plus `measuredValue` for direct counts.

MCF:

```mcf
Node: dcid:Count_Person
typeOf: dcid:StatisticalVariable
populationType: dcid:Person
measuredProperty: dcid:count
statType: dcid:measuredValue
```

## EX-DEMO-AGE-GENDER-COUNT-001

Use for: population by age and gender.

Rules supported:
- `PREFER`: Put age and gender as explicit constraints.
- `OBSERVED`: Constraint tokens are appended to `Count_Person` DCIDs.

MCF:

```mcf
Node: dcid:Count_Person_15To44Years_Female
typeOf: dcid:StatisticalVariable
populationType: dcid:Person
measuredProperty: dcid:count
statType: dcid:measuredValue
age: dcid:Years15To44
gender: dcid:Female
```

## EX-DEMO-HOUSEHOLD-COUNT-001

Use for: household count.

Rules supported:
- `PREFER`: Use `Household` as the population for household counts.
- `PREFER`: Use direct count shape.

MCF:

```mcf
Node: dcid:Count_Household
typeOf: dcid:StatisticalVariable
populationType: dcid:Household
measuredProperty: dcid:count
statType: dcid:measuredValue
```

## EX-DEMO-HOUSEHOLD-INCOME-001

Use for: median household income.

Rules supported:
- `PREFER`: Use `Household` when the income is household-level.
- `PREFER`: Put median/mean in `statType`.

MCF:

```mcf
Node: dcid:Median_Income_Household
typeOf: dcid:StatisticalVariable
populationType: dcid:Household
measuredProperty: dcid:income
statType: dcid:medianValue
```

## EX-DEMO-LITERACY-FRACTION-001

Use for: literacy rate, percent literate, share literate.

Rules supported:
- `PREFER`: Model literacy rates as count numerator plus `measurementDenominator`.
- `PREFER`: Put `literacyStatus`, `age`, and `gender` as explicit constraints.

MCF:

```mcf
Node: dcid:Count_Person_7OrMoreYears_Female_Literate_AsAFractionOf_Count_Person_7OrMoreYears_Female
typeOf: dcid:StatisticalVariable
populationType: dcid:Person
measuredProperty: dcid:count
statType: dcid:measuredValue
measurementDenominator: dcid:Count_Person_7OrMoreYears_Female
age: dcid:Years7Onwards
gender: dcid:Female
literacyStatus: dcid:Literate
```
