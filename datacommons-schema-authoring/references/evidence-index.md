# Evidence Index

Use this file to find curated evidence anchors included in this self-contained skill. If the schema repo is available, spot-check these source paths before finalizing high-impact proposals.

## Core Schema Anchors

- `core/dcschema.mcf:171`: `measurementMethod`.
- `core/dcschema.mcf:185`: `growthRate`.
- `core/dcschema.mcf:523`: `age`.
- `core/dcschema.mcf:946`: `count`.
- `core/dcschema.mcf:989`: `grossDomesticProduct`.
- `core/dcschema.mcf:1838`: unit class hierarchy.
- `core/dcschema.mcf:2628`: `constraintProperties`.
- `core/dcschema.mcf:2641`: `StatisticalVariable`.
- `core/dcschema.mcf:2700`: `measurementDenominator`.
- `core/dcschema.mcf:2721`: `measurementQualifier`.
- `core/dcschema.mcf:2743`: `statType`.
- `core/dcschema.mcf:3044`: `literacyStatus`.
- `core/dcschema.mcf:4170`: `isNormalizable`.
- `core/dcschema.mcf:4177`: `denominatorForNormalization`.
- `core/schema.mcf:51`: `measuredValue`.
- `core/schema.mcf:14`: `populationType`.
- `core/schema.mcf:43`: `measuredProperty`.
- `core/schema.mcf:6030`: generic `amount`.

## Entity And Vocabulary Anchors

- `core/WorldDevelopmentIndicators.mcf:136`: `EconomicActivity`.
- `core/WorldDevelopmentIndicators.mcf:141`: `activitySource`.
- `core/WorldDevelopmentIndicators.mcf:155`: `GrossDomesticProduction`.
- `core/bls.mcf:301`: `consumerPriceIndex`.
- `core/bls.mcf:240`: seasonal adjustment enum.
- `core/us_bls_cpi_schema.mcf:1`: CPI consumer/category facets.
- `core/bls_item.mcf:1`: BLS item code nodes.
- `core/edu.mcf:3`: education classes.
- `core/edu.mcf:506`: `schoolGradeLevel`.
- `core/edu.mcf:522`: `schoolSubject`.
- `core/edu.mcf:1710`: assessment score vocabulary.
- `core/cdc_nndss_diseases.mcf:65`: disease entity pattern.
- `core/dcschema_enum_classes.mcf:14`: enum class shape.
- `core/dcschema_enum_instances.mcf:21`: enum instance shape.
- `core/enum_specializations.mcf:13`: enum hierarchy pattern.
- `core/naics_enums.mcf:101`: source code entity pattern.
- `core/icd10.mcf:1`: ICD code hierarchy.
- `core/unit.mcf:31`: unit instance shape.
- `core/measurement_methods.mcf:1`: measurement method vocabulary.
- `core/measurement_qualifiers.mcf:3`: measurement qualifier vocabulary.
- `core/climate.mcf:198`: `temperature`.
- `core/climate.mcf:573`: `AirPollutantEnum`.
- `core/wto_trade_schema.mcf:1`: `product`.
- `core/wto_trade_schema.mcf:19`: `importSource`.
- `core/wto_trade_schema.mcf:26`: `exportDestination`.
- `core/wto_trade_schema.mcf:33`: `tradePartner`.
- `core/agriculture.mcf:185`: `FarmInventoryTypeEnum`.

## Representative StatVar Anchors

