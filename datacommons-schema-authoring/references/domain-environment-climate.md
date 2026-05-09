# Domain Guide: Environment And Climate

Use this for emissions, pollution, climate, weather, hazards, rainfall, and temperature.

## Rules

- `PREFER`: Use `populationType: dcid:Emissions` with an emitted thing constraint for emissions.
- `PREFER`: Use a denominator StatVar for per-person or per-GDP environmental metrics.
- `PREFER`: Use `populationType: dcid:Place` for weather measurements such as temperature or rainfall when the measurement is about a place.
- `PREFER`: Use hazard or event populations for disaster event counts.
- `OBSERVED`: Weather examples use qualifiers for height or measurement layer when the input specifies it.

## Do Not Rules

- `MUST`: Do not model per-person or per-GDP environmental metrics without `measurementDenominator`. Evidence: `EX-ENV-EMISSIONS-PER-PERSON-001`.
- `PREFER`: Do not collapse emitted thing, hazard type, or weather measurement layer into raw labels only. Evidence: `EX-ENV-EMISSIONS-PER-PERSON-001`, `EX-ENV-TEMPERATURE-001`.
- `PREFER`: Do not use count shape for measured weather quantities such as temperature or rainfall. Evidence: `EX-ENV-TEMPERATURE-001`, `EX-ENV-RAINFALL-001`.

## Examples To Load

- Emissions per person: `EX-ENV-EMISSIONS-PER-PERSON-001`.
- Temperature at height: `EX-ENV-TEMPERATURE-001`.
- Rainfall amount: `EX-ENV-RAINFALL-001`.
- Disaster event count: `EX-ENV-DISASTER-EVENT-COUNT-001`.
