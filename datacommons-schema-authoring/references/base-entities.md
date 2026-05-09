# Entity Authoring Rules

Read this when unresolved source codes require new Data Commons entities, enum values, properties, classes, units, methods, or qualifiers.

## Decision Tree

- `MUST`: If the unresolved value is one of a controlled set used as a StatVar constraint, propose an enum instance.
- `MUST`: If the unresolved field is a reusable dimension, propose a property with `domainIncludes` and `rangeIncludes`.
- `MUST`: If the unresolved value represents a new kind of thing or event population, propose a class.
- `MUST`: If the unresolved value describes how a measurement was made, propose a measurement method or qualifier.
- `MUST`: Enum instances are typed to their enum class, not directly to `schema:Enumeration`. Evidence: `EX-ENTITY-ENUM-INSTANCE-001`.
- `PREFER`: If source codes are standard identifiers, keep their code-like shape in source-specific nodes. Evidence: `EX-ENTITY-SOURCE-CODE-001`.
- `PREFER`: For source-specific categories, create a source-specific enum class rather than polluting a general enum.
- `PREFER`: Use slash DCIDs for external code systems when bundled examples do so, such as `NAICS/111110`, `ICD10/A00.0`, or source-specific code IDs.
- `PREFER`: Use `measurementMethod` for source/methodology and `measurementQualifier` for post-processing or status such as adjusted, annual, nominal, real, weighted, or suppressed. Evidence: `EX-ENTITY-METHOD-001`, `EX-ENTITY-QUALIFIER-001`.

## Do Not Rules

- `MUST`: Do not create a property when the unresolved value only needs a new enum instance. Evidence: `EX-ENTITY-ENUM-INSTANCE-001`.
- `MUST`: Do not type enum instances directly to `schema:Enumeration`; type them to their enum class. Evidence: `EX-ENTITY-ENUM-INSTANCE-001`.
- `PREFER`: Do not create a reusable general enum for a source-specific code list unless examples show the vocabulary is shared. Evidence: `EX-ENTITY-ENUM-CLASS-001`.
- `PREFER`: Do not encode a source column name as a Data Commons property without checking whether it is semantic or source metadata. Evidence: `EX-ENTITY-PROPERTY-001`.
- `PREFER`: Do not model a numeric metric as an enum entity; numeric metrics usually become StatVars.
- `PREFER`: Do not put units on StatVars just because the source has a unit column; units are usually observation-level or unit entities. Evidence: `EX-ENTITY-UNIT-001`.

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

- Property shape: `EX-ENTITY-PROPERTY-001`.
- Class shape: `EX-ENTITY-CLASS-001`.
- Enum class shape: `EX-ENTITY-ENUM-CLASS-001`.
- Enum instance shape: `EX-ENTITY-ENUM-INSTANCE-001`.
- Source-code entity shape: `EX-ENTITY-SOURCE-CODE-001`.
- Unit entity shape: `EX-ENTITY-UNIT-001`.
- Measurement method shape: `EX-ENTITY-METHOD-001`.
- Measurement qualifier shape: `EX-ENTITY-QUALIFIER-001`.
