# Domain Guide: Demographics

Use this for population, person, household, age, gender, race, and literacy concepts.

## Rules

- `PREFER`: Use `populationType: dcid:Person` for population counts and person shares.
- `PREFER`: Put age, gender, race, and literacy status as explicit constraints when they define the subgroup.
- `PREFER`: Model literacy rates as a count numerator plus `measurementDenominator`; do not create a generic `literacyRate` measured property for the StatVar.
- `PREFER`: Use `populationType: dcid:Household` for household counts and household income.
- `OBSERVED`: Person count DCIDs start with `Count_Person` and append constraints such as age and gender.

## Do Not Rules

- `MUST`: Do not model literacy rate as a generic `literacyRate` measured property; use count over `measurementDenominator`. Evidence: `EX-DEMO-LITERACY-FRACTION-001`.
- `MUST`: Do not hide age, gender, race, or literacy status only in the DCID when they define the subgroup. Evidence: `EX-DEMO-AGE-GENDER-COUNT-001`.
- `PREFER`: Do not use `Person` for household-level concepts such as household count or household income. Evidence: `EX-DEMO-HOUSEHOLD-COUNT-001`, `EX-DEMO-HOUSEHOLD-INCOME-001`.

## Examples To Load

- Total person count: `EX-DEMO-POP-COUNT-001`.
- Person count by age and gender: `EX-DEMO-AGE-GENDER-COUNT-001`.
- Household count: `EX-DEMO-HOUSEHOLD-COUNT-001`.
- Household income: `EX-DEMO-HOUSEHOLD-INCOME-001`.
- Female literacy fraction: `EX-DEMO-LITERACY-FRACTION-001`.
