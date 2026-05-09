# Domain Guide: Housing And Infrastructure

Use this for rent, housing units, civic structures, public facilities, roads, school facilities, and infrastructure counts.

## Rules

- `PREFER`: Use `schema:HousingUnit` for housing-unit rent concepts when that is the measured population.
- `PREFER`: Use `grossRent` with `medianValue` for median gross rent.
- `PREFER`: Use uncertainty stat types such as `marginOfError` for MOE values instead of creating a new measured property.
- `PREFER`: Use civic structure or facility population types for infrastructure counts.
- `OBSERVED`: Infrastructure count examples often constrain the facility type explicitly.

## Do Not Rules

- `MUST`: Do not model rent margin of error as a separate measured property; use an uncertainty stat type. Evidence: `EX-HOUSING-RENT-MOE-001`.
- `PREFER`: Do not use `Person` or `Household` for housing-unit rent values when the measured population is `schema:HousingUnit`. Evidence: `EX-HOUSING-RENT-MEDIAN-001`.
- `PREFER`: Do not encode facility type only in the DCID for infrastructure counts. Evidence: `EX-INFRA-CIVIC-STRUCTURE-COUNT-001`.

## Examples To Load

- Median gross rent: `EX-HOUSING-RENT-MEDIAN-001`.
- Rent margin of error: `EX-HOUSING-RENT-MOE-001`.
- Civic structure count: `EX-INFRA-CIVIC-STRUCTURE-COUNT-001`.
