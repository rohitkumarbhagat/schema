# Examples: Price StatVars

These examples are minimized frozen MCF snippets for price and index StatVar authoring.

## EX-PRICE-CPI-LEVEL-001

Use for: CPI level, consumer price index value.

Rules supported:
- `PREFER`: Use `ConsumerGoodsAndServices` for CPI population.
- `PREFER`: Use `consumerPriceIndex` with `measuredValue` for CPI levels.
- `PREFER`: Put consumer scope and item category as explicit constraints.

MCF:

```mcf
Node: dcid:SeasonallyUnadjusted_ConsumerPriceIndex_ConsumerGoodsAndServices_UrbanWageEarnerAndClericalWorker_AllItems
typeOf: dcid:StatisticalVariable
populationType: dcid:ConsumerGoodsAndServices
measuredProperty: dcid:consumerPriceIndex
statType: dcid:measuredValue
measurementQualifier: dcid:BLSSeasonallyUnadjusted
consumer: dcid:UrbanWageEarnerAndClericalWorker
consumerGoodsCategory: dcid:AllItems
```

## EX-PRICE-CPI-GROWTH-001

Use for: CPI inflation, month-on-change CPI growth.

Rules supported:
- `MUST`: CPI inflation uses `statType: dcid:growthRate`.
- `MUST`: CPI growth specifies `comparisonPeriod`.

MCF:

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

## EX-PRICE-CPI-CATEGORY-001

Use for: CPI level by category and residence/consumer scope.

Rules supported:
- `PREFER`: Model CPI category as `consumerGoodsCategory`.
- `PREFER`: Use constraints for category and consumer group.

MCF:

```mcf
Node: dcid:ConsumerPriceIndex_ConsumerGoodsAndServices_Rural_BreadAndCereals
typeOf: dcid:StatisticalVariable
populationType: dcid:ConsumerGoodsAndServices
measuredProperty: dcid:consumerPriceIndex
statType: dcid:measuredValue
consumer: dcid:RuralConsumer
consumerGoodsCategory: dcid:BreadAndCereals
```

## EX-PRICE-RETAIL-001

Use for: retail electricity price or direct retail price.

Rules supported:
- `PREFER`: Use price-specific measured properties for direct prices.
- `PREFER`: Put consuming sector as a constraint when supplied.

MCF:

```mcf
Node: dcid:Mean_RetailPrice_Electricity_Residential
typeOf: dcid:StatisticalVariable
populationType: dcid:Electricity
measuredProperty: dcid:retailPrice
statType: dcid:meanValue
consumingSector: dcid:ResidentialSector
```

## EX-PRICE-COMMODITY-INDEX-001

Use for: commodity price index.

Rules supported:
- `PREFER`: Keep commodity/product identity as a constraint or population slice.
- `PREFER`: Use index measured properties for indexed prices.

MCF:

```mcf
Node: dcid:PriceIndex_Commodity_CrudeOil
typeOf: dcid:StatisticalVariable
populationType: dcid:Commodity
measuredProperty: dcid:priceIndex
statType: dcid:measuredValue
commodity: dcid:CrudeOil
```
