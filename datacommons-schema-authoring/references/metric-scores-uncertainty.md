# Metric Shape: Scores And Uncertainty

Read this when the incoming value is a score, rank, percentile, margin of error, confidence interval, standard error, standard deviation, sample size, or survey uncertainty value.

## Rules

- `MUST`: Keep uncertainty values as separate StatVars when examples do so, not as annotations on the main StatVar.
- `PREFER`: Use `measuredProperty` for the underlying score or measured concept, then use `statType` for summary or uncertainty form.
- `PREFER`: Use `statType: marginOfError`, `stdError`, `stdDeviationValue`, `sampleSize`, `confidenceIntervalLowerLimit`, or `confidenceIntervalUpperLimit` when the source value is that statistic.
- `PREFER`: Use education score constraints such as `schoolSubject`, `schoolGradeLevel`, and `subjectAssessmentScale`.
- `OBSERVED`: NAEP-style assessment StatVars use `populationType: Student`, `measuredProperty: assessmentScore`, and stat types for mean, percentiles, or standard deviation.
- `OBSERVED`: CDC survey outputs create separate StatVars for confidence interval lower limit, upper limit, and sample size.

## Examples

Student assessment score:

```mcf
Node: dcid:Mean_AssessmentScore_Student_Mathematics_Grade4
typeOf: dcid:StatisticalVariable
populationType: dcid:Student
measuredProperty: dcid:assessmentScore
statType: dcid:meanValue
schoolSubject: dcid:Mathematics
schoolGradeLevel: dcid:Grade4
```

Evidence pattern: `stat_vars/naep_education_performance.mcf:356251`

Survey margin of error:

```mcf
Node: dcid:Monthly_MarginOfError_GrossRent_HousingUnit
typeOf: dcid:StatisticalVariable
populationType: schema:HousingUnit
measuredProperty: dcid:grossRent
statType: dcid:marginOfError
```

Evidence: `stat_vars/usc_b25031_stat_vars.mcf:8`

Confidence interval for a fraction:

```mcf
Node: dcid:ConfidenceIntervalLowerLimit_Percent_LiveBirthPregnancyEvent_AnyBreastfeedingAt8Weeks_8WeeksAfterPregnancy_AsAFractionOf_Count_BirthEvent_LiveBirth
typeOf: dcs:StatisticalVariable
populationType: dcs:LiveBirthPregnancyEvent
measuredProperty: dcs:percent
statType: dcs:confidenceIntervalLowerLimit
measurementDenominator: dcs:Count_BirthEvent_LiveBirth
```

Evidence: `stat_vars/cdc_stat_vars.mcf:862`

## Mistakes

- Do not fold margin of error into the main measured StatVar.
- Do not treat confidence interval or sample size StatVars as measured prevalence values.
- Do not model a score as `count` unless the source score is actually a count.
- Do not omit the original measured property for uncertainty StatVars; the uncertainty is about a measurement, not the population itself.
