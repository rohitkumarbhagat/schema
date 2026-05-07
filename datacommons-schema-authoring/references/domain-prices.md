# Domain Guide: Prices

Use this for CPI, inflation, consumer price index levels, price indexes, retail prices, and commodity prices.

## Rules

- `MUST`: Distinguish CPI level from CPI inflation. CPI inflation should cite a growth example, not only a CPI level example.
- `PREFER`: Use `populationType: dcid:ConsumerGoodsAndServices` and `measuredProperty: dcid:consumerPriceIndex` for CPI.
- `PREFER`: Put consumer scope in `consumer` and item/category scope in `consumerGoodsCategory`.
- `PREFER`: Use `comparisonPeriod` for month-on-change, year-on-change, and similar inflation concepts.
- `PREFER`: Use `retailPrice` for direct sale price metrics and price-index properties for indexed commodity prices.
- `OBSERVED`: Price index examples often include category constraints even when the input label says all-items.

## Examples To Load

- CPI level: `EX-PRICE-CPI-LEVEL-001`.
- CPI growth or inflation: `EX-PRICE-CPI-GROWTH-001`.
- CPI category level: `EX-PRICE-CPI-CATEGORY-001`.
- Retail price: `EX-PRICE-RETAIL-001`.
- Commodity price index: `EX-PRICE-COMMODITY-INDEX-001`.
