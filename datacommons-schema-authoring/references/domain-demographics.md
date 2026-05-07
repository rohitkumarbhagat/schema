# Domain Guide: Demographics

Use this for population, person, household, age, gender, race, and literacy concepts.

## Rules

- `PREFER`: Use `populationType: dcid:Person` for population counts and person shares.
- `PREFER`: Put age, gender, race, and literacy status as explicit constraints when they define the subgroup.
- `PREFER`: Model literacy rates as a count numerator plus `measurementDenominator`; do not create a generic `literacyRate` measured property for the StatVar.
- `PREFER`: Use `populationType: dcid:Household` for household counts and household income.
- `OBSERVED`: Person count DCIDs start with `Count_Person` and append constraints such as age and gender.

## Examples To Load

- Total person count: `EX-DEMO-POP-COUNT-001`.
- Person count by age and gender: `EX-DEMO-AGE-GENDER-COUNT-001`.
- Household count: `EX-DEMO-HOUSEHOLD-COUNT-001`.
- Household income: `EX-DEMO-HOUSEHOLD-INCOME-001`.
- Female literacy fraction: `EX-DEMO-LITERACY-FRACTION-001`.
