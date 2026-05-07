# Domain Guide: Trade And Commerce

Use this for imports, exports, trade partner, commodity, product, retail commerce, and sales concepts.

## Rules

- `PREFER`: Use `populationType: dcid:EconomicActivity` and `measuredProperty: dcid:amount` for trade value flows.
- `PREFER`: Put partner countries or regions in `tradePartner` for two-way trade.
- `PREFER`: Put imported products in a product constraint and import/export side in a source or destination constraint when the concept is directional.
- `PREFER`: Use the product/category vocabulary rather than raw source labels for trade products when possible.
- `OBSERVED`: Trade examples usually make partner/product constraints explicit instead of embedding them only in the DCID.

## Examples To Load

- Two-way trade with partner: `EX-TRADE-TWOWAY-001`.
- Product-specific imports: `EX-TRADE-IMPORTS-PRODUCT-001`.
