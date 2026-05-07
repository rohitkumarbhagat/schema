# Domain: Energy

Read this for fuels, electricity, energy production, consumption, generation, capacity, renewable/nonrenewable sources, petroleum, coal, nuclear, and energy sectors.

## Cues

Energy, electricity, fuel, coal, petroleum, natural gas, renewable, generation, production, consumption, capacity, sector, source, power plant, refinery.

## Rules

- `MUST`: Distinguish physical energy amount, economic value, and facility count.
- `PREFER`: Use `Fuel`, `Electricity`, `Energy`, or sector/activity populations according to the source concept.
- `PREFER`: Use `fuelType`, `energySource`, `consumingSector`, `economicSector`, and related constraints for slices.
- `PREFER`: Use `consumption`, `generation`, `production`, `capacity`, or `amount` as measured properties according to nearby examples.
- `PREFER`: Use denominators for per-capita, per-GDP, or share-of-total energy metrics.
- `OBSERVED`: Energy files often create source-specific StatVars for EIA petroleum, total energy, electricity, and coal.

## Examples

- `core/energy.mcf`: reusable energy, fuel, electricity, source, and sector vocabulary.
- `stat_vars/EIA_TotalEnergy_statvars.mcf`: total energy production/consumption patterns.
- `stat_vars/eia_electricity.mcf`: electricity generation and sector constraints.
- `stat_vars/EIA_Petroleum_statvars.mcf`: petroleum product and fuel constraints.
- `stat_vars/india_energy_stat_vars.mcf`: India energy StatVars using fuel and sector slices.
- `stat_vars/manual_wdi_stat_vars.mcf:678`: energy amount denominators in WDI ratios.

## Mistakes

- Do not use `EconomicActivity` just because the source is economic if the measured thing is physical energy generation or consumption.
- Do not turn fuel type into measured property when examples use `fuelType` as a constraint.
- Do not omit sector constraints for sector-specific consumption/generation.
