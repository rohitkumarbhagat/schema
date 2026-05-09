# Metric Guide: Fractions And Denominators

Use this when the incoming value is a percent, percentage, share, rate, ratio, per-capita amount, per-GDP amount, or normalized amount.

## Rules

- `MUST`: Identify the numerator concept and denominator concept before writing MCF.
- `MUST`: Use `measurementDenominator` for the denominator StatVar.
- `PREFER`: Keep `measuredProperty` tied to the numerator concept, commonly `count`, `amount`, or `percent`.
- `PREFER`: Make the denominator a reusable StatVar when it is a common total such as `Count_Person` or GDP.
- `PREFER`: Put numerator constraints on the numerator StatVar and denominator constraints inside the denominator StatVar DCID.
- `OBSERVED`: Fraction/rate DCIDs commonly include `AsAFractionOf_<DenominatorStatVar>`.

## Do Not Rules

- `MUST`: Do not model a percent, share, rate, per-capita value, or per-GDP value without `measurementDenominator`. Evidence: `EX-DEMO-LITERACY-FRACTION-001`, `EX-ENV-EMISSIONS-PER-PERSON-001`.
- `MUST`: Do not replace the numerator concept with a generic `rate` measured property when the examples model numerator count or amount over a denominator. Evidence: `EX-HEALTH-MORTALITY-FRACTION-001`.
- `PREFER`: Do not put denominator wording only in `name`, `description`, or the DCID; make the denominator machine-readable. Evidence: `EX-HEALTH-BEDS-PER-POPULATION-001`.

## Examples To Load

- Literacy fraction with age, gender, and literacy status: `EX-DEMO-LITERACY-FRACTION-001`.
- Dropout rate: `EX-EDU-DROPOUT-FRACTION-001`.
- Mortality fraction/rate: `EX-HEALTH-MORTALITY-FRACTION-001`.
- Health confidence interval for a fraction: `EX-HEALTH-CI-FRACTION-001`.
- Emissions per person: `EX-ENV-EMISSIONS-PER-PERSON-001`.
- Hospital beds per population: `EX-HEALTH-BEDS-PER-POPULATION-001`.
