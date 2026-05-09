# Metric Guide: Amounts

Use this when the incoming value is money, GDP, income, wages, debt, revenue, remittance, production, consumption, trade value, rent, or other amount-like values.

## Rules

- `MUST`: Decide whether the value is a generic `amount` or a domain-specific measured property such as `grossDomesticProduct`, `income`, `wagesDaily`, `grossRent`, or `retailPrice`.
- `PREFER`: Use `populationType: dcid:EconomicActivity` for national accounts and trade activity when the concept is an economic flow.
- `PREFER`: Use `measurementQualifier` for nominal, real, adjusted, monthly, annual, or seasonality qualifiers.
- `PREFER`: Use domain constraints for slices such as `activitySource`, `naics`, `transferType`, `revenueSource`, `tradePartner`, `consumingSector`, or product category.
- `OBSERVED`: Amount StatVars often start with `Amount_`, but domain-specific amount values may start with `Median_`, `Mean_`, or a property-specific token.

## Do Not Rules

- `MUST`: Do not conflate an amount level with growth or percent change; route growth concepts to the indexes/growth guide. Evidence: `EX-ECON-GDP-GROWTH-001`.
- `PREFER`: Do not model nominal, real, adjusted, monthly, or annual treatment as raw source constraints when `measurementQualifier` fits. Evidence: `EX-ECON-GDP-AMOUNT-001`.
- `PREFER`: Do not use generic `amount` when a more specific measured property is supported by examples, such as `income`, `wagesDaily`, `grossRent`, or `retailPrice`. Evidence: `EX-ECON-WAGES-001`, `EX-HOUSING-RENT-MEDIAN-001`.

## Examples To Load

- Nominal GDP amount: `EX-ECON-GDP-AMOUNT-001`.
- GDP by industry: `EX-ECON-GDP-INDUSTRY-001`.
- Household income: `EX-ECON-INCOME-001`.
- Daily wages: `EX-ECON-WAGES-001`.
- Debt interest repayment: `EX-ECON-DEBT-001`.
- Revenue: `EX-ECON-REVENUE-001`.
- Remittance: `EX-ECON-REMITTANCE-001`.
- Retail price: `EX-PRICE-RETAIL-001`.
- Two-way trade: `EX-TRADE-TWOWAY-001`.
- Median rent: `EX-HOUSING-RENT-MEDIAN-001`.
