# OQRO REST API

Read-only JSON with 29 endpoints for insider trades, politician trades (Congress), 13F fund moves, company financials and ownership, filings and enforcement, mergers and acquisitions, federal contracts, lobbying, prices, rankings, the economy and a screener. Every row carries `source_url` (the official record) and `oqro_url` (the matching OQRO page). It is the same data as the [MCP server](https://github.com/LdwS123/oqro-mcp), for your own code.

- **Base URL:** `https://oqro.io/api/v1`
- **Access:** free, with no paid tier for the API. Every request needs a personal API key, made in a free OQRO account (no credit card, no trial that runs out). Full, current reference: <https://oqro.io/docs/api>.

## Authentication

Create a key in your account (API keys), name it and copy it: it is shown once. Send it as `Authorization: Bearer oqro_...` or in an `X-API-Key` header (if both are present, `Authorization` wins). Keys are personal and act for your account; they stop working if you revoke them or delete the account. You can hold 5 active keys, and the API keys page shows your requests per day. Call the API from servers or notebooks, never from a web page or distributed app: CORS headers are not sent, on purpose.

```bash
export OQRO_API_KEY=oqro_...
curl "https://oqro.io/api/v1/insider-trades?ticker=NVDA&side=sell&days=180&limit=5" \
  -H "Authorization: Bearer $OQRO_API_KEY"
```

```python
import os, requests

r = requests.get(
    "https://oqro.io/api/v1/insider-trades",
    params={"ticker": "NVDA", "side": "sell", "days": 180, "limit": 5},
    headers={"Authorization": f"Bearer {os.environ['OQRO_API_KEY']}"},
    timeout=30,
)
r.raise_for_status()
for row in r.json()["data"]:
    print(row)
```

All endpoints are `GET`. Responses are JSON and are never cached. Lists are paginated: send the previous page's `pagination.next_cursor` back as `cursor`, unchanged, with the same filters.

Responses are `{ "data": ..., "pagination": ..., "meta": ... }`. Each key may make 60 requests per minute and 5,000 per day (UTC windows), with at most 100 rows per request; over a limit you get `429` and a `Retry-After` header.

## Endpoints (29)

All endpoints are free with a free key. Paged endpoints accept `limit` and `cursor`. The exact parameters, limits and examples of each endpoint are in the live reference: <https://oqro.io/docs/api>. The same endpoints are in an OpenAPI file for Postman or a code generator: <https://oqro.io/openapi.json>.

**Companies**

| Endpoint | What it returns |
|---|---|
| `GET /companies/search?q=` | Covered companies by ticker or part of a name (up to 20). |
| `GET /companies/{ticker}` | Profile, latest close and 12-month change next to the S&P 500, annual revenue and net income from SEC filings, latest FINRA short interest, counts of recent disclosures. |
| `GET /companies/{ticker}/context` | What has been happening at one company: weekly note, recent Form 8-K reports, mergers and acquisitions, 30 and 90 day price moves. Filter: `days`. |
| `GET /compare?a=&b=` | Two companies side by side, with the OQRO comparison page when one exists. |
| `GET /prices/{ticker}` | Daily, weekly or monthly closes next to the S&P 500 (`days`, `interval`, `include_sp500`). |
| `GET /companies/{ticker}/insider-buy-context` | Recent insider open-market purchases, each with where the stock stood on the trade date. |
| `GET /companies/{ticker}/fund-holders` | Mutual funds and ETFs holding the stock, from SEC Form N-PORT. |
| `GET /companies/{ticker}/beneficial-owners` | Owners above 5%, from Schedules 13D and 13G. |
| `GET /companies/{ticker}/risk-factors` | New and removed risk factor headings against the previous annual report. |
| `GET /companies/{ticker}/sec-enforcement` | SEC litigation releases, proceedings and trading suspensions naming the company. |
| `GET /companies/{ticker}/off-exchange` | Weekly dark-pool and other off-exchange volume (FINRA). |

**Insiders, Congress and funds**

| Endpoint | What it returns |
|---|---|
| `GET /insider-trades` | SEC Form 4 trades (open-market purchases and sales by default) or Form 144 notices. Filters: `ticker`, `side`, `kind`, `days`, `min_value`. |
| `GET /congress-trades` | Trades disclosed by members of Congress, official amount ranges. Filters: `ticker`, `member`, `side`, `days`. |
| `GET /votes-near-trades` | Roll-call votes a member cast within 30 days of their own trade, on a bill that touches the traded company. Filters: `member`, `ticker`, `days`. |
| `GET /fund-moves` | Position changes in SEC Form 13F. Filters: `ticker`, `fund`, `change` (new, increased, reduced, exited). |
| `GET /leaderboard` | Members of Congress or insiders ranked by how their disclosed purchases did against the S&P 500. Filters: `kind`, `sort`, `chamber`. |
| `GET /baskets` | Disclosure baskets (insider, Congress and fund purchases under a written rule) against the S&P 500. Filters: `slug`, `members`. |
| `GET /stats/insider` | Insider buying statistics per year since 2006. Filters: `year`, `sector`. |
| `GET /stats/congress` | Congress stock trading statistics per year from 2021. Filter: `year`. |

**Screening, government and market**

| Endpoint | What it returns |
|---|---|
| `GET /screen` | Filter and sort covered companies on published numbers: price change, distance from the 12-month high, market value, revenue, profit, free cash flow, net debt, short interest, disclosed buying, federal contracts. |
| `GET /rankings?metric=` | Companies ranked on buybacks, revenue growth, cash, dividends or R&D share of revenue, from their SEC reports. |
| `GET /contracts` | Prime federal contract awards (USAspending.gov). Filters: `ticker`, `days`, `min_amount`. |
| `GET /lobbying?ticker=` | Federal lobbying spend from LDA reports; quarter totals in `meta.quarter_totals`. |
| `GET /calendar` | Earnings dates, economic releases, 13F and 10-Q deadlines, dividends and splits. Filters: `days`, `kind`, `ticker`. |
| `GET /economy` | Treasury yields, the Fed rate, inflation, jobs, futures positioning and the next releases, each with its date and source. |
| `GET /economy/series` | History of official series: Treasury yields, fed funds, CPI, jobs, CFTC positioning, Treasury cash and debt, Federal Reserve H.10 exchange rates. Without `series`, the list of ids. Filters: `series`, `group`, `from`, `to`. |
| `GET /ma` | Mergers and acquisitions read from SEC 8-K filings. Coverage is partial. Filters: `acquirer`, `target`, `ticker`, `cik`, `sector`, `status`, `from`, `to`, `updated_since`. |
| `GET /ma/{id}` | One deal with every published development and the quoted passage of the filing. |
| `GET /export` | Events as CSV (UTF-8 with BOM), up to 1,000 rows a page and 10,000 per query. |

OQRO reports public filings and is not investment advice.
