# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.frontdeskreview/front-desk-review-data MCP server (v1.2.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `list_sections`, `search_vendors`, `compare`, `get_normalized_pricing`, `get_benchmark`, `find_best`, `list_coverage`, `whats_changed`, `get_price_history`, `get_independent_test_coverage`, `price_movers`, `volatility_for_entity`, `most_volatile_in_category`, `list_product_categories`, `search_products`, `compare_products`, `find_products`, `list_cost_decoders`, `get_cost_decoder` — the kept captured surface, 19 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `vendorprices error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
