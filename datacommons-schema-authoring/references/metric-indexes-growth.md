# Metric Shape: Indexes And Growth

Read this when the incoming value is CPI, a price index, an index point, inflation, annual growth, quarterly growth, percent change, or rate of change.

## Rules

- `MUST`: Use `statType: dcid:growthRate` when the source value is change over time rather than a level.
- `MUST`: Use `comparisonPeriod` for month-on-change, quarter-on-change, or year-on-change when the source defines the comparison window.
- `PREFER`: Use the domain measured property for index levels, such as `consumerPriceIndex`, with `statType: measuredValue`.
- `PREFER`: Use `measurementQualifier` for seasonal adjustment, nominal/real value, and adjusted variants.
- `PREFER`: Use `comparisonPeriod` when examples encode quarter-on-quarter or year-on-year comparison.
- `OBSERVED`: CPI level StatVars use `populationType: ConsumerGoodsAndServices`, `measuredProperty: consumerPriceIndex`, and constraints such as `consumer` and `consumerGoodsCategory`.

## Examples

CPI level:

```mcf
Node: dcid:SeasonallyUnadjusted_ConsumerPriceIndex_ConsumerGoodsAndServices_UrbanWageEarnerAndClericalWorker_AirlineFare
typeOf: dcid:StatisticalVariable
populationType: dcid:ConsumerGoodsAndServices
measuredProperty: dcid:consumerPriceIndex
measurementQualifier: dcid:BLSSeasonallyUnadjusted
statType: dcid:measuredValue
consumer: dcid:UrbanWageEarnerAndClericalWorker
consumerGoodsCategory: dcid:AirlineFare
```

Evidence: `stat_vars/us_cpi_stat_vars.mcf:1`

CPI month-on-change:

```mcf
Node: dcid:GrowthRate_ConsumerPriceIndex_ConsumerGoodsAndServices_UrbanConsumer_AllItems_MonthOnChange
typeOf: dcid:StatisticalVariable
populationType: dcid:ConsumerGoodsAndServices
measuredProperty: dcid:consumerPriceIndex
statType: dcid:growthRate
comparisonPeriod: dcid:MonthOnChange
consumer: dcid:UrbanConsumer
consumerGoodsCategory: dcid:AllItems
```

Evidence pattern: `stat_vars/bls_cpi_category_statvars.mcf:19134`

GDP growth:

```mcf
Node: dcid:Adjusted_GrowthRate_GrossDomesticProduct_EconomicActivity_QuarterOnChange
typeOf: dcid:StatisticalVariable
comparisonPeriod: dcid:QuarterOnChange
populationType: dcid:EconomicActivity
statType: dcid:growthRate
measuredProperty: dcid:grossDomesticProduct
measurementQualifier: dcid:Adjusted
```

Evidence: `stat_vars/oecd_gdp_statvar.mcf:1`

CPI category:

```mcf
Node: dcid:ConsumerPriceIndex_ConsumerGoodsAndServices_BreadAndCereals_Rural
typeOf: dcid:StatisticalVariable
populationType: dcid:ConsumerGoodsAndServices
measuredProperty: dcid:consumerPriceIndex
statType: dcid:measuredValue
consumerGoodsCategory: dcid:BreadAndCereals
placeOfResidenceClassification: dcid:Rural
```

Evidence: `stat_vars/rwanda_statvars.mcf:4410`

## Mistakes

- Do not model CPI as a monetary amount; it is an index level unless the source value is explicitly a price.
- Do not use `growthRate` for a level such as "CPI index value".
- Do not omit `comparisonPeriod` for growth/change metrics when the source specifies month, quarter, or year comparison.
- Do not use `measurementDenominator` for ordinary growth rates unless the source defines a denominator StatVar.
