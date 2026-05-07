# Domain: Trade And Commerce

Read this for imports, exports, trade partner, commodity/product, industry, retail, sales, receipts, market, and international trade.

## Cues

Import, export, trade, trade partner, country of origin, destination, product, commodity, NAICS, sector, sales, retail, receipts, shipment.

## Rules

- `MUST`: Separate flow direction from product/partner constraints.
- `PREFER`: Use `EconomicActivity` for trade flows and broad commerce metrics.
- `PREFER`: Use `imports`, `exports`, `amount`, `receipts`, `sales`, or `revenue` as measured property based on source concept and examples.
- `PREFER`: Use `tradePartner`, `importSource`, `exportDestination`, `product`, and `naics` as constraints.
- `PREFER`: Use source-specific product enums when product codes are source controlled.
- `OBSERVED`: ITA trade StatVars use `tradePartner` and NAICS constraints.

## Examples

- `core/wto_trade_schema.mcf:1`: `product` property with product enum ranges.
- `core/wto_trade_schema.mcf:19`: `importSource`.
- `core/wto_trade_schema.mcf:26`: `exportDestination`.
- `core/wto_trade_schema.mcf:33`: `tradePartner`.
- `stat_vars/us_ita_stat_vars.mcf:1`: annual two-way trade with `tradePartner`.
- `stat_vars/wto_trade_stat_vars.mcf`: WTO import/export StatVars.
- `stat_vars/USMonthlyRetailSales_statvars.mcf`: retail/sales commerce patterns.

## Mistakes

- Do not encode partner country as observation place when it is the trade partner dimension.
- Do not create a separate measured property for each product category; use product constraints.
- Do not collapse import and export into one StatVar unless the source concept is explicitly two-way trade.
