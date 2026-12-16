# Best Financial Data MCP Servers for AI Agents in 2027

A comparison of seven financial data Model Context Protocol (MCP) servers for AI agents, financial research assistants, fintech applications, and developer workflows. The comparison covers stock prices, financial statements, ETF and mutual fund data, SEC filings, tool architecture, authentication, client compatibility, and underlying API access.

**Maintained by [FinImpulse](https://finimpulse.com/), one of the providers included in this guide.** Providers are listed alphabetically. This comparison is based on published documentation and tool catalogs rather than independent performance tests. Competitor documentation was reviewed on December 10, 2026. This is a selected comparison, not an exhaustive directory or a numerical ranking.

## Contents

- [Financial MCP servers at a glance](#financial-mcp-servers-at-a-glance)
- [Financial datasets available through MCP](#financial-datasets-available-through-mcp)
- [Tool architecture and discovery](#tool-architecture-and-discovery)
- [Authentication and deployment](#authentication-and-deployment)
- [Provider profiles](#provider-profiles)
- [Pricing and API access](#pricing-and-api-access)
- [Which financial MCP server should you choose?](#which-financial-mcp-server-should-you-choose)
- [Financial research workflows](#financial-research-workflows)
- [Validating AI-generated financial figures](#validating-ai-generated-financial-figures)
- [Developer evaluation checklist](#developer-evaluation-checklist)
- [Frequently asked questions](#frequently-asked-questions)

## Financial MCP servers at a glance

| Provider | Workflows to evaluate | MCP tool architecture | Hosted MCP | Official documentation |
| --- | --- | --- | --- | --- |
| Alpha Vantage | Market time series, technical indicators, company research | API functions exposed as tools | Yes | [MCP](https://mcp.alphavantage.co/) |
| EODHD | International historical prices, fundamentals, market events | 72 tools documented | Yes | [MCP](https://eodhd.com/financial-apis/mcp-server-for-financial-data-by-eodhd) |
| Financial Modeling Prep (FMP) | Company financials, estimates, ratios and corporate research | Up to 28 grouped tools; plan-dependent | Yes | [MCP](https://site.financialmodelingprep.com/developer/docs/mcp-server) |
| FinImpulse | Global stocks, ETFs, mutual funds, historical holdings, SEC disclosures and cross-dataset research | Dedicated dataset-specific tools | Yes | [MCP](https://finimpulse.com/mcp-server/) |
| Finnhub | Company research, estimates, fund holdings, filings and alternative data | 75 tools documented | Yes | [MCP](https://finnhub.io/static/finnhub-how-to-connect-mcp-server.html) |
| Massive (formerly Polygon.io) | US market microstructure, intraday data, options and programmatic market research | Dynamic API discovery and execution | Yes | [MCP](https://massive.com/docs/ai-tools/quickstart) |
| Twelve Data | Global time series, technical indicators, funds and multi-asset research | Dataset-specific tools | Yes | [MCP](https://github.com/twelvedata/mcp) |

All seven providers also offer direct HTTP API access. MCP makes it possible for compatible AI clients to select and call data retrieval tools without a developer implementing a separate adapter for each API operation.

A larger tool count is not evidence of better data, broader coverage or higher agent accuracy. Grouped tools and dynamic endpoint discovery can cover multiple API operations through a single MCP tool.

## Financial datasets available through MCP

The table describes documented MCP dataset families, not every dataset available in each provider's REST API. **Yes** means the relevant family is documented; **Check** means the precise MCP capability or scope was not established in this review. It does not mean the feature is unavailable. Availability depends on the account, subscription, market, instrument and endpoint.

| Provider | Stock prices and history | Company financials | ETF data / holdings | Mutual fund-specific data | SEC filings / ownership |
| --- | --- | --- | --- | --- | --- |
| Alpha Vantage | Yes | Yes | ETF profiles | Check | Insider transactions; check form-level access |
| EODHD | Yes | Yes | ETF fundamentals / holdings | Fund fundamentals; check holdings | SEC forms and insider records; check exact scope |
| FMP | Yes | Yes | Yes | Fund data; check specific endpoints | Yes |
| FinImpulse | Yes, including US real-time and intraday | Yes | Yes, including historical holdings | Yes | CIK, filing events, 4, 8-K, 13F, 10-K/10-Q segments, 13D/13G |
| Finnhub | Yes | Yes | Yes, including historical constituents | Yes | SEC filing search, insider and ownership data |
| Massive | Yes, primarily US equities | Yes | US-listed ETF prices; check holdings | Check | Check exact regulatory dataset |
| Twelve Data | Yes | Yes | Yes | Yes | SEC filings, insider and institutional records |

Sources: official MCP documentation and repositories linked in the provider profiles. For grouped and dynamic servers, verify the individual API operations available through the active MCP session. An API endpoint's existence does not automatically establish access under a particular plan.

For live market data, confirm whether the price is an exchange feed, a consolidated quote, a venue-specific value, an indicative price or an end-of-day observation. MCP itself does not define market-data latency or refresh frequency. It also does not imply continuous streaming of prices to the model.

## Tool architecture and discovery

MCP clients typically discover a server's available operations through `tools/list` and invoke an operation through `tools/call`. See the [MCP specification](https://modelcontextprotocol.io/specification/latest) for protocol details.

Financial MCP servers use several approaches to organizing their operations:

| Approach | How it works | Examples | What to evaluate |
| --- | --- | --- | --- |
| Dedicated tools | Individual operations have their own names and parameter schemas | FinImpulse, Alpha Vantage | Schema clarity, correct tool selection, number of definitions loaded into context |
| Grouped tools | A tool represents a data category with a parameter selecting the endpoint | FMP | Correct endpoint selection, conditional parameters and plan-aware availability |
| Dynamic discovery | A small set of tools searches the API catalog and executes the selected operation | Massive | Discovery quality, extra round trips and handling of intermediate results |

Dedicated tools can make financial tasks explicit: retrieving a balance sheet and retrieving historical ETF composition are distinct operations with different required parameters. Grouped or dynamic architectures can reduce the initial number of tool definitions and expose a broad API surface. The appropriate model depends on agent complexity, client limits and the number of datasets used in a workflow.

Measure tool-selection accuracy and total model tokens using your own workload. Counting tools or comparing a single prompt is insufficient to establish production performance.

## Authentication and deployment

| Provider | Hosted connection | Hosted authentication | Local provider-maintained server |
| --- | --- | --- | --- |
| Alpha Vantage | `https://mcp.alphavantage.co/mcp` | OAuth | Yes, Python package |
| EODHD | `https://mcp.eodhd.com/v2/mcp` | OAuth 2.1; API-key v1 also documented | Yes |
| FMP | `https://financialmodelingprep.com/mcp` | API key; OAuth for approved clients | Not documented in official hosted-server guide |
| FinImpulse | `https://mcp.finimpulse.com/mcp` | OAuth 2.0 | Yes, TypeScript / npm / stdio |
| Finnhub | `https://mcp.finnhub.io/mcp` | OAuth | Check |
| Massive | `https://mcp.massive.com/` | OAuth | Yes, Python |
| Twelve Data | `https://mcp.twelvedata.com/mcp` | OAuth | Yes, Python / stdio / HTTP |

Connection URLs are listed without secrets. Use the provider's official setup instructions for the chosen client. A custom MCP connection, an official connector in an AI application's directory and a locally installed MCP package are different distribution methods. Availability depends on client support, account permissions and transport compatibility.

OAuth can simplify individual user authorization. API tokens remain useful for controlled backend processes and local development. In production, keep credentials outside source code, avoid exposing API keys in URLs or logs where safer authentication is supported, and restrict access to any local HTTP listener.

## Provider profiles

### Alpha Vantage

Alpha Vantage's provider-maintained MCP implementation exposes its financial API functions to AI applications. Its strengths to evaluate include technical indicators, price time series, company fundamentals and economic data. The public repository includes connection instructions for interactive assistants and developer environments.

**Consider for:** price-history exploration, indicator-based research, macroeconomic queries and prototypes. Check daily or per-minute API allowances and access to premium functions before scheduling recurring requests.

[Official MCP](https://mcp.alphavantage.co/) · [GitHub](https://github.com/alphavantage/alpha_vantage_mcp) · [API documentation](https://www.alphavantage.co/documentation/) · [Pricing](https://www.alphavantage.co/premium/)

### EODHD

EODHD connects its international financial datasets to AI clients through a hosted MCP server and a public implementation. It documents price histories, fundamental datasets, ticker resolution and embedded API reference resources. Its official documentation describes 72 tools; earlier announcements list other counts, so the active tool catalog is the appropriate reference for integration testing.

**Consider for:** international end-of-day price research, historical market databases, fundamental data and corporate actions. Review endpoint weights, data packages and exchange-specific coverage.

[Official MCP documentation](https://eodhd.com/financial-apis/mcp-server-for-financial-data-by-eodhd) · [GitHub](https://github.com/EodHistoricalData/EODHD-MCP-Server) · [REST API](https://eodhd.com/financial-apis/) · [Pricing](https://eodhd.com/pricing/)

### Financial Modeling Prep (FMP)

FMP provides an official hosted MCP interface to its Stable API. Related endpoints are grouped under category-level tools such as `statements`, `quote` and `secFilings`. The published tool count is up to 28, and discovery is filtered according to the API plan. The official documentation also describes native connectors for Claude and ChatGPT.

**Consider for:** company financial statements, ratios, analyst estimates, market data and corporate research. Check available endpoint selections under the actual key, API limits, data bandwidth and OAuth requirements for custom applications. Third-party FMP MCP implementations are separate from the official server and are not counted here.

[Official MCP documentation](https://site.financialmodelingprep.com/developer/docs/mcp-server) · [REST API](https://site.financialmodelingprep.com/developer/docs) · [Pricing](https://site.financialmodelingprep.com/pricing-plans)

### FinImpulse

[FinImpulse](https://finimpulse.com/) provides a financial data layer for AI agents and software applications, with a REST API and a provider-maintained MCP server. Its MCP tools cover market data, company fundamentals, funds, ownership, SEC filings, corporate events, financial news and macroeconomic indicators.

FinImpulse supports global stocks, ETFs, mutual funds, market indices and currency pairs. The same underlying datasets can be retrieved directly through the REST API when an application requires deterministic access, scheduled processing or independent numerical validation.

#### Financial data available through FinImpulse MCP

| Dataset | Coverage and research tasks |
| --- | --- |
| Asset search and reference data | Find stocks, ETFs, mutual funds and indices; resolve asset identity and listing details |
| Global market prices | Price snapshots and historical price series; dividends, splits and other supported corporate actions |
| US stock prices | Real-time US prices and intraday OHLCV; check the active tool catalog for supported operations and intervals |
| Company fundamentals | Income statements, balance sheets, cash flow, valuation measures, growth and financial metrics |
| Analyst data | Analyst coverage, earnings estimates, recommendation history and rating changes |
| Ownership | Institutional and fund holders, insider records and transactions |
| ETF and mutual fund data | Fund profiles, allocation, holdings, performance and risk metrics |
| Historical ETF holdings | Reporting-date discovery and holdings composition for selected historical snapshots |
| SEC EDGAR | CIK search, filing events, Form 4, Form 8-K, Form 13F, 10-K/10-Q revenue segments, Schedules 13D/13G |
| Financial news and events | Asset-related news, corporate events and economic calendars |
| Macroeconomics and forex | Country-level economic series and historical currency exchange rates |

The underlying REST API provides four US market data endpoints: `/v1/us-stocks/trades`, `/v1/us-stocks/quotes`, `/v1/us-stocks/ohlcv`, and `/v1/us-stocks/ohlcv/history`. Verify their individual MCP mappings through `tools/list`. US market coverage spans 15 exchanges and one ATS: Nasdaq, Nasdaq Texas, Nasdaq PSX, NYSE, NYSE Arca, NYSE American, NYSE Texas, NYSE National, Cboe EDGA, Cboe EDGX, Cboe BZX, Cboe BYX, MEMX, MIAX Pearl Equities, IEX, and Blue Ocean ATS.

Coverage varies by asset and dataset. Global price snapshots, real-time US stock data and fund NAVs have different freshness characteristics. Historical fund holdings are available for supported reporting dates, not as continuous portfolio observations.

#### SEC EDGAR research through MCP

FinImpulse separates filing discovery from form-specific structured data retrieval. An agent can resolve a filer, find relevant filings, and retrieve the specific records needed for further analysis.

| SEC dataset | Purpose | REST API reference |
| --- | --- | --- |
| CIK search | Identify companies and other SEC filers | [CIK Search](https://developers.finimpulse.com/v1/sec-filings/cik/) |
| Filing events | Locate filing types, dates, accession numbers and original documents | [SEC Filing Events](https://developers.finimpulse.com/v1/sec-filings/events/) |
| Form 4 | Extract reported insider transactions and holdings | [Insider Transactions](https://developers.finimpulse.com/v1/sec-filings/insider-transactions/) |
| Form 8-K | Review material corporate disclosures | [Current Reports](https://developers.finimpulse.com/v1/sec-filings/current-reports/) |
| Form 13F | Retrieve institutional manager positions from reported filings | [Institutional Holdings](https://developers.finimpulse.com/v1/sec-filings/institutional-holdings/) |
| Forms 10-K and 10-Q | Analyze reported revenue and operating income by segment | [Revenue Segments](https://developers.finimpulse.com/v1/sec-filings/revenue-segments/) |
| Schedules 13D and 13G | Research disclosed beneficial ownership positions | [Beneficial Ownership](https://developers.finimpulse.com/v1/sec-filings/beneficial-ownership/) |

The form-specific operations can be combined with financial statements, historical prices, news and ownership datasets. This is particularly useful for research that spans multiple financial events or reporting periods. Keep report dates, filing dates, amendments and market-data timestamps distinct. A Form 13F filing, for example, reports positions at the end of a reporting period rather than a live portfolio.

#### Connecting FinImpulse to AI clients

Use the hosted server for compatible remote MCP clients:

```text
https://mcp.finimpulse.com/mcp
```

Authentication is handled by OAuth. For a local stdio connection, use the public npm package with a FinImpulse API token. Example configuration for a client supporting the `mcpServers` format:

```json
{
  "mcpServers": {
    "finimpulse": {
      "command": "npx",
      "args": ["-y", "finimpulse-mcp-server"],
      "env": {
        "API_TOKEN": "YOUR_FINIMPULSE_API_TOKEN"
      }
    }
  }
}
```

The [MCP setup guides](https://developers.finimpulse.com/mcp-clients/) cover compatible AI clients, and the [source repository](https://github.com/finimpulse/mcp-server-typescript) contains current installation details and tool definitions. The local package requires Node.js 18 or later. Client-specific settings may differ. Use a secure credential store in production rather than committing tokens to configuration files.

**Consider for:** AI agents combining global asset data, financial statements, historical fund composition, SEC disclosures and market events, with direct REST access for programmatic validation.

[Official MCP](https://finimpulse.com/mcp-server/) · [GitHub](https://github.com/finimpulse/mcp-server-typescript) · [MCP documentation](https://developers.finimpulse.com/model-context-protocol/) · [REST API](https://developers.finimpulse.com/) · [API pricing](https://finimpulse.com/api/pricing/)

### Finnhub

Finnhub documents a hosted MCP server with 75 tools spanning traditional market datasets and alternative data. Its catalog includes company research, estimates, earnings materials, filing discovery, fund composition and economic information, among other categories.

**Consider for:** research workflows combining company information with earnings materials, global fund exposures or alternative datasets. Verify which tools and underlying records are included in the selected subscription. Finnhub documents MCP consumption under its existing API limits.

[Official MCP setup](https://finnhub.io/static/finnhub-how-to-connect-mcp-server.html) · [REST API](https://finnhub.io/docs/api) · [Pricing](https://finnhub.io/pricing)

### Massive (formerly Polygon.io)

Massive's MCP implementation uses dynamic discovery instead of a separate tool definition for every REST endpoint. Its public repository describes three core operations for searching the API catalog, executing API calls and querying stored results. The self-hosted implementation supports additional local processing, including SQL over retrieved data. Its hosted service uses account-specific entitlements.

**Consider for:** US market data, intraday bars, trade and quote research, options and larger programmatic queries. Assess how well the agent discovers endpoints and manages intermediate datasets. The public repository labels its implementation experimental; verify release stability before production deployment.

[Official MCP quickstart](https://massive.com/docs/ai-tools/quickstart) · [GitHub](https://github.com/massive-com/mcp_massive) · [REST API](https://massive.com/docs/rest/stocks/overview) · [Pricing](https://massive.com/pricing)

### Twelve Data

Twelve Data offers hosted and local MCP deployment options for accessing its financial API. The official repository documents price time series, technical indicators, fundamentals, fund data, news and regulatory datasets. The hosted configuration uses account authorization, while local installations use an API key.

**Consider for:** international price time series, multi-asset research, technical indicators and fund-related workflows. Check the credit weight of each requested operation, exchange entitlements and the distinction between REST retrieval and continuous streaming.

[Official MCP repository](https://github.com/twelvedata/mcp) · [REST API](https://twelvedata.com/docs/) · [Pricing](https://twelvedata.com/pricing) · [Business pricing](https://twelvedata.com/pricing-business)

## Pricing and API access

The MCP package, AI client subscription and financial data subscription are separate cost considerations. A free MCP implementation does not imply unrestricted data access. The table links to the underlying provider pricing; free API access does not necessarily include every MCP operation, and paid consumer plans may not grant commercial data rights.

| Provider | Underlying API pricing structure | Official pricing |
| --- | --- | --- |
| Alpha Vantage | Free allowance and premium rate-based plans | [Pricing](https://www.alphavantage.co/premium/) |
| EODHD | Dataset packages and weighted call consumption | [Pricing](https://eodhd.com/pricing/) |
| FMP | Subscription tiers, endpoint access, request and bandwidth limits | [Pricing](https://site.financialmodelingprep.com/pricing-plans) |
| FinImpulse | Free monthly allowance and paid monthly request-based plans | [Pricing](https://finimpulse.com/api/pricing/) |
| Finnhub | Free and paid API packages; dataset and rate limits | [Pricing](https://finnhub.io/pricing) |
| Massive | Asset-class subscriptions and business entitlements | [Pricing](https://massive.com/pricing) |
| Twelve Data | Weighted API credits and separate streaming allowances | [Pricing](https://twelvedata.com/pricing) |

To compare agent operating costs, measure the underlying data requests required to complete the same task. One user prompt may trigger several tool calls, pagination requests or retries. Include model token costs, provider credits or requests, and any applicable data licenses. Do not compare prices by tool count.

## Which financial MCP server should you choose?

| Primary requirement | Providers to evaluate first |
| --- | --- |
| Global stock, ETF and mutual fund research across multiple datasets | FinImpulse, Finnhub, Twelve Data |
| Historical ETF holdings and reporting-date comparisons | FinImpulse, Finnhub |
| Structured SEC form-level research combined with market data | FinImpulse; evaluate FMP and Finnhub for the exact forms required |
| Company statements, ratios and analyst estimates | FMP, FinImpulse, Finnhub |
| Detailed US trades, quotes and options data | Massive; evaluate FinImpulse for US stock trade and quote tool availability |
| Global end-of-day price history | EODHD, Twelve Data, FinImpulse |
| Technical indicator research | Alpha Vantage, Twelve Data, EODHD |
| Dynamic discovery of API operations and local data processing | Massive |
| Local MCP deployment with direct REST access | FinImpulse, Alpha Vantage, EODHD, Massive, Twelve Data |

These are starting points for evaluation, not exclusive recommendations. A provider may support additional workflows that are not listed here. Test actual datasets before choosing.

## Financial research workflows

The following examples illustrate how an AI agent can combine structured financial datasets. They are sample prompts, not published test results or financial recommendations.

### 1. Investigate a company's earnings event

> Find the latest reported quarterly earnings for Microsoft. Show revenue and operating income by reported segment, relevant 8-K disclosures, and daily closing prices around the filing date. Identify the reporting period and filing date separately.

The agent needs company identification, financial statements, filing discovery, form-specific records and historical prices. For FinImpulse, the relevant REST references include [filing events](https://developers.finimpulse.com/v1/sec-filings/events/), [revenue segments](https://developers.finimpulse.com/v1/sec-filings/revenue-segments/) and [historical prices](https://developers.finimpulse.com/v1/histories/). Market movements around a filing do not establish a causal relationship.

### 2. Compare ETF holdings over time

> Find the two most recent available holdings reporting dates for SPY. Compare the reported constituent weights, and list additions, removals and the largest weight changes between those dates.

The workflow requires historical holdings snapshots and their exact reporting dates. FinImpulse provides [holdings dates](https://developers.finimpulse.com/v1/holdings/history/dates/) and [historical holdings](https://developers.finimpulse.com/v1/holdings/history/) operations. Changes in weight may reflect price movements, fund flows or portfolio adjustments; holdings snapshots alone do not identify the cause.

### 3. Review an institutional manager's Form 13F

> Locate the two latest comparable quarterly Form 13F filings for Berkshire Hathaway. Identify the reporting dates, compare reported position sizes and indicate whether an amendment exists.

Use filer identification, filing discovery and form-specific holdings. The [FinImpulse institutional holdings API](https://developers.finimpulse.com/v1/sec-filings/institutional-holdings/) provides structured filing data. A reported change between quarters does not reveal the exact transaction date or a manager's complete portfolio.

### 4. Compare global companies in one currency

> Compare the last three completed fiscal years of revenue and operating income for two companies listed in different countries. Show reported currencies first, then explain the exchange-rate dates and conversion method used for any normalized figures.

This requires company identification, reporting periods, financial statements and exchange-rate data. Fiscal years, accounting definitions and exchange-rate methodology must be reconciled explicitly before making comparisons.

## Validating AI-generated financial figures

An MCP server gives an AI agent access to structured external data. It does not guarantee that a language model will reproduce every returned number correctly. A model can select the wrong reporting period, misinterpret units, confuse currencies, round incorrectly or generate a value absent from the tool response.

If exact numerical accuracy is critical, developers can validate the final output programmatically against the provider's REST API. All financial datasets exposed by FinImpulse MCP are also accessible through its [REST API](https://developers.finimpulse.com/).

A production workflow can use the following controls:

1. Store the original tool result with the instrument identifier, requested parameters and retrieval timestamp.
2. Generate a structured response containing values, units, currencies, periods and source references.
3. Retrieve or verify the corresponding records through the REST API using equivalent parameters.
4. Compare values deterministically, applying explicit rounding rules or calculation formulas where necessary.
5. Flag mismatches and missing values before displaying or publishing the result.

For changing prices, a second REST request may legitimately produce a different quote. Validate against the original observation or a matching timestamp when supported. For historical holdings and filings, preserve the reporting date, accession number and amendment status. For derived metrics, validate the inputs and recompute the formula rather than comparing the derived result to an unrelated raw field.

Direct REST validation checks the agent's handling of provider data; it is not independent verification of the provider's source data. Where necessary, verify figures against the original exchange, fund administrator or regulatory document.

## Developer evaluation checklist

Before deploying a financial MCP server, run the same test cases against the providers under consideration:

- **Tool discovery:** Does the agent select the correct operation and parameters without extensive prompt instructions?
- **Asset identity:** Are ticker, exchange, currency and instrument type resolved correctly?
- **Dataset access:** Which required operations are available under the selected account and plan?
- **Freshness:** Are timestamps, reporting dates, source types and price delays identifiable?
- **Historical depth:** Can the server retrieve the required dates and intervals for the exact instruments?
- **Response size:** How many records, calls and model tokens are required for a representative task?
- **Missing data:** Are empty results, unavailable fields and access-denied errors distinguishable?
- **Numerical fidelity:** Can generated figures be validated against the underlying API results?
- **Security:** Are credentials scoped appropriately, and are tool results treated as untrusted input?
- **Reliability:** How does the integration handle timeouts, pagination, rate limits, retries and connection failures?
- **Licensing:** Does the intended use require additional data permissions or contractual arrangements?

Track the exact server version, client, model, subscription and test date. Results from one configuration may not generalize to another.

### Commercial use and market-data rights

An MCP connection is a technical access mechanism. It does not grant rights to display, redistribute or sublicense financial data beyond the applicable agreements. AI-generated outputs may also contain underlying data subject to restrictions.

FinImpulse's standard API access grants rights to use its platform, software and technology services only. It does not include exchange or market-data licenses, and its fees do not cover those licenses. FinImpulse does not act as an exchange licensing agent. Subject to plan and dataset restrictions, its standard terms allow internal business use and display of FinImpulse Data within a customer's own commercial application, while certain redistribution and data-feed uses require prior written authorization. The customer is responsible for determining, obtaining and paying for applicable third-party permissions. See the [FinImpulse Terms of Service](https://finimpulse.com/terms-of-service/). Other providers have their own contractual rules; consult their published terms and commercial licensing teams.

## Frequently asked questions

### What is a financial data MCP server?

It is a service exposing financial data retrieval operations through the Model Context Protocol. Compatible AI clients can discover operations and call them to retrieve structured information from a data provider. Common datasets include market prices, financial statements, fund holdings, news and filings.

### Which financial MCP servers work with ChatGPT and Claude?

Alpha Vantage, EODHD, FMP, FinImpulse, Finnhub, Massive and Twelve Data document connection options for these clients. Installation methods, native connector availability and account requirements differ. Check the provider's current setup instructions and your client's supported transports.

### Which MCP server provides global stocks, ETFs and mutual funds?

FinImpulse, Finnhub and Twelve Data are candidates for workflows requiring all three asset categories. EODHD and FMP also document fund-related datasets. Verify the specific asset, market, fund fields and historical coverage needed for your application.

### Which MCP servers provide historical ETF holdings?

FinImpulse documents dedicated operations to list available reporting dates and retrieve historical ETF holdings. Finnhub also documents historical fund constituents. Verify snapshot coverage, constituent fields and reporting frequency for each fund.

### Can an AI agent access SEC EDGAR filings through MCP?

Yes. FinImpulse provides MCP operations covering CIK lookup, filing discovery, Form 4, Form 8-K, Form 13F, revenue segments from Forms 10-K and 10-Q, and Schedules 13D and 13G. FMP, Finnhub, Twelve Data and EODHD also document regulatory data access. Compare structured form-specific fields separately from filing search or document retrieval.

### Can MCP provide real-time stock prices and intraday data?

Yes, where supported by the connected provider and the account's data entitlements. FinImpulse offers real-time US stock prices and intraday OHLCV bars alongside global historical prices. Other providers including Massive, Alpha Vantage and Twelve Data offer real-time or intraday datasets. A real-time price returned by an MCP tool is a retrieved observation, not necessarily a continuous stream or a guarantee of end-to-end response latency.

### Are financial data MCP servers free?

Some providers offer free API tiers, and some server packages are open source. Data access can still be subject to subscription limits and restricted endpoints. FinImpulse offers a free API tier; see its [pricing page](https://finimpulse.com/api/pricing/) for current allowances. Check the underlying API plan, AI client requirements and dataset entitlements before relying on free access.

### Does MCP eliminate hallucinations in financial analysis?

No. MCP makes structured external data available to a model. Incorrect tool selection, missing data, calculation errors and inaccurate summaries remain possible. Developers can compare generated figures against matching REST API records when exact accuracy is required.

### What is the difference between REST API and MCP for financial data?

REST is a direct programmatic interface for retrieving data with explicit requests. MCP provides a standardized tool interface that an AI application can use to discover and invoke those operations. REST is useful for deterministic data retrieval, validation and scheduled pipelines; MCP is useful for flexible agent-driven research. Both can be used together.

### Does a higher MCP tool count mean a better server?

No. Some implementations expose individual endpoints, others organize endpoints into groups, and others dynamically discover them. Evaluate actual dataset coverage, successful task completion, response size, latency and licensing under the intended workload.

---

For a comparison of the underlying REST APIs, see the companion guide: [Best Financial Data APIs for Developers in 2027](https://github.com/finimpulse/financial-data-api-comparison).

For FinImpulse MCP setup and API integration, see [finimpulse.com/mcp-server](https://finimpulse.com/mcp-server/) and [developers.finimpulse.com](https://developers.finimpulse.com/).
