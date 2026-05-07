# Domain: Housing And Infrastructure

Read this for housing units, households, rent, rooms, bedrooms, civic structures, public facilities, roads, schools as facilities, internet/library/toilet availability, and infrastructure counts.

## Cues

Housing unit, household, rent, bedroom, room, facility, civic structure, school facility, road, bridge, internet, toilet, library, electricity, water, administrative/transport facility.

## Rules

- `MUST`: Use the physical/institutional population being counted or measured, such as `HousingUnit`, `Household`, `CivicStructure`, or `School`.
- `PREFER`: Use `count` for number of facilities or schools.
- `PREFER`: Use measured properties like `grossRent` with stat types such as `medianValue` or `marginOfError` for housing cost distributions.
- `PREFER`: Use constraints such as `numberOfBedrooms`, `placeCategory`, `levelOfSchool`, or facility availability flags when examples provide them.
- `OBSERVED`: UDISE school infrastructure StatVars often use `School` with school-level constraints.

## Examples

- `stat_vars/usc_b25031_stat_vars.mcf:1`: median gross rent for `HousingUnit`.
- `stat_vars/usc_b25031_stat_vars.mcf:8`: margin of error for gross rent.
- `stat_vars/india_geosadak_stat_var.mcf:15`: count of education civic structures.
- `stat_vars/udise_schools.mcf:1`: count of schools by level and department.
- `stat_vars/udise_schools_with_internet.mcf`: schools with internet facility.
- `stat_vars/udise_schools_with_toilets.mcf`: schools with toilet facility.
- `core/places.mcf`: place and civic structure vocabulary.

## Mistakes

- Do not use `Person` for housing units, households, schools, or civic structures.
- Do not use `School` for all education-related metrics; students and teachers are different populations.
- Do not make each facility status a new measured property if examples use facility/status constraints.
