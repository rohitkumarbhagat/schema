# Domain Guide: Trade And Commerce

Use this for imports, exports, trade partner, commodity, product, retail commerce, and sales concepts.

## Rules

- `PREFER`: Use `populationType: dcid:EconomicActivity` and `measuredProperty: dcid:amount` for trade value flows.
- `PREFER`: Put partner countries or regions in `tradePartner` for two-way trade.
- `PREFER`: Put imported products in a product constraint and import/export side in a source or destination constraint when the concept is directional.
- `PREFER`: Use the product/category vocabulary rather than raw source labels for trade products when possible.
- `OBSERVED`: Trade examples usually make partner/product constraints explicit instead of embedding them only in the DCID.

## Do Not Rules

- `MUST`: Do not encode trade partner, product, or flow direction only in the DCID or `name`. Evidence: `EX-TRADE-TWOWAY-001`, `EX-TRADE-IMPORTS-PRODUCT-001`.
- `PREFER`: Do not use a generic amount StatVar without trade constraints when the input identifies partner, product, import, or export dimensions. Evidence: `EX-TRADE-IMPORTS-PRODUCT-001`.
- `PREFER`: Do not use raw source product labels when a reusable product/category node is available.

## Examples To Load

- Two-way trade with partner: `EX-TRADE-TWOWAY-001`.
- Product-specific imports: `EX-TRADE-IMPORTS-PRODUCT-001`.
