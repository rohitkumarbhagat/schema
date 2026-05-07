# Metric Guide: Scores And Uncertainty

Use this when the incoming value is an assessment score, mean score, percentile, margin of error, confidence interval, sample size, rank, or uncertainty statistic.

## Rules

- `MUST`: Put the statistic form in `statType`, not in a generic qualifier, when a matching stat type exists.
- `PREFER`: Use `meanValue` or another aggregation stat type for average scores.
- `PREFER`: Use `marginOfError`, `confidenceIntervalLowerLimit`, or `confidenceIntervalUpperLimit` for uncertainty values rather than creating a new measured property.
- `PREFER`: Keep the measured concept the same as the underlying value when modeling uncertainty.
- `OBSERVED`: Education score StatVars use `assessmentScore` with student constraints such as subject and grade.

## Examples To Load

- Mean assessment score: `EX-EDU-ASSESSMENT-MEAN-001`.
- Rent margin of error: `EX-HOUSING-RENT-MOE-001`.
- Health confidence interval lower limit: `EX-HEALTH-CI-FRACTION-001`.
