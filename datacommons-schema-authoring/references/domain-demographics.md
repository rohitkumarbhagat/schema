# Domain: Demographics

Read this for people, population, households, age, gender, race, literacy, residence type, social category, and related demographic slices.

## Cues

Population, person, household, age band, sex/gender, race, ethnicity, caste/social category, literacy, educational attainment, urban/rural, marital status, citizenship, nativity.

## Rules

- `MUST`: Counts use `measuredProperty: count` plus `statType: measuredValue`.
- `MUST`: Qualifiers must be explicit properties such as `gender`, `age`, `race`, `ethnicity`, `literacyStatus`, or `householdType`; the DCID alone is not enough.
- `MUST`: Use `Person` for people, `Household` for households, and specific event classes only when counting events.
- `PREFER`: Use `count` plus constraints for population subgroups.
- `PREFER`: Model literacy rates as a count numerator with `literacyStatus: Literate` and a `measurementDenominator` for the base population.
- `PREFER`: Use existing demographic constraints: `age`, `gender`, `race`, `ethnicity`, `educationalAttainment`, `literacyStatus`, `placeOfResidenceClassification`, `socialCategory`.
- `PREFER`: For household race-like concepts, use explicit household properties such as `householderRace` when the source is about the householder.
- `OBSERVED`: India literacy StatVars use `Years7Onwards` for age and separate denominator StatVars for female/male/rural/urban bases.
- `OBSERVED`: Margin of error is modeled as a separate StatVar with `statType: marginOfError`.

## Examples

- `stat_vars/india_literacy_statvar.mcf:317`: female literacy fraction with `age`, `gender`, `literacyStatus`, and `measurementDenominator`.
- `stat_vars/indonesia_statvar.mcf:10`: female literacy fraction for `Person_15OrMoreYears`.
- `stat_vars/us_census_pep_stat_var.mcf:1`: total `Count_Person`.
- `stat_vars/us_census_pep_stat_var.mcf:9`: `Count_Person_Female` with `gender`.
- `stat_vars/usc_s0101_stat_vars.mcf:32`: person count constrained by age and gender.
- `stat_vars/cdc_social_vulnerability_index_stat_vars.mcf:16`: age-share pattern, `Count_Person_0To17Years_AsAFractionOf_Count_Person`.
- `stat_vars/manual_india_census_primary.mcf:321`: count-only literacy alternative, useful when input is a count rather than a rate.
- `stat_vars/usc_s1901_stat_vars.mcf:1`: household count pattern.
- `stat_vars/usc_s1901_stat_vars.mcf:184`: median household income pattern.
- `core/dcschema.mcf:3044`: `literacyStatus` property for persons/households.

## Mistakes

- Do not answer "literacy rate" with a count-only StatVar.
- Do not use `core/dcschema.mcf` `literacyRate` property as if it were a reusable generic StatVar.
- Do not use `totalPopulation` as `measuredProperty` for normal demographic counts; examples use `count`.
- Do not add geography as a constraint when geography is only the observation location.
- Do not confuse `Household` population with `Person` population living in households.
- Treat Hispanic/Latino carefully; examples may use race, ethnicity, or composite values.
