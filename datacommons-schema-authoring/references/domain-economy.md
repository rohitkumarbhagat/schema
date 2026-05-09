# Domain Guide: Economy

Use this for GDP, national accounts, income, wages, debt, revenue, finance, remittance, and economic activity.

## Rules

- `PREFER`: Use `populationType: dcid:EconomicActivity` for GDP and broad economic flows.
- `PREFER`: Use `activitySource: dcid:GrossDomesticProduction` when the StatVar is an amount of GDP production rather than the `grossDomesticProduct` measured property shape.
- `PREFER`: Use `measuredProperty: dcid:grossDomesticProduct` with `statType: dcid:growthRate` for GDP growth.
- `PREFER`: Use `measurementQualifier` for `Nominal`, `RealValue`, `Adjusted`, or similar economic qualifiers.
- `PREFER`: Put industry slices in `naics`, government debt slices in `debtType`, budget slices in `revenueSource`, and remittance slices in `transferType`.
- `OBSERVED`: Income and wage examples can use `Person` or `Household` depending on the entity receiving the income.

## Do Not Rules

- `MUST`: Do not conflate GDP amount and GDP growth; GDP growth uses `growthRate` and `comparisonPeriod`. Evidence: `EX-ECON-GDP-GROWTH-001`.
- `PREFER`: Do not put nominal, real, or adjusted treatment into ad hoc constraint properties when `measurementQualifier` fits. Evidence: `EX-ECON-GDP-AMOUNT-001`, `EX-ECON-GDP-INDUSTRY-001`.
- `PREFER`: Do not hide industry, debt type, revenue source, or transfer type only in the DCID. Evidence: `EX-ECON-GDP-INDUSTRY-001`, `EX-ECON-DEBT-001`.

## Examples To Load

- Nominal GDP amount: `EX-ECON-GDP-AMOUNT-001`.
- GDP by industry: `EX-ECON-GDP-INDUSTRY-001`.
- GDP growth: `EX-ECON-GDP-GROWTH-001`.
- Household income: `EX-ECON-INCOME-001`.
- Daily wages: `EX-ECON-WAGES-001`.
- Debt interest repayment: `EX-ECON-DEBT-001`.
- Revenue: `EX-ECON-REVENUE-001`.
- Remittance: `EX-ECON-REMITTANCE-001`.
