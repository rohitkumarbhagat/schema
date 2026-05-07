# Examples: Core Entities

These examples are minimized frozen MCF snippets for entity authoring. Cite their `EX-*` IDs as evidence.

## EX-ENTITY-PROPERTY-001

Use for: new reusable constraint property.

Rules supported:
- `MUST`: Properties use `typeOf: schema:Property`.
- `PREFER`: Properties declare `domainIncludes` and `rangeIncludes`.

MCF:

```mcf
Node: dcid:exampleCategory
typeOf: schema:Property
name: "exampleCategory"
domainIncludes: dcid:ExamplePopulation
rangeIncludes: dcid:ExampleCategoryEnum
```

## EX-ENTITY-CLASS-001

Use for: new event, object, or population class.

Rules supported:
- `MUST`: Classes use `typeOf: schema:Class`.
- `PREFER`: Classes include a parent class and readable definition.

MCF:

```mcf
Node: dcid:VehicleCrashIncident
typeOf: schema:Class
subClassOf: schema:Event
name: "Vehicle Crash Incident"
description: "An event involving a motor vehicle crash."
```

## EX-ENTITY-ENUM-CLASS-001

Use for: controlled vocabulary class.

Rules supported:
- `MUST`: Enum classes subclass `schema:Enumeration`.
- `PREFER`: Source-specific vocabularies get their own enum class when values are not reusable.

MCF:

```mcf
Node: dcid:CrashTypeEnum
typeOf: schema:Class
subClassOf: schema:Enumeration
name: "CrashTypeEnum"
```

## EX-ENTITY-ENUM-INSTANCE-001

Use for: value in a controlled vocabulary.

Rules supported:
- `MUST`: Enum instances are typed to their enum class.
- `PREFER`: Use semantic names when the value is reusable.

MCF:

```mcf
Node: dcid:CollisionCrash
typeOf: dcid:CrashTypeEnum
name: "Collision Crash"
```

## EX-ENTITY-SOURCE-CODE-001

Use for: source or standard classification code values.

Rules supported:
- `PREFER`: Preserve standard code structure in source-code nodes.
- `PREFER`: Link code nodes into a hierarchy when the code system has one.

MCF:

```mcf
Node: dcid:NAICS/31-33
typeOf: dcid:NAICSEnum
name: "Manufacturing"
subClassificationOf: dcid:NAICS/31
```

## EX-ENTITY-UNIT-001

Use for: new measurement unit entity.

Rules supported:
- `PREFER`: Create units as entities, not StatVar constraints.
- `PREFER`: Keep unit semantics outside the StatVar unless the unit is part of the measured concept.

MCF:

```mcf
Node: dcid:KilowattHour
typeOf: dcid:EnergyUnit
name: "Kilowatt-hour"
```

## EX-ENTITY-METHOD-001

Use for: source methodology or measurement method values.

Rules supported:
- `PREFER`: Use `measurementMethod` for how a value was measured.
- `PREFER`: Keep source method values separate from population constraints.

MCF:

```mcf
Node: dcid:CrudePrevalence
typeOf: dcid:MeasurementMethodEnum
name: "Crude Prevalence"
```

## EX-ENTITY-QUALIFIER-001

Use for: real, nominal, adjusted, seasonal, or status-like measurement qualifiers.

Rules supported:
- `PREFER`: Use `measurementQualifier` for value treatment and adjustment.
- `PREFER`: Qualifiers are reusable enum values when they describe broad measurement treatment.

MCF:

```mcf
Node: dcid:Nominal
typeOf: dcid:MeasurementQualifierEnum
name: "Nominal"
```
