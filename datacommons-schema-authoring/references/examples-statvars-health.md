# Examples: Health StatVars

These examples are minimized frozen MCF snippets for health StatVar authoring.

## EX-HEALTH-CASE-COUNT-001

Use for: disease case count, medical condition incident count.

Rules supported:
- `PREFER`: Use `MedicalConditionIncident` for case-count event populations.
- `PREFER`: Put disease or condition in `medicalCondition`.

MCF:

```mcf
Node: dcid:Count_MedicalConditionIncident_Chlamydia
typeOf: dcid:StatisticalVariable
populationType: dcid:MedicalConditionIncident
measuredProperty: dcid:count
statType: dcid:measuredValue
medicalCondition: dcid:Chlamydia
```

## EX-HEALTH-MORTALITY-COUNT-001

Use for: death count, mortality count by cause.

Rules supported:
- `PREFER`: Use `MortalityEvent` for death-event counts.
- `PREFER`: Put cause in `causeOfDeath`.

MCF:

```mcf
Node: dcid:Count_MortalityEvent_CardiovascularDisease
typeOf: dcid:StatisticalVariable
populationType: dcid:MortalityEvent
measuredProperty: dcid:count
statType: dcid:measuredValue
causeOfDeath: dcid:CardiovascularDisease
```

## EX-HEALTH-MORTALITY-FRACTION-001

Use for: mortality rate or mortality fraction.

Rules supported:
- `PREFER`: Model mortality rates as mortality event count over a denominator StatVar.
- `PREFER`: Keep cause of death as a numerator constraint.

MCF:

```mcf
Node: dcid:Count_MortalityEvent_CardiovascularDisease_AsAFractionOf_Count_Person
typeOf: dcid:StatisticalVariable
populationType: dcid:MortalityEvent
measuredProperty: dcid:count
statType: dcid:measuredValue
measurementDenominator: dcid:Count_Person
causeOfDeath: dcid:CardiovascularDisease
```

## EX-HEALTH-LIVE-BIRTH-001

Use for: live birth count.

Rules supported:
- `PREFER`: Use `BirthEvent` for birth counts.
- `PREFER`: Use `medicalStatus` when live birth status is part of the event concept.

MCF:

```mcf
Node: dcid:Count_BirthEvent_LiveBirth
typeOf: dcid:StatisticalVariable
populationType: dcid:BirthEvent
measuredProperty: dcid:count
statType: dcid:measuredValue
medicalStatus: dcid:LiveBirth
```

## EX-HEALTH-CI-FRACTION-001

Use for: confidence interval around a health percentage.

Rules supported:
- `PREFER`: Use confidence interval stat types for uncertainty.
- `PREFER`: Preserve the denominator pattern from the underlying rate.

MCF:

```mcf
Node: dcid:ConfidenceIntervalLowerLimit_Percent_LiveBirthPregnancyEvent_AnyBreastfeedingAt8Weeks_AsAFractionOf_Count_BirthEvent_LiveBirth
typeOf: dcs:StatisticalVariable
populationType: dcs:LiveBirthPregnancyEvent
measuredProperty: dcs:percent
statType: dcs:confidenceIntervalLowerLimit
measurementDenominator: dcs:Count_BirthEvent_LiveBirth
healthBehavior: dcs:AnyBreastfeedingAt8Weeks
```

## EX-HEALTH-BEDS-PER-POPULATION-001

Use for: hospital beds per person or per population.

Rules supported:
- `PREFER`: Use `measurementDenominator` for per-population health capacity.
- `PREFER`: Keep the numerator population as the counted resource.

MCF:

```mcf
Node: dcid:Count_HospitalBed_AsAFractionOf_Count_Person
typeOf: dcid:StatisticalVariable
populationType: dcid:HospitalBed
measuredProperty: dcid:count
statType: dcid:measuredValue
measurementDenominator: dcid:Count_Person
```
