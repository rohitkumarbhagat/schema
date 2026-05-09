# Domain Guide: Energy

Use this for fuel, electricity, energy consumption, energy production, generation, capacity, and sector slices.

## Rules

- `PREFER`: Use energy or electricity population types for consumption, production, and generation amounts.
- `PREFER`: Put fuel type, energy source, generating technology, and consuming sector into explicit constraints when supplied.
- `PREFER`: Use `amount` for broad energy quantities and a price property for retail energy prices.
- `OBSERVED`: Energy examples often distinguish consuming sector from fuel or source category.

## Do Not Rules

- `MUST`: Do not collapse fuel type, energy source, generation technology, or consuming sector into raw labels only. Evidence: `EX-ENERGY-CONSUMPTION-001`, `EX-ENERGY-ELECTRICITY-GENERATION-001`.
- `PREFER`: Do not use a broad energy amount shape for retail price values. Evidence: `EX-PRICE-RETAIL-001`.
- `PREFER`: Do not use electricity-specific population for non-electricity energy concepts unless the source concept is explicitly electricity. Evidence: `EX-ENERGY-CONSUMPTION-001`, `EX-ENERGY-ELECTRICITY-GENERATION-001`.

## Examples To Load

- Energy consumption amount: `EX-ENERGY-CONSUMPTION-001`.
- Electricity generation amount: `EX-ENERGY-ELECTRICITY-GENERATION-001`.
- Retail electricity price: `EX-PRICE-RETAIL-001`.
