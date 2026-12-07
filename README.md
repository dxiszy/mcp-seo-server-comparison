# Best MCP server for SEO: do you need one aggregator or five subscriptions? What each costs, which ones can write to your site, and how per-call billing actually adds up

Two prices settle most of this question. Ahrefs includes MCP access from its Lite plan at $129/month (per Ahrefs' docs; a November 2026 review quotes €119/month, so check the currency on the page you land on). Semrush includes 50,000 MCP API units from $139.95/month on SEO Classic Pro. If either bill already leaves your account, the best MCP server for SEO is the one sitting inside the subscription you already pay for.

If neither does, you're choosing between buying one data subscription and metering queries as you go. treg is the metered route: one token, 4,300+ catalogued endpoints from 140+ providers, a single MCP endpoint at `treg.to/mcp`, billed per call at the provider's own rate off a prepaid balance. The rest of this piece covers what that costs against the subscription alternative, which servers can actually change something on your site, and where the meter works against you.

> **Quick pick:** Already paying for Ahrefs, Semrush or SE Ranking, switch on their MCP and add a free Search Console server. Need third-party data from more than one vendor without three monthly minimums, use treg: one credential, pay per call, and calls made with your own provider key aren't metered at all. 👉 [Set up treg and connect it to Claude Code](https://go.treg.to/frvps)

## The three questions that separate these servers

Cost model comes first, because it's the only difference that can't be fixed later. Subscription servers (Ahrefs, Semrush) give you a monthly allowance of API units and stop you when it runs out. Prepaid servers (DataForSEO, treg) let you spend down a balance with no monthly floor. Free-with-setup servers (the community Search Console projects, Google's own Analytics MCP) cost an afternoon of Google Cloud configuration and nothing after that.

Write access is second. Almost everything in this category reads. A short list can submit URLs, edit crawl settings, publish posts or run read-write SQL, and the safety design around those powers varies enormously between vendors.

Coverage is third, and it's where the marketing gets loose. A server with 82 endpoints and a server with one well-chosen endpoint can be equally useful. What matters is whether the specific questions you ask your assistant can be answered without you exporting a CSV first.

## How treg bills, since there's no Basic/Pro/Max ladder to compare

treg doesn't sell tiers with included quotas. Everything runs through one prepaid balance, and the rate you pay is the upstream provider's own rate for that endpoint. That's a different shape from every subscription in this comparison, so it's worth stating precisely what triggers a charge.

| What you do | What it costs | Detail |
| --- | --- | --- |
| Call a catalogued endpoint on treg's key | Metered against your prepaid balance | At the provider's own rate for that endpoint |
| Call the same endpoint with your own provider key | Not metered | treg injects your credential server-side and relays the response |
| Search or browse the catalog | Nothing | No token required for catalog routes |
| Cap spend | Per-tag budgets | Budgets are set per organisation and dimension |

The mechanism matters for trust as much as for price. A call is the real upstream request: the provider's path, its parameters, its response, relayed verbatim. treg holds the credential, not your laptop. If a provider changes its API, your requests don't break because nothing in the middle is modelling that provider's schema.

Two operational details worth knowing before you wire it into an agent. REST calls authenticate with an `X-Treg-Token` header, while `Authorization: Bearer` only works against the MCP endpoint, and putting your treg token in the bearer slot on a REST call returns a 401. The setup path is a single install command, plus an `llms.txt` file you point a coding agent at so it learns the call format, prices, errors and retries on its own.

👉 [See what the catalog charges per endpoint](https://go.treg.to/frvps)

## What the same data costs as separate subscriptions

The useful comparison isn't treg versus one vendor. It's treg versus the four or five subscriptions a working SEO stack usually involves. Here are the monthly list prices shown in treg's own catalog for endpoints it proxies.

| Provider | What you'd use it for | List price in catalog |
| --- | --- | --- |
| Semrush | Keyword volume and ideas | $139/mo |
| Moz | Backlinks and anchors | $99/mo |
| SerpApi | Live SERP results, AI Overview citations | $75/mo |
| SE Ranking | Rank tracking | $65/mo |
| Majestic | Trust and citation flow | $50/mo |
| SpyFu | Domain and ad history | $39/mo |
| SEOTesting | Search Console access (OAuth) | $40/mo |
| Supermetrics | GA4 sessions and goals (OAuth) | $69/mo |

Take five of those that a typical content team touches in a week: Semrush, Moz, SerpApi, SE Ranking and SEOTesting come to $418/month in list subscriptions. Through treg you'd pay per call for the same endpoints, at those same provider rates, with no monthly minimum on any of them.

That's the honest version of the pitch, and it comes with a condition. Metering at the provider's rate doesn't discount the data. If you pull five thousand keyword rows a day from one vendor, that vendor's own subscription will beat the meter, because subscriptions are priced for volume and meters are priced for precision. treg wins when your queries are spread thin across many providers, or when your volume is low enough that a monthly minimum is wasted money.

## Where a subscription is still the right buy

Three cases where you should not route through an aggregator.

You run heavy volume on a single index. If 80% of your questions are "what does Ahrefs think about this domain", buy Ahrefs Lite at $129/month and use its included units.

You need a crawler with a UI. Screaming Frog's MCP server has shipped inside the desktop app since version 24, and it's the only option here that starts crawls, reads crawl data and exports files from your own machine. It needs a paid licence (€245/year, or £199/year depending on the currency you're quoted), and the free version caps you at 500 URLs. Nothing hosted replaces it for a full technical audit.

You want project-level advice rather than raw numbers. SEOptimate's server at €199/month (€179/month billed yearly) answers questions about sites you manage, using your Search Console data, your pages, your action centre and your competitors. It won't give you market data on an arbitrary domain, so it pairs with a data source rather than replacing one.

👉 [Try treg on a single provider before you cancel anything](https://go.treg.to/frvps)

## Which servers can actually change something

Most SEO MCP servers are read-only, and the few that write are worth naming precisely, because "the AI can edit my site" is the fear that stops people connecting anything.

Documented write capabilities in this comparison: InsightfulPipe exposes 12 write actions on Bing Webmaster Tools (submit URLs, content and sitemaps; update crawl settings), governed by a per-account, per-action switch with deletion-class actions off until an admin enables them, and a read-only connection locks every write until an admin reconnects with read-write. The community `AminForou/mcp-gsc` project can write sitemaps and sites. Google's Analytics MCP can change connected settings in write mode. BigQuery's connector has one read-write SQL tool that requires explicit approval before execution. RankSpot publishes articles and drafts outreach, with approval before anything sends. SE Ranking, Serpstat and Nightwatch can create projects and audits.

treg sits at a different layer. It relays the provider's real request with the credential injected server-side, so the write scope is whatever that provider's own endpoint allows and nothing more. The public API reference documents budgets, connections, secrets and tool management; it does not describe a per-action write toggle. Your controls are which provider keys you attach and how you cap spend per tag. If you're pointing an agent at a provider that has destructive endpoints, attach a scoped key rather than a full-permission one.

## The context cost nobody puts in the comparison table

Tool count is a real constraint, not a spec-sheet vanity metric. Ahrefs ships enough tools that some clients refuse the connection outright, which is why its docs mention a `tools` URL parameter for trimming the exposed list. DataForSEO rebuilt its server around a documentation index plus one generic request tool instead of one tool per module. Fewer tools load faster and confuse the model less.

treg follows the same pattern: catalog search plus a generic proxy, 178 documented operations behind it. The trade is a round trip. Your assistant looks up the endpoint first, then calls it, which costs a step that a single-purpose server wouldn't. If your question is "top queries for this site last 28 days", a narrow server answers in one hop and an aggregator answers in two.

## What treg openly can't do

The catalog lists its own gaps, which is more useful than a features page. Brand mentions in AI answers have no official API. Cited-source tracking has no official API, and the rate-limited option is flagged as such. Google Trends has no official API. LinkedIn pages are partner-only, TikTok's ad library is an EU-only UI, and X posts run through an API priced at $200/month.

It also doesn't route for you. When several providers can answer the same question, the catalog shows them side by side with measured success rate, speed and price, and stops there. No automatic routing, no failover. You choose, and you own that choice.

## Start price and the one limit that matters, per competitor

Prices below come from vendor documentation and third-party reviews dated September to November 2026. Where two sources disagree, both figures are listed with their billing basis, because the difference is usually currency or annual versus monthly, and merging them into one number would be wrong.

| Server | Start price | Limit worth knowing |
| --- | --- | --- |
| Ahrefs | $129/mo Lite (€119/mo quoted elsewhere) | The $29 Starter plan doesn't include MCP; OAuth keys default to 200,000 units/mo; custom scripts can't call the MCP endpoint |
| Semrush | $139.95/mo SEO Classic Pro with 50,000 MCP units (also quoted €112/mo billed yearly, and $199/mo) | Higher tiers need a paid add-on units package |
| SE Ranking | €45 per 250,000 credits, $50 minimum deposit (elsewhere $129/mo Core) | Not stated whether MCP calls draw from the same credit pool as the API |
| DataForSEO | Pay as you go, $1 trial credit | The $50 is a minimum top-up, not a monthly fee; unused balance stays on the account |
| Screaming Frog | €245/yr or £199/yr | Desktop and local only; free version caps at 500 URLs |
| Search Console (community) | Free with your own Google Cloud project; hosted versions from free to about €5/mo | No Google-official Search Console MCP exists |
| Firecrawl | Free 1,000 credits/mo; Hobby $19 (or $16/mo quoted elsewhere) | Scraping and site mapping, not a search index |
| InsightfulPipe | $29.99/mo | Backlinks and crawl access require the $105 Max plan |

## Questions that come up before people connect anything

**Is there an official Google Search Console MCP?** No. Google publishes an Analytics MCP and a BigQuery connector, but Search Console access comes from community projects or hosted third parties, all going through the same Search Console API. Budget an afternoon for the Google Cloud project on the free route.

**Can an MCP server publish to my site?** None of the servers here publish content on their own authority. The write actions that exist are submissions (Bing, sitemaps), settings changes, project creation and, in RankSpot's case, article publishing that waits for your approval.

**I already pay for Ahrefs. Do I need a second server?** Not for Ahrefs data. Turn on its MCP, note that the $29 Starter tier doesn't include it, and spend your next dollar on Search Console coverage instead.

**Does treg replace DataForSEO?** It can call DataForSEO endpoints, including Labs keyword difficulty and backlinks. Whether that's cheaper depends on volume: DataForSEO's own $50 top-up is a prepayment, so light use leaves money sitting there, while the same queries through treg draw down a balance you're already spending across other providers.

**How do I keep the bill predictable?** Set budgets per tag before you hand the token to an agent. The budget routes are documented and enforced at the organisation level, which is a firmer control than watching a usage graph after the fact.

## Pick by situation

You pay for Ahrefs or Semrush already: enable their MCP, add a free Search Console server, keep your money. You need technical crawling on your own machine: Screaming Frog, one licence, no cloud. You need market data on any domain at low or unpredictable volume: a metered setup beats a subscription floor every month it goes unused. You need several unrelated sources in one session, Search Console plus SERPs plus backlinks plus GA4, and you don't want four logins: that's the case treg was built for.

Before you pay anything, confirm two things on the page you land on: the billing period and the renewal price in the currency you'll actually be charged, and whether MCP access is included in the specific tier you're buying rather than a higher one. Both have caught people out in this category within the past three months.

👉 [Get your treg token and start with one call](https://go.treg.to/frvps)
