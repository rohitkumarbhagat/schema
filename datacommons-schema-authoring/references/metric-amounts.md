# Metric Shape: Amounts

Read this when the incoming value is money, value, revenue, expenditure, wages, debt, GDP, consumption, production, imports, exports, or physical amount.

## Rules

- `MUST`: Distinguish the measured amount from the population/activity it is attached to.
- `PREFER`: Use `measuredProperty: dcid:amount` for generic monetary amounts when the domain-specific property is represented through constraints such as `activitySource`.
- `PREFER`: Use domain-specific measured properties such as `grossDomesticProduct`, `imports`, `exports`, `revenue`, `wagesAnnual`, or `consumption` when close examples use them.
- `PREFER`: Use `measurementQualifier` for nominal, real, adjusted, annual, or monthly qualifiers.
- `OBSERVED`: GDP examples use either `measuredProperty: dcid:grossDomesticProduct` or `measuredProperty: dcid:amount` plus `activitySource: dcid:GrossDomesticProduction`.

## Examples

GDP amount:

```mcf
Node: dcid:Amount_EconomicActivity_GrossDomesticProduction_Nominal
typeOf: dcs:StatisticalVariable
populationType: dcs:EconomicActivity
measuredProperty: dcs:amount
measurementQualifier: dcs:Nominal
statType: dcs:measuredValue
activitySource: dcs:GrossDomesticProduction
```

Evidence: `stat_vars/name_description_update.mcf:29`

Industry GDP amount:

```mcf
Node: dcid:USStateQuarterlyIndustryGDP_NAICS_321_327_339
typeOf: dcs:StatisticalVariable
populationType: dcs:EconomicActivity
activitySource: dcs:GrossDomesticProduction
measuredProperty: dcs:amount
measurementQualifier: dcs:Nominal
statType: dcs:measuredValue
naics: dcid:NAICS/321_327-339
```

Evidence: `stat_vars/bea_us_gdp_quarterly_stat_vars.mcf:1`

Trade amount:

```mcf
Node: dcid:Annual_TwoWayTrade_EconomicActivity_CountryUSA
typeOf: dcid:StatisticalVariable
populationType: dcid:EconomicActivity
measuredProperty: dcid:amount
statType: dcid:measuredValue
tradePartner: dcid:country/USA
```

Evidence: `stat_vars/us_ita_stat_vars.mcf:1`

## Mistakes

- Do not encode currency as a constraint unless the source concept is explicitly about exchange rate or currency category. Currency usually belongs to observations.
- Do not use `count` for monetary totals.
- Do not use `grossDomesticProduct` as a denominator unless the metric is explicitly "as percent/share of GDP".