- `stat_vars/india_literacy_statvar.mcf:317`: female literacy rate as fraction of female population.
- `stat_vars/indonesia_statvar.mcf:10`: female literacy rate for age 15+.
- `stat_vars/us_census_pep_stat_var.mcf:1`: total person count.
- `stat_vars/usc_s0101_stat_vars.mcf:32`: person count by age and gender.
- `stat_vars/usc_s1901_stat_vars.mcf:1`: household count.
- `stat_vars/usc_s1901_stat_vars.mcf:184`: median household income.
- `stat_vars/india_geosadak_stat_var.mcf:15`: civic structure facility count.
- `stat_vars/bea_us_gdp_quarterly_stat_vars.mcf:1`: BEA industry GDP amount with NAICS.
- `stat_vars/us_bea_stat_vars.mcf:28`: GDP by industry.
- `stat_vars/name_description_update.mcf:29`: nominal GDP amount.
- `stat_vars/oecd_gdp_statvar.mcf:1`: adjusted GDP growth rate with comparison period.
- `stat_vars/MOSPI_IndiaPLFS_DailyWages_StatVar.mcf:1`: daily wage pattern.
- `stat_vars/oneorg_debt_statvar.mcf:1`: debt pattern.
- `stat_vars/SouthAfrica_Budget_StatVars.mcf:1382`: revenue pattern.
- `stat_vars/manual_wdi_stat_vars.mcf:29`: remittance pattern.
- `stat_vars/manual_wdi_stat_vars.mcf:147`: education expenditure as fraction of GDP.
- `stat_vars/us_cpi_stat_vars.mcf:1`: BLS CPI with consumer and goods category constraints.
- `stat_vars/bls_cpi_category_statvars.mcf:19134`: CPI month-on-change growth.
- `stat_vars/bls_cpi_category_statvars.mcf:19541`: CPI year-on-change growth.
- `stat_vars/eia_electricity.mcf:7917`: retail price pattern.
- `stat_vars/WorldBank_CommodityMarket_stat_vars.mcf:1`: commodity price index.
- `stat_vars/rwanda_statvars.mcf:4394`: CPI all-items category.
- `stat_vars/udise_school_dropout_rate.mcf:1`: education dropout rate slices.
- `stat_vars/US_UrbanSchool_Enrollment_statvars.mcf:1`: student enrollment counts.
- `stat_vars/us_ccd_enrollment_statvars.mcf:23`: student count by grade/race/school type.
- `stat_vars/naep_education_performance.mcf:7686`: mean assessment score.
- `stat_vars/naep_education_performance.mcf:356251`: assessment score stat types.
- `stat_vars/cdc_nndss_weekly.mcf:1`: medical condition case count.
- `stat_vars/cdc_nndss_annual.mcf:222`: confirmed case count.
- `stat_vars/cdc_mortality_ucd_stat_vars.mcf:3`: mortality count.
- `stat_vars/cdc_mortality_ucd_stat_vars.mcf:11`: mortality denominator pattern.
- `stat_vars/cdc_wonder_natality.mcf:1`: live birth pattern.
- `stat_vars/cdc_stat_vars.mcf:862`: confidence interval lower limit for health fraction.
- `stat_vars/cdc_stat_vars.mcf:1646`: PRAMS maternal behavior percent.
- `stat_vars/Mongolia_Health_Statvars.mcf:88`: hospital beds as fraction of population.
- `stat_vars/air_ghg_emissions_stat_vars.mcf:10`: emissions per person.
- `stat_vars/NOAA_GlobalForecastSystem_StatVars.mcf:288`: apparent temperature.
- `stat_vars/WRIS_rainfall_stat_vars.mcf:11`: rainfall measured property.
- `stat_vars/EIA_TotalEnergy_statvars.mcf`: total energy patterns.
- `stat_vars/eia_electricity.mcf`: electricity generation patterns.
- `stat_vars/us_ita_stat_vars.mcf:1`: two-way trade with partner.
- `stat_vars/usc_b25031_stat_vars.mcf:1`: median gross rent for housing units.
- `stat_vars/FARS_CrashData_StatVars.mcf:28`: vehicle crash incident counts.
- `stat_vars/fbi_hatecrime_stat_vars.mcf:77215`: hate crime incident counts.

## Search Handles

Use these searches when a live repo is available:

```sh
rg -n "measurementDenominator|AsAFractionOf|AsFractionOf" stat_vars --glob '*.mcf'
rg -n "grossDomesticProduct|GrossDomesticProduction|GDP" core stat_vars --glob '*.mcf'
rg -n "consumerPriceIndex|ConsumerPriceIndex|consumerGoodsCategory" core stat_vars --glob '*.mcf'
rg -n "assessmentScore|schoolGradeLevel|schoolSubject" core stat_vars --glob '*.mcf'
rg -n "literacyStatus|Literate_AsAFractionOf|Female.*Literate" core stat_vars --glob '*.mcf'
```
