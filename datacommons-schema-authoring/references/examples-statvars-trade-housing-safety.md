# Examples: Trade, Housing, Infrastructure, And Safety StatVars

These examples are minimized frozen MCF snippets for trade, housing, infrastructure, and safety StatVar authoring.

## EX-TRADE-TWOWAY-001

Use for: two-way trade value with a partner.

Rules supported:
- `PREFER`: Use `EconomicActivity` and `amount` for trade value.
- `PREFER`: Put partner in `tradePartner`.

MCF:

```mcf
Node: dcid:Annual_TwoWayTrade_EconomicActivity_CountryUSA
typeOf: dcid:StatisticalVariable
populationType: dcid:EconomicActivity
measuredProperty: dcid:amount
statType: dcid:measuredValue
tradePartner: dcid:country/USA
```

## EX-TRADE-IMPORTS-PRODUCT-001

Use for: import value by product.

Rules supported:
- `PREFER`: Put product identity in a product constraint.
- `PREFER`: Use import/source constraints for directional trade.

MCF:

```mcf
Node: dcid:Annual_Amount_Import_EconomicActivity_Wheat
typeOf: dcid:StatisticalVariable
populationType: dcid:EconomicActivity
measuredProperty: dcid:amount
statType: dcid:measuredValue
tradeFlow: dcid:Import
product: dcid:Wheat
```

## EX-HOUSING-RENT-MEDIAN-001

Use for: median gross rent.

Rules supported:
- `PREFER`: Use `schema:HousingUnit` for housing-unit rent values.
- `PREFER`: Use `medianValue` for median rent.

MCF:

```mcf
Node: dcid:Monthly_Median_GrossRent_HousingUnit
typeOf: dcid:StatisticalVariable
populationType: schema:HousingUnit
measuredProperty: dcid:grossRent
statType: dcid:medianValue
measurementQualifier: dcid:Monthly
```

## EX-HOUSING-RENT-MOE-001

Use for: margin of error of rent estimate.

Rules supported:
- `PREFER`: Use `marginOfError` as the stat type for MOE values.
- `PREFER`: Keep measured property and population aligned with the underlying estimate.

MCF:

```mcf
Node: dcid:MarginOfError_Monthly_Median_GrossRent_HousingUnit
typeOf: dcid:StatisticalVariable
populationType: schema:HousingUnit
measuredProperty: dcid:grossRent
statType: dcid:marginOfError
measurementQualifier: dcid:Monthly
```

## EX-INFRA-CIVIC-STRUCTURE-COUNT-001

Use for: school, road, civic structure, or public facility counts.

Rules supported:
- `PREFER`: Use a facility or civic structure population for infrastructure counts.
- `PREFER`: Put facility type as a constraint when supplied.

MCF:

```mcf
Node: dcid:Count_CivicStructure_EducationalInstitution
typeOf: dcid:StatisticalVariable
populationType: dcid:CivicStructure
measuredProperty: dcid:count
statType: dcid:measuredValue
civicStructureType: dcid:EducationalInstitution
```

## EX-SAFETY-CRASH-INCIDENT-001

Use for: vehicle crash incident count.

Rules supported:
- `PREFER`: Use an incident population for crash counts.
- `PREFER`: Put crash type as a constraint.

MCF:

```mcf
Node: dcid:Count_VehicleCrashIncident_CollisionCrash
typeOf: dcid:StatisticalVariable
populationType: dcid:VehicleCrashIncident
measuredProperty: dcid:count
statType: dcid:measuredValue
crashType: dcid:CollisionCrash
```

## EX-SAFETY-HATE-CRIME-001

Use for: hate crime incident count.

Rules supported:
- `PREFER`: Use an incident population for crime counts.
- `PREFER`: Put offense or bias dimensions as constraints.

MCF:

```mcf
Node: dcid:Count_HateCrimeIncident_RaceBias
typeOf: dcid:StatisticalVariable
populationType: dcid:HateCrimeIncident
measuredProperty: dcid:count
statType: dcid:measuredValue
biasMotivation: dcid:RaceBias
```
