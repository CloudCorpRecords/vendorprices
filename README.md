# vendorprices

Provenanced vendor and product pricing index: history, benchmarks, comparisons, rebuilt. vendorprices is a local forwarding client for the hosted MCP service at mcp.frontdeskreview.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_sections`** — Enumerate ALL 275 pricing themes this index covers: the deep hub sections (e.g.
- **`search_vendors`** — Search any theme's data index by free-text query across vendor name, domain, integrations, plan notes, and capabilities (e.g.
- **`compare`** — Compare specific vendors side by side by slug within any theme (e.g. Required: `slugs`.
- **`get_normalized_pricing`** — Effective monthly cost per vendor in any theme at a chosen call volume, normalizing flat, per-minute and per-call billing to one comparable number. Required: `callsPerMonth`.
- **`get_benchmark`** — Per-vendor benchmark card by slug within any theme: full provenanced record plus dataset-derived indicators (entry price, normalized cost at 100 and 500 calls/mo where call-volume applies, billing models, free-tier presence, compliance, integration breadth). Required: `slug`.
- **`find_best`** — For 'best <theme> for <use case>' and 'cheapest <theme>': returns the theme's vendors ranked by entry price (cheapest first, quote-only last), each with its verified compliance facts (HIPAA/SOC 2/GDPR), free-tier flag, best-for tags, the entry plan's source and its `citation` (figure, plan, sourc...
- **`list_coverage`** — What this index actually covers, so a miss reads as out-of-scope rather than broken.
- **`whats_changed`** — Recent dated price-change capsules, newest first.
- **`get_price_history`** — The full dated price series for ONE product or vendor (by slug), plus derived stats: first-tracked date, current/low/high, number of recorded changes, net %, the largest single move, and the last change. Required: `slug`.
- **`get_independent_test_coverage`** — The independent-testing provenance for ONE product (by category + slug) — a COUNT of evidence, never a quality score. Required: `category`, `slug`.
- **`price_movers`** — Recorded price MOVES across the index within a recency window (default 90 days), newest-and-largest first — each a dated before→after change of a tracked entity.
- **`volatility_for_entity`** — How volatile ONE product or vendor's price has been: a 0-100 volatility score derived from its recorded moves (frequency × average move size), plus change count, net % and last change. Required: `slug`.
- **`most_volatile_in_category`** — Within one category/theme, the entities whose prices have moved the most (ranked by volatility score), plus the category price baseline (count, median current, low/high). Required: `category`.
- **`list_product_categories`** — Enumerate the spec-driven PRODUCT categories this index covers (physical goods like smartphones, laptops, GPUs — distinct from the software/subscription pricing themes).
- **`search_products`** — Search one product category by free-text query across product name, brand, and spec values (e.g. Required: `category`.
- **`compare_products`** — Compare specific products side by side by slug within a category (e.g. Required: `category`, `slugs`.
- **`find_products`** — For 'best <category> under $N' and 'which <category> has the most <spec>': filters a category by maxPriceUsd and/or brand, then ranks by a field — 'priceUsd' (the price of record each product's page prints; default, cheapest first), 'releaseDate', or any of the category's spec keys (descending:tr... Required: `category`.
- **`list_cost_decoders`** — List the 'real cost' decoders — topics where the advertised sticker price hides the true bill (e.g.
- **`get_cost_decoder`** — The REAL all-in monthly cost per vendor for a decoder topic (slug from list_cost_decoders, e.g. Required: `topic`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/vendorprices mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "vendorprices": {
      "command": "npx",
      "args": ["-y", "@reneturcios/vendorprices", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/vendorprices
docker run --rm ghcr.io/cloudcorprecords/vendorprices list_sections '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
vendorprices list_sections '{}'
vendorprices search_vendors '{}'
vendorprices --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `VENDORPRICES_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.frontdeskreview.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so vendorprices sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `vendorprices error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 19 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
