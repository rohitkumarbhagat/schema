# Domain: Prices

Read this for CPI, price index, inflation, consumer goods/services, basket categories, index base periods, and price-change series.

## Cues

CPI, consumer price index, inflation, price level, market basket, goods category, urban wage earner, seasonally adjusted, unadjusted, all items, base period.

## Rules

- `MUST`: CPI index levels use index semantics, not monetary amount semantics.
- `MUST`: CPI change or inflation rates use `statType: growthRate` plus `comparisonPeriod` such as `MonthOnChange` or `YearOnChange`.
- `MUST`: Put BLS seasonal adjustment in `measurementQualifier`.
- `MUST`: Put CPI-U/CPI-W audience in `consumer`.
- `PREFER`: Use `populationType: ConsumerGoodsAndServices` and `measuredProperty: consumerPriceIndex` for CPI.
- `PREFER`: Use `consumerGoodsCategory` for item/category slices.
- `PREFER`: Use `consumer` for BLS consumer group slices.
- `PREFER`: Use `measurementQualifier` for seasonal adjustment.
- `PREFER`: For actual price levels, use domain-specific price properties such as `retailPrice`; do not force them into CPI.
- `PREFER`: For commodity price indexes, use `populationType: Commodity`, `measuredProperty: index`, and `measurementQualifier: Nominal` or `RealValue`.
- `OBSERVED`: CPI category files create many StatVars by combining consumer group, category, and sometimes urban/rural/imported/local constraints.

## Examples

- `core/bls.mcf:301`: defines `consumerPriceIndex`.
- `core/bls.mcf:240`: BLS seasonal adjustment enum and adjusted/unadjusted qualifiers.
- `core/us_bls_cpi_schema.mcf:1183`: BLS CPI category enum examples.
- `core/us_bls_cpi_schema.mcf:1`: CPI facets including `consumer` and `consumerGoodsCategory`.
- `core/bls_item.mcf:1`: raw BLS item-code nodes.
- `stat_vars/us_cpi_stat_vars.mcf:1`: seasonally unadjusted CPI for urban wage earners and airline fare.
- `stat_vars/bls_cpi_category_statvars.mcf:1`: CPI-U adjusted level.
- `stat_vars/bls_cpi_category_statvars.mcf:19134`: month-on-change CPI growth rate.
- `stat_vars/bls_cpi_category_statvars.mcf:19541`: year-on-change CPI growth rate.
- `stat_vars/rwanda_statvars.mcf:4394`: generic CPI all-items pattern.
- `stat_vars/rwanda_statvars.mcf:4410`: CPI for bread and cereals, rural.
- `stat_vars/eia_electricity.mcf:7917`: actual retail price with `retailPrice`.
- `stat_vars/WorldBank_CommodityMarket_stat_vars.mcf:1`: commodity price index pattern.

## Mistakes

- Do not use `count` or `amount` for CPI index values.
- Do not turn CPI category labels into free-text names; use or propose category enum values.
- Do not confuse price level with growth/inflation. Load `metric-indexes-growth.md` when the source says change or inflation.
- Do not collapse index level and percent change; levels are `measuredValue`, changes are `growthRate`.
- Do not confuse BLS item codes with CPI category enums.
