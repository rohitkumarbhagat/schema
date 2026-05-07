# Domain Guide: Crime And Safety

Use this for crash, crime, incident, safety, hate crime, and related event counts.

## Rules

- `PREFER`: Use event or incident populations for safety metrics, such as vehicle crash incidents or crime incidents.
- `PREFER`: Put crash type, weather condition, offense, bias motivation, victim type, or incident type in explicit constraints when supplied.
- `PREFER`: Use `measuredProperty: dcid:count` and `statType: dcid:measuredValue` for incident counts.
- `OBSERVED`: Safety examples often separate the event population from event attributes such as collision type.

## Examples To Load

- Vehicle crash incident count: `EX-SAFETY-CRASH-INCIDENT-001`.
- Hate crime incident count: `EX-SAFETY-HATE-CRIME-001`.
