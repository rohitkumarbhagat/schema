# Examples: Environment And Energy StatVars

These examples are minimized frozen MCF snippets for environment, climate, and energy StatVar authoring.

## EX-ENV-EMISSIONS-PER-PERSON-001

Use for: emissions per capita, emissions per person.

Rules supported:
- `PREFER`: Use `Emissions` as the numerator population for emissions amount.
- `PREFER`: Use `measurementDenominator` for per-person values.

MCF:

```mcf
Node: dcid:Annual_Amount_Emissions_CarbonDioxide_AsAFractionOf_Count_Person
typeOf: dcid:StatisticalVariable
populationType: dcid:Emissions
measuredProperty: dcid:amount
statType: dcid:measuredValue
measurementDenominator: dcid:Count_Person
emittedThing: dcid:CarbonDioxide
```

## EX-ENV-TEMPERATURE-001

Use for: temperature measurement at a specified height.

Rules supported:
- `PREFER`: Use `Place` for weather values measured over places.
- `PREFER`: Use `measurementQualifier` for height or layer qualifiers.

MCF:

```mcf
Node: dcid:Temperature_Place_2Meter
typeOf: dcid:StatisticalVariable
populationType: dcid:Place
measuredProperty: dcid:temperature
statType: dcid:measuredValue
measurementQualifier: dcid:Height2Meter
```

## EX-ENV-RAINFALL-001

Use for: rainfall amount.

Rules supported:
- `PREFER`: Use `Place` for weather values measured over places.
- `PREFER`: Use rainfall as the measured property when the concept is precipitation amount.

MCF:

```mcf
Node: dcid:Amount_Rainfall_Place
typeOf: dcid:StatisticalVariable
populationType: dcid:Place
measuredProperty: dcid:rainfall
statType: dcid:measuredValue
```

## EX-ENV-DISASTER-EVENT-COUNT-001

Use for: natural hazard or disaster event counts.

Rules supported:
- `PREFER`: Use an event population for event counts.
- `PREFER`: Put hazard type as a constraint.

MCF:

```mcf
Node: dcid:Count_NaturalHazardEvent_FloodEvent
typeOf: dcid:StatisticalVariable
populationType: dcid:NaturalHazardEvent
measuredProperty: dcid:count
statType: dcid:measuredValue
naturalHazardType: dcid:FloodEvent
```

## EX-ENERGY-CONSUMPTION-001

Use for: total energy consumption amount.

Rules supported:
- `PREFER`: Use energy population and amount measured property for broad energy quantities.
- `PREFER`: Put consuming sector as a constraint when supplied.

MCF:

```mcf
Node: dcid:Amount_EnergyConsumption_Residential
typeOf: dcid:StatisticalVariable
populationType: dcid:Energy
measuredProperty: dcid:amount
statType: dcid:measuredValue
consumingSector: dcid:ResidentialSector
```

## EX-ENERGY-ELECTRICITY-GENERATION-001

Use for: electricity generation amount.

Rules supported:
- `PREFER`: Use electricity population for electricity-specific generation.
- `PREFER`: Put energy source as a constraint when supplied.

MCF:

```mcf
Node: dcid:Amount_ElectricityGeneration_Solar
typeOf: dcid:StatisticalVariable
populationType: dcid:Electricity
measuredProperty: dcid:amount
statType: dcid:measuredValue
energySource: dcid:SolarEnergy
```
