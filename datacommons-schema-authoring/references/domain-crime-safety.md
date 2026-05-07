# Domain: Crime And Safety

Read this for crime, hate crime, crash, traffic safety, criminal incidents, bias motivation, disaster/safety events, and incident counts.

## Cues

Crime, criminal incident, hate crime, bias motivation, crash, traffic, vehicle, fatality, injury, road, weather condition, jurisdiction, safety event.

## Rules

- `MUST`: Use the incident/event population when the value counts incidents, not `Person`.
- `PREFER`: Use `Person` or `Vehicle` only when the source value counts people or vehicles involved in incidents.
- `PREFER`: Use event constraints such as `crimeType`, `biasMotivation`, `crashType`, `crashInvolvement`, road/jurisdiction/weather/light conditions.
- `PREFER`: Use `count` with `measuredValue` for incident counts.
- `OBSERVED`: FARS crash StatVars heavily combine event population with crash context constraints.
- `OBSERVED`: FBI hate crime StatVars use `HateCrimeIncidents` with bias/location/crime-type constraints.

## Examples

- `stat_vars/FARS_CrashData_StatVars.mcf:1`: count of people involved in crash.
- `stat_vars/FARS_CrashData_StatVars.mcf:28`: count of vehicle crash incidents by collision type.
- `stat_vars/FARS_CrashData_StatVars.mcf:366`: crash incidents by weather condition.
- `core/FARS_CrashData_Schema.mcf`: crash schema classes and properties.
- `stat_vars/fbi_hatecrime_stat_vars.mcf:77215`: hate crime incident count patterns.
- `stat_vars/disasters_stat_vars.mcf:504`: temperature event count patterns.

## Mistakes

- Do not use `Person` for incident counts unless the source says persons involved, injured, or killed.
- Do not make weather/light/jurisdiction the measured property for crash incident counts; they are constraints.
- Do not merge crime incident and victim/offender/person count StatVars.
