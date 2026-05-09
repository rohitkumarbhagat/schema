# Metric Guide: Indexes And Growth

Use this when the incoming value is an index level, CPI, inflation, month-on-change, year-on-change, percentage change, or GDP growth.

## Rules

- `MUST`: Separate index levels from growth rates. A CPI value uses `statType: measuredValue`; CPI inflation uses `statType: growthRate`.
- `MUST`: Use `comparisonPeriod` for growth/change periods such as month-on-change, quarter-on-change, or year-on-change.
- `PREFER`: Use `measuredProperty: dcid:consumerPriceIndex` for CPI level and CPI inflation.
- `PREFER`: Use `measurementQualifier` for seasonally adjusted/unadjusted, nominal/real, and adjusted/unadjusted distinctions.
- `PREFER`: Put CPI population/category slices in `consumer` and `consumerGoodsCategory`.
- `OBSERVED`: Index examples often keep the index subject as `populationType` and the index itself as `measuredProperty`.

## Do Not Rules

- `MUST`: Do not model CPI inflation or percent change as a CPI level; use `growthRate` and `comparisonPeriod`. Evidence: `EX-PRICE-CPI-GROWTH-001`.
- `MUST`: Do not omit `comparisonPeriod` when the input says month-on-change, quarter-on-change, year-on-change, or similar. Evidence: `EX-ECON-GDP-GROWTH-001`.
- `PREFER`: Do not use a direct price property such as `retailPrice` for an index level. Evidence: `EX-PRICE-CPI-LEVEL-001`, `EX-PRICE-RETAIL-001`.

## Examples To Load

- CPI level: `EX-PRICE-CPI-LEVEL-001`.
- CPI month-on-change inflation: `EX-PRICE-CPI-GROWTH-001`.
- CPI category slice: `EX-PRICE-CPI-CATEGORY-001`.
- Commodity price index: `EX-PRICE-COMMODITY-INDEX-001`.
- GDP growth: `EX-ECON-GDP-GROWTH-001`.
