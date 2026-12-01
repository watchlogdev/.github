<p align="center">
  <a href="https://www.watchlog.dev"><img src="https://raw.githubusercontent.com/watchlogdev/.github/main/profile/banner.png" alt="Watchlog – Watch Price Tracker API prices, history and alerts" width="100%"></a>
</p>

<p align="center">

[![Website](https://img.shields.io/badge/Website-watchlog.dev-111827)](https://www.watchlog.dev) [![Get API key](https://img.shields.io/badge/Get%20an%20API%20key-111827)](https://www.watchlog.dev/signup) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.watchlog.dev/docs)

</p>

**Watchlog** tracks **watch prices**: add a reference number (like `126610LN`) or a single listing to your watchlist, Watchlog checks the market on schedule, keeps every check as price history and emails you when the price drops, reaches your target or the watch is back on the market. Everything in the app is available through a REST API, an MCP server and a Chrome extension.

### Why Watchlog?

- **Track a model or a single listing** — a reference number is priced at the lowest asking price across the market; a listing at its own asking price until it's sold.
- **Compare like with like** — narrow a reference to new or pre-owned watches and to the sellers' region or country (`126610LN:used:europe`), each with its own price history.
- **Price history for any reference** — read every price Watchlog has seen, free and without tracking the watch.
- **Alerts by email** — price drops, target prices and watches back on the market.
- **Pay for what you check** — each price check costs 1 credit (about 30 credits a month for a watch checked daily) and failed checks are refunded. Free for 50 products.
- **Use it your way** — the same API key works with the REST API, the MCP server and the Chrome extension.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

```bash
curl -G https://www.watchlog.dev/api/v1/history \
  -H "Authorization: Bearer $WATCHLOG_API_KEY" \
  --data-urlencode "watch_id=126610LN"
```

### Official SDKs

Use Watchlog from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@watchlogdev/sdk`](https://www.npmjs.com/package/@watchlogdev/sdk) | `npm install @watchlogdev/sdk` |
| Python | [`watchlogdev`](https://pypi.org/project/watchlogdev/) | `pip install watchlogdev` |
| Go | [`watchlog-go`](https://pkg.go.dev/github.com/watchlogdev/watchlog-go) | `go get github.com/watchlogdev/watchlog-go` |
| .NET | [`Watchlog`](https://www.nuget.org/packages/Watchlog) | `dotnet add package Watchlog` |
| Ruby | [`watchlogdev`](https://rubygems.org/gems/watchlogdev) | `gem install watchlogdev` |
| PHP | [`watchlogdev/sdk`](https://packagist.org/packages/watchlogdev/sdk) | `composer require watchlogdev/sdk` |
| Java | [`watchlog-java`](https://github.com/watchlogdev/watchlog-java) | build from source, see its README |
| CLI | [`@watchlogdev/cli`](https://www.npmjs.com/package/@watchlogdev/cli) | `npm install -g @watchlogdev/cli` |
| MCP server | [`@watchlogdev/mcp`](https://www.npmjs.com/package/@watchlogdev/mcp) | `npx -y @watchlogdev/mcp` |

### Repositories

- [**Watch Price Alerts API**](https://github.com/watchlogdev/watch-price-alerts-api) — Get an email when a watch price drops or reaches your target
- [**Watch Price History API**](https://github.com/watchlogdev/watch-price-history-api) — Every price Watchlog read for a reference number, with lowest, highest and average
- [**Watch Price Tracker API**](https://github.com/watchlogdev/watch-price-tracker-api) — A watchlist of watch models and listings, checked on schedule
- [**Watch Search API**](https://github.com/watchlogdev/watch-search-api) — Find the reference number of any watch by keyword

### Tools

[MCP server](https://www.watchlog.dev/api/mcp) · [Claude plugin](https://github.com/watchlogdev/watchlog-plugin) · [API docs](https://www.watchlog.dev/docs) · [OpenAPI](https://www.watchlog.dev/openapi.json)

---

📚 [API reference](https://www.watchlog.dev/docs) · 🔑 [Get your API key](https://www.watchlog.dev/signup) · 🌐 [www.watchlog.dev](https://www.watchlog.dev)
