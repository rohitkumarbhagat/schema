# Domain: Environment And Climate

Read this for climate, weather, temperature, rainfall, humidity, emissions, pollution, air quality, natural hazards, disasters, flood, drought, and environmental risk.

## Cues

Temperature, wet bulb, rainfall, precipitation, wind, humidity, emissions, greenhouse gas, pollutant, AQI, air quality site, hazard, disaster, flood, drought, wildfire, heat event.

## Rules

- `MUST`: Choose the physical or event population: `Place`, `Atmosphere`, `Emissions`, `AirQualitySite`, `NaturalHazardImpact`, or event classes when examples use them.
- `PREFER`: Use measured properties such as `temperature`, `dewPointTemperature`, `rainfall`, `amount`, `concentration`, `emissions`, or hazard-specific properties.
- `PREFER`: Use constraints for pollutant, emitted thing, climate model, scenario, height/pressure level, event type, or hazard type.
- `PREFER`: Use denominators for per-person, per-GDP, and normalized emissions.
- `OBSERVED`: NOAA forecast StatVars encode vertical level or height in DCIDs and constraints.
- `OBSERVED`: Emissions fractions often use `measurementDenominator: Count_Person` or GDP.

## Examples

- `core/climate.mcf:198`: `temperature` property.
- `core/climate.mcf:573`: `AirPollutantEnum`.
- `core/climate.mcf:1267`: `NaturalHazardImpact`.
- `stat_vars/NOAA_GlobalForecastSystem_StatVars.mcf:288`: apparent temperature at 2 meters.
- `stat_vars/NOAA_GlobalForecastSystem_StatVars.mcf:750`: dew point temperature at 2 meters.
- `stat_vars/WRIS_rainfall_stat_vars.mcf:11`: rainfall measured property.
- `stat_vars/air_ghg_emissions_stat_vars.mcf:10`: emissions per person.
- `stat_vars/disasters_stat_vars.mcf:498`: wet bulb temperature event area/count patterns.

## Mistakes

- Do not put latitude/longitude grid or station identity into the StatVar when it is the observation entity.
- Do not model pollutant names as measured properties if the property is amount/concentration and pollutant is a constraint.
- Do not omit denominator for per-person or per-GDP emissions.
