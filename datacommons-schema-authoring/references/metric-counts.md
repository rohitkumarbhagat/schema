# Metric Shape: Counts

Read this when the incoming value is a count, total number, number of events, number of people, number of facilities, or number of items.

## Rules

- `MUST`: Use `measuredProperty: dcid:count` or `dcs:count` for count StatVars.
- `MUST`: Choose `populationType` as the thing being counted, not the place where it is observed.
- `PREFER`: Use `statType: dcid:measuredValue` for direct counts.
- `PREFER`: Express subgroups as constraints, such as `gender`, `age`, `race`, `placeCategory`, `medicalCondition`, or `schoolGradeLevel`.
- `OBSERVED`: Count DCIDs commonly start with `Count_`.

## Examples

Person count with demographic constraints:

```mcf
Node: dcid:Count_Person_7OrMoreYears_Female_Literate
typeOf: dcid:StatisticalVariable
populationType: dcid:Person
measuredProperty: dcid:count
statType: dcid:measuredValue
age: dcid:Years7Onwards
gender: dcid:Female
literacyStatus: dcid:Literate
```

Evidence: `stat_vars/india_literacy_statvar.mcf:317`

Facility count:

```mcf
Node: dcid:Count_CivicStructure_EducationFacility
typeOf: dcs:StatisticalVariable
populationType: dcs:CivicStructure
placeCategory: dcs:EducationFacility
measuredProperty: dcs:count
statType: dcs:measuredValue
```

Evidence: `stat_vars/india_geosadak_stat_var.mcf:15`

School count:

```mcf
Node: dcid:Count_School_PrimarySchool_Grade1To5_DepartmentOfEducation
typeOf: dcs:StatisticalVariable
populationType: dcs:School
measuredProperty: dcs:count
statType: dcs:measuredValue
levelOfSchool: dcs:UDISE_PrimarySchool_Grade1To5
```

Evidence: `stat_vars/udise_schools.mcf:1`

## Mistakes

- Do not use `Person` as the population for counts of households, schools, incidents, housing units, or facilities.
- Do not convert a percentage label into a count; use the fractions guide when the value is a share.
