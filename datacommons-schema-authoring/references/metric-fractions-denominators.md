# Metric Shape: Fractions And Denominators

Read this when the incoming value is a percent, share, proportion, prevalence, per-capita value, per-GDP value, rate as a fraction, or "X as a fraction of Y".

## Rules

- `MUST`: Identify the numerator StatVar shape and denominator StatVar shape.
- `MUST`: Use `measurementDenominator` for the denominator.
- `PREFER`: Keep numerator constraints on the StatVar and make the denominator as broad as the source definition requires.
- `PREFER`: Include the denominator in the DCID with `AsAFractionOf` or `AsFractionOf` when nearby examples do.
- `OBSERVED`: Many percentage StatVars still use `statType: measuredValue`; the ratio behavior comes from `measurementDenominator`.
- `OBSERVED`: Per-capita and per-GDP StatVars use `measurementDenominator` with `Count_Person` or a GDP StatVar/property.

## Examples

Literacy rate:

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

Evidence: `stat_vars/india_literacy_statvar.mcf:317`

Emissions per person:

```mcf
Node: dcid:Annual_Amount_Emissions_CarbonDioxide_AsAFractionOf_Count_Person
typeOf: dcid:StatisticalVariable
populationType: dcid:Emissions
measuredProperty: dcid:amount
statType: dcid:measuredValue
measurementDenominator: dcid:Count_Person
emittedThing: dcid:CarbonDioxide
```

Evidence: `stat_vars/air_ghg_emissions_stat_vars.mcf:10`

Education spending as share of GDP:

```mcf
Node: dcid:Amount_EconomicActivity_ExpenditureActivity_EducationExpenditure_Government_AsFractionOf_Amount_EconomicActivity_GrossDomesticProduction_Nominal
typeOf: dcid:StatisticalVariable
populationType: dcid:EconomicActivity
measuredProperty: dcid:amount
statType: dcid:measuredValue
measurementDenominator: dcid:Amount_EconomicActivity_GrossDomesticProduction_Nominal
```

Evidence: `stat_vars/manual_wdi_stat_vars.mcf:147`

## Mistakes

- Do not set `statType: growthRate` just because the source says "rate"; many rates are fractions over a denominator.
- Do not omit the denominator for percentages if the source defines the base population.
- Do not use the numerator population as the denominator when source language says "of all people", "of live births", "of GDP", or similar.
