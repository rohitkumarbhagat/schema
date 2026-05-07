# Domain: Health

Read this for disease, mortality, morbidity, prevalence, incidence, medical conditions, births, live births, pregnancy events, health behaviors, hospital beds, and CDC/WHO-style indicators.

## Cues

Death, mortality, cause of death, disease, case, incidence, prevalence, rate, hospital, bed, birth, live birth, pregnancy, medical condition, screening, smoking, asthma, confidence interval.

## Rules

- `MUST`: Distinguish people, medical-condition incidents, mortality events, birth events, and pregnancy events.
- `MUST`: Use `MortalityEvent` plus `causeOfDeath` for deaths.
- `MUST`: Use `MedicalConditionIncident` plus `medicalCondition` and/or `incidentType` for cases.
- `MUST`: Use `BirthEvent` plus `medicalStatus: LiveBirth` for natality/live births.
- `PREFER`: Use `medicalCondition`, `causeOfDeath`, `healthBehavior`, `gender`, `age`, and related constraints instead of embedding disease names in a free-text field.
- `PREFER`: Use denominator StatVars for prevalence, incidence rates, birth shares, and per-population health rates.
- `PREFER`: Match denominator filters to numerator filters when the numerator is age/sex/race constrained.
- `PREFER`: Use separate uncertainty StatVars for confidence limits and sample size.
- `OBSERVED`: CDC prevalence examples create parallel StatVars for lower limit, upper limit, and sample size.
- `OBSERVED`: WHO indicators often introduce source-specific classes/properties for specialized health concepts.
- `OBSERVED`: Some WHO GHO source-series rates preserve source shape as `measuredProperty: value` and source-specific populations instead of DC-native denominator StatVars.

## Examples

- `core/cdc.mcf:252`: `CrudePrevalence` measurement method/qualifier pattern.
- `core/cdc.mcf:257`: `AgeAdjustedPrevalence`.
- `core/cdc_nndss_diseases.mcf:65`: disease entity with external IDs.
- `stat_vars/cdc_nndss_weekly.mcf:1`: NNDSS case count with `MedicalConditionIncident`.
- `stat_vars/cdc_nndss_annual.mcf:222`: confirmed case with `medicalStatus`.
- `stat_vars/cdc_mortality_ucd_stat_vars.mcf:3`: mortality count with `MortalityEvent` and `causeOfDeath`.
- `stat_vars/cdc_mortality_ucd_stat_vars.mcf:11`: mortality fraction/rate with denominator.
- `stat_vars/CDC_Mortality_UnderlyingCause_SingleRace_stat_vars.mcf:1`: mortality by race/gender.
- `stat_vars/cdc_wonder_natality.mcf:1`: live births with `BirthEvent` and `medicalStatus: LiveBirth`.
- `stat_vars/cdc_stat_vars.mcf:112`: prevalence StatVar naming by age/gender/screening.
- `stat_vars/cdc_stat_vars.mcf:862`: confidence interval lower limit for live-birth fraction.
- `stat_vars/cdc_stat_vars.mcf:1646`: PRAMS maternal behavior percent with live-birth denominator.
- `stat_vars/Mongolia_Health_Statvars.mcf:88`: hospital beds as a fraction of population.
- `stat_vars/CDC_Mortality_UnderlyingCause_SingleRace_stat_vars.mcf`: mortality event patterns.
- `stat_vars/who_stat_vars.mcf:2`: WHO prevalence examples by gender.
- `stat_vars/who_covid19_stat_vars.mcf:1`: COVID incident/vaccine qualifiers.
- `stat_vars/manual_un_who_stat_vars.mcf:202867`: WHO source-series rate shape.

## Mistakes

- Do not use `Person` when the count is of deaths, cases, birth events, hospital beds, or medical incidents.
- Do not put mortality causes in `medicalCondition`.
- Do not make disease concepts themselves the measured StatVar.
- Do not model prevalence as a simple count unless the source value is a count.
- Do not discard age adjustment or crude/adjusted distinctions; use qualifiers/methods.
- Do not convert every WHO "per 1000" or "per 100K" name into `measurementDenominator`; some WHO imports preserve source-series shape.
