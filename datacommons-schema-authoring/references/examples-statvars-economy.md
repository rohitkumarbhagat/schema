# Examples: Economy StatVars

These examples are minimized frozen MCF snippets for economy StatVar authoring.

## EX-ECON-GDP-AMOUNT-001

Use for: nominal GDP amount, GDP value.

Rules supported:
- `PREFER`: Use `EconomicActivity` for GDP amount flows.
- `PREFER`: Use `activitySource` for Gross Domestic Production amount patterns.
- `PREFER`: Use `measurementQualifier` for nominal value.

MCF:

```mcf
Node: dcid:Amount_EconomicActivity_GrossDomesticProduction_Nominal
typeOf: dcs:StatisticalVariable
populationType: dcs:EconomicActivity
measuredProperty: dcs:amount
statType: dcs:measuredValue
measurementQualifier: dcs:Nominal
activitySource: dcs:GrossDomesticProduction
```

## EX-ECON-GDP-INDUSTRY-001

Use for: GDP amount by industry.

Rules supported:
- `PREFER`: Put industry slices in `naics`.
- `PREFER`: Use `measurementQualifier` for real-value GDP.

MCF:

```mcf
Node: dcid:Amount_EconomicActivity_GrossDomesticProduction_NAICSManufacturing_RealValue
typeOf: dcid:StatisticalVariable
populationType: dcid:EconomicActivity
measuredProperty: dcid:amount
statType: dcid:measuredValue
measurementQualifier: dcid:RealValue
activitySource: dcid:GrossDomesticProduction
naics: dcid:NAICS/31-33
```

## EX-ECON-GDP-GROWTH-001

Use for: GDP growth, quarter-on-change GDP growth.

Rules supported:
- `MUST`: Use `statType: dcid:growthRate` for growth values.
- `MUST`: Use `comparisonPeriod` for the comparison period.

MCF:

```mcf
Node: dcid:Adjusted_GrowthRate_GrossDomesticProduct_EconomicActivity_QuarterOnChange
typeOf: dcid:StatisticalVariable
populationType: dcid:EconomicActivity
measuredProperty: dcid:grossDomesticProduct
statType: dcid:growthRate
measurementQualifier: dcid:Adjusted
comparisonPeriod: dcid:QuarterOnChange
```

## EX-ECON-INCOME-001

Use for: mean or median income.

Rules supported:
- `PREFER`: Use the recipient population as `populationType`.
- `PREFER`: Put median/mean in `statType`.

MCF:

```mcf
Node: dcid:Median_Income_Household
typeOf: dcid:StatisticalVariable
populationType: dcid:Household
measuredProperty: dcid:income
statType: dcid:medianValue
```

## EX-ECON-WAGES-001

Use for: wages by demographic or residence constraints.

Rules supported:
- `PREFER`: Use `Person` when wages are person-level.
- `PREFER`: Put demographic and residence dimensions as constraints.

MCF:

```mcf
Node: dcid:Mean_WagesDaily_Person_Female_Rural
typeOf: dcid:StatisticalVariable
populationType: dcid:Person
measuredProperty: dcid:wagesDaily
statType: dcid:meanValue
gender: dcid:Female
placeOfResidenceClassification: dcid:Rural
```

## EX-ECON-DEBT-001

Use for: government debt amount or debt interest repayment.

Rules supported:
- `PREFER`: Use debt-specific population and measured property when available.
- `PREFER`: Put debt category in `debtType`.

MCF:

```mcf
Node: dcid:AmountInterestRepayment_Debt_Government
typeOf: dcid:StatisticalVariable
populationType: dcid:Debt
measuredProperty: dcid:amountInterestRepayment
statType: dcid:measuredValue
debtType: dcid:GovernmentDebt
```

## EX-ECON-REVENUE-001

Use for: revenue by source.

Rules supported:
- `PREFER`: Put revenue source as an explicit constraint.
- `PREFER`: Use amount shape for monetary revenue values.

MCF:

```mcf
Node: dcid:Amount_Revenue_Government_Tax
typeOf: dcid:StatisticalVariable
populationType: dcid:Revenue
measuredProperty: dcid:amount
statType: dcid:measuredValue
revenueSource: dcid:TaxRevenue
```

## EX-ECON-REMITTANCE-001

Use for: remittance amount.

Rules supported:
- `PREFER`: Use transfer/remittance constraints for source-specific remittance types.
- `PREFER`: Keep amount as the measured property for monetary transfers.

MCF:

```mcf
Node: dcid:Amount_Remittance_Personal
typeOf: dcid:StatisticalVariable
populationType: dcid:Remittance
measuredProperty: dcid:amount
statType: dcid:measuredValue
transferType: dcid:PersonalRemittance
```
