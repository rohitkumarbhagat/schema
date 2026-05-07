# Entity Authoring Rules

Read this when unresolved source codes require new Data Commons entities, enum values, properties, classes, units, methods, or qualifiers.

## Decision Tree

- `MUST`: If the unresolved value is one of a controlled set used as a StatVar constraint, propose an enum instance.
- `MUST`: If the unresolved field is a reusable dimension, propose a property with `domainIncludes` and `rangeIncludes`.
- `MUST`: If the unresolved value represents a new kind of thing or event population, propose a class.
- `MUST`: If the unresolved value describes how a measurement was made, propose a measurement method or qualifier.
- `MUST`: Enum instances are typed to their enum class, not directly to `schema:Enumeration`.
- `PREFER`: If source codes are standard identifiers, keep their code-like shape in source-specific nodes.
- `PREFER`: For source-specific categories, create a source-specific enum class rather than polluting a general enum.
- `PREFER`: Use slash DCIDs for external code systems when nearby examples do so, such as `NAICS/111110`, `ICD10/A00.0`, `SIC/1221`, or `SOCv2018/11-1011`.
- `PREFER`: Use `measurementMethod` for source/methodology and `measurementQualifier` for post-processing or status such as adjusted, annual, nominal, real, weighted, or suppressed.

## Entity Shapes

Property:

```mcf
Node: dcid:exampleProperty
typeOf: schema:Property
name: "exampleProperty"
domainIncludes: dcid:ExamplePopulation
rangeIncludes: dcid:ExampleEnum
```

Enum class:

```mcf
Node: dcid:ExampleEnum
typeOf: schema:Class
subClassOf: schema:Enumeration
name: "ExampleEnum"
```

Enum instance:

```mcf
Node: dcid:ExampleValue
typeOf: dcid:ExampleEnum
name: "Example Value"
```

Class:

```mcf
Node: dcid:ExampleEvent
typeOf: schema:Class
subClassOf: schema:Event
name: "Example Event"
description: "Short definition."
```

## Evidence Patterns

- `core/dcschema.mcf:1`: property shape with `typeOf`, `domainIncludes`, and `rangeIncludes`.
- `core/dcschema.mcf:116`: class shape with `typeOf`, `subClassOf`, `name`, and `description`.
- `core/dcschema_enum_classes.mcf:14`: enum class shape, e.g. `RaceCodeEnum`.
- `core/dcschema_enum_instances.mcf:21`: enum instance shape.
- `core/enum_specializations.mcf:13`: enum hierarchy through `specializationOf`.
- `core/dcschema.mcf:2628`: `constraintProperties`.
- `core/dcschema.mcf:2641`: `StatisticalVariable`.
- `core/dcschema.mcf:2700`: `measurementDenominator`.
- `core/dcschema.mcf:2721`: `measurementQualifier`.
- `core/dcschema.mcf:2743`: `statType`.
- `core/WorldDevelopmentIndicators.mcf:141` defines `activitySource` with enum range.
- `core/bls.mcf:154`: source code enum/properties such as `SOCv2018Enum`, `NAICSEnum`, and `naics`.
- `core/naics_enums.mcf:101`: source code instance shape.
- `core/icd10.mcf:1`: code class and hierarchy using `subClassificationOf`.
- `core/dcschema.mcf:1838`: unit class hierarchy.
- `core/unit.mcf:31`: unit instance shape.
- `core/measurement_methods.mcf:1`: method/source vocabulary.
- `core/measurement_qualifiers.mcf:3`: qualifier root and instances.
- `core/climate.mcf:573` defines `AirPollutantEnum` and follows with pollutant enum instances.
- `core/wto_trade_schema.mcf:1` defines trade properties such as `product`, `importSource`, `exportDestination`, and `tradePartner`.

## Common Mistakes

- Do not create a new property when the input only needs a new value for an existing property.
- Do not create a reusable general enum for a source-specific code list unless examples show that vocabulary is shared.
- Do not encode a source column name as a Data Commons property without checking whether it is semantic or just source metadata.
- Do not model a numeric metric as an enum entity; numeric metrics usually become StatVars.
- Do not put units on StatVars just because the source has a unit column; units are usually observation-level or unit entities.
