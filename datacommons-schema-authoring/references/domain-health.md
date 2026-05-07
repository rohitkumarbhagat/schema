# Domain Guide: Health

Use this for disease, incidence, prevalence, case counts, mortality, births, medical status, hospital capacity, and health uncertainty.

## Rules

- `PREFER`: Use event-like populations for event counts, such as `MedicalConditionIncident`, `MortalityEvent`, or `BirthEvent`.
- `PREFER`: Put disease in `medicalCondition` for case counts and cause of death in `causeOfDeath` for mortality.
- `PREFER`: Use `medicalStatus` for statuses such as confirmed case or live birth when the status is part of the measured event.
- `PREFER`: Model mortality rates or health rates as numerator events divided by a denominator StatVar.
- `PREFER`: Use confidence interval stat types for uncertainty around a health fraction.
- `OBSERVED`: Health examples often keep the disease or condition as a constraint rather than making a separate measured property for each disease.

## Examples To Load

- Medical condition case count: `EX-HEALTH-CASE-COUNT-001`.
- Mortality count: `EX-HEALTH-MORTALITY-COUNT-001`.
- Mortality fraction/rate: `EX-HEALTH-MORTALITY-FRACTION-001`.
- Live birth count: `EX-HEALTH-LIVE-BIRTH-001`.
- Health confidence interval lower limit: `EX-HEALTH-CI-FRACTION-001`.
- Hospital beds per population: `EX-HEALTH-BEDS-PER-POPULATION-001`.
