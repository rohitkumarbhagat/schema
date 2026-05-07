# Metric Guide: Counts

Use this when the incoming value is a number of people, households, schools, events, incidents, facilities, births, deaths, or other countable things.

## Rules

- `MUST`: Use `measuredProperty: dcid:count` for counts unless the source concept clearly names a different measured property.
- `PREFER`: Use `statType: dcid:measuredValue` for direct counts.
- `PREFER`: Choose the thing being counted as `populationType`; do not make it only a constraint.
- `PREFER`: Put subgroups such as age, gender, school level, facility type, disease, crash type, or crime type in explicit constraints.
- `OBSERVED`: DCIDs usually start with `Count_` followed by population type and constraints.

## Examples To Load

- Total population: `EX-DEMO-POP-COUNT-001`.
- Age/gender population count: `EX-DEMO-AGE-GENDER-COUNT-001`.
- Household count: `EX-DEMO-HOUSEHOLD-COUNT-001`.
- School count: `EX-EDU-SCHOOL-COUNT-001`.
- Disease case count: `EX-HEALTH-CASE-COUNT-001`.
- Mortality count: `EX-HEALTH-MORTALITY-COUNT-001`.
- Civic structure count: `EX-INFRA-CIVIC-STRUCTURE-COUNT-001`.
- Crash incident count: `EX-SAFETY-CRASH-INCIDENT-001`.
- Hate crime incident count: `EX-SAFETY-HATE-CRIME-001`.
