<p align="center">
  <a href="https://fuelmyagent.com">
    <img src="assets/banner.png" width="100%" alt="FuelMyAgent: real web data for your AI agent. Free, MIT-licensed plugins for Claude, Codex, Gemini CLI, Copilot, Cursor and more.">
  </a>
</p>

<p align="center">
  <a href="https://fuelmyagent.com"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://fuelmyagent.com/plugins"><b>Plugins</b></a> &nbsp;·&nbsp;
  <a href="https://fuelmyagent.com/scrapers"><b>Scrapers</b></a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@FuelMyAgent"><b>YouTube</b></a> &nbsp;·&nbsp;
  <a href="https://apify.com/muhammadafzal"><b>Apify Store</b></a> &nbsp;·&nbsp;
  <a href="mailto:info@fuelmyagent.com"><b>Email</b></a>
</p>

<h3 align="center">Ask in plain words. Your agent fetches the data and hands back one clean table.</h3>

<p align="center">
  FuelMyAgent builds free, open-source plugins that give AI agents real web data: property listings, license checks,
  job postings, travel fares, used-car prices, leads, competitor ads and more. Each plugin knows which sources to use
  and runs them as Apify Actors on your own Apify account. Apify bills each result and, for most sources, a start fee
  per run.
</p>

<br>

## Plugins

**All in one**

| Plugin | Ask your agent to | Actors |
| :-- | :-- | :-: |
| [**FuelMyAgent**](https://github.com/FuelMyAgent/fuelmyagent) | Do every job below, and get live data from many more websites, with one install and one Apify sign-in | 359 |

Or install a single plugin for just one job. Please don't install both: your AI would see the same skills twice.

**Sales, marketing and e-commerce**

| Plugin | Ask your agent to | Actors |
| :-- | :-- | :-: |
| [**Local Business Leads**](https://github.com/FuelMyAgent/local-business-leads) | Build lead lists for any business type in any city, with phones, websites, ratings and, for five niches, business emails, from Google Maps and 12 more sources | 14 |
| [**Social Media & Ad Research**](https://github.com/FuelMyAgent/social-media-ad-research) | See what a brand advertises on Meta, TikTok, LinkedIn and Google, what trends on YouTube and Reels, and what Reddit says, with a link to every ad | 13 |
| [**E-commerce Product Research**](https://github.com/FuelMyAgent/ecommerce-product-research) | Find where a product is cheapest across Amazon, Walmart, Target, eBay and Google Shopping, audit a Shopify store, find Alibaba suppliers | 17 |
| [**AI Visibility & GEO Audit**](https://github.com/FuelMyAgent/ai-visibility-geo-audit) | See whether ChatGPT, Gemini, Perplexity and Claude mention your brand, which sources they cite instead, and what to fix on your pages | 7 |
| [**Package Tracker**](https://github.com/FuelMyAgent/trackbuddy-parcel-tracker) | Track parcels from DHL, FedEx, UPS, Amazon Shipping, Maersk and 1,000+ carriers via 17TRACK, and flag the late ones in a whole list | 13 |

**Research and due diligence**

| Plugin | Ask your agent to | Actors |
| :-- | :-- | :-: |
| [**Business Verification**](https://github.com/FuelMyAgent/business-verification) | Check contractor and professional licenses, company registry records and filings, UK sanctions, and build vendor due-diligence reports from public records | 37 |
| [**Real Estate Research**](https://github.com/FuelMyAgent/real-estate-research) | Find homes for sale and to rent in 11 countries, check sold prices and comps, pull property records, find agents, get US neighborhood reports | 26 |
| [**Job Market Research**](https://github.com/FuelMyAgent/job-market-research) | Search jobs on 13 boards, see what a company is hiring for on Greenhouse and Ashby, benchmark pay, send job digests | 17 |
| [**Travel Fare Finder**](https://github.com/FuelMyAgent/travel-fare-finder) | Compare train, bus and flight fares, find the cheapest day, plan trips with stays, restaurants, events and EV charging. Never books | 20 |
| [**Vehicle & Equipment Market**](https://github.com/FuelMyAgent/vehicle-equipment-market) | Search used cars in the US, Europe, New Zealand and the Gulf, check a fair price, follow Cars & Bids, Bring a Trailer and Copart auctions, price heavy equipment. Never bids or buys | 18 |
| [**Resale & Classifieds**](https://github.com/FuelMyAgent/resale-classifieds) | Search second-hand listings in eight countries, compare used phone prices, check resale and collectibles prices. Never buys, bids or contacts sellers | 14 |

## Works in your agent

<p>
  <code>Claude</code> <sub>chat, Cowork, Claude Code</sub> &nbsp;
  <code>OpenAI Codex</code> &nbsp;
  <code>Gemini CLI</code> &nbsp;
  <code>GitHub Copilot</code> &nbsp;
  <code>Cursor</code> &nbsp;
  <code>Grok</code> &nbsp;
  <code>Hermes Agent</code> &nbsp;
  <code>OpenCode</code>
</p>

The skills also load in other agents that support them. Each plugin's README has the install steps for every app.

## Get started

**1. Install a plugin.** Every plugin is in one marketplace, [`FuelMyAgent/fuelmyagent`](https://github.com/FuelMyAgent/fuelmyagent). In Claude Code, one command adds it and installs the all-in-one plugin:

```bash
claude plugin install fuelmyagent --marketplace FuelMyAgent/fuelmyagent
```

For a single plugin, use its name instead:

```bash
claude plugin install real-estate-research --marketplace FuelMyAgent/fuelmyagent
```

In the Claude app, [open the marketplace in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=fuelmyagent), press **Sync**, then **Add** on the plugin you want. By hand: open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`. For Codex, Copilot and other agents, see [the marketplace's README](https://github.com/FuelMyAgent/fuelmyagent#install).

**2. Connect Apify.** Connect the plugin's server (`/mcp` in Claude Code) and sign in to Apify in the browser window that opens. Free Apify accounts include monthly usage credit, so you can try a plugin without adding a card.

**3. Ask.** *"3-bedroom houses for sale in Austin, TX under USD 500,000."* The agent picks the source, runs it and shows one table.

## How we build

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Free and open source</b><br>
      Every plugin is MIT-licensed. A single plugin's <code>.mcp.json</code> lists exactly which Apify Actors it can call. The all-in-one plugin's connection has no such list: it can start any Actor on Apify, and its skills tell your AI to run only our own Actors.
    </td>
    <td width="50%" valign="top">
      <b>Pay per result</b><br>
      Apify bills each result and, for most sources, a start fee per run, on your own account at the Actor's published prices. No subscription to us.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Costs before runs</b><br>
      The agent shows the estimated cost and asks for your yes before bigger jobs.
    </td>
    <td width="50%" valign="top">
      <b>Find and compare only</b><br>
      The plugins research. They never book, bid, buy or apply on your behalf.
    </td>
  </tr>
</table>

## Stay in touch

- **Website:** [fuelmyagent.com](https://fuelmyagent.com), with plugin pages, the scrapers behind them and the blog
- **YouTube:** [@FuelMyAgent](https://www.youtube.com/@FuelMyAgent)
- **Help:** open an issue in the plugin's repository, see [fuelmyagent.com/support](https://fuelmyagent.com/support), or email [info@fuelmyagent.com](mailto:info@fuelmyagent.com)

<br>

<p align="center">
  <sub>FuelMyAgent is an independent publisher. Claude, Codex, Gemini, Copilot, Cursor, Grok and Apify are trademarks of their respective owners.</sub>
</p>
