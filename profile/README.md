<p align="center">
  <a href="https://fuelmyagent.com">
    <img src="assets/banner.png" width="100%" alt="FuelMyAgent: real web data for your AI agent. Free, MIT-licensed plugins for Claude, Codex, Gemini CLI, Copilot, Cursor and more.">
  </a>
</p>

<p align="center">
  <a href="https://fuelmyagent.com"><img alt="Website: fuelmyagent.com" src="https://img.shields.io/badge/Website-fuelmyagent.com-F26A21?style=flat-square&labelColor=1A1815"></a>
  <a href="https://www.youtube.com/@FuelMyAgent"><img alt="YouTube: @FuelMyAgent" src="https://img.shields.io/badge/YouTube-%40FuelMyAgent-F26A21?style=flat-square&logo=youtube&logoColor=white&labelColor=1A1815"></a>
  <a href="https://apify.com/muhammadafzal"><img alt="Actors on Apify Store" src="https://img.shields.io/badge/Apify%20Store-Actors-F26A21?style=flat-square&labelColor=1A1815"></a>
  <a href="mailto:info@fuelmyagent.com"><img alt="Email: info@fuelmyagent.com" src="https://img.shields.io/badge/Email-info%40fuelmyagent.com-F26A21?style=flat-square&labelColor=1A1815"></a>
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-F26A21?style=flat-square&labelColor=1A1815">
</p>

<h3 align="center">Ask in plain words. Your agent fetches the data and hands back one clean table.</h3>

<p align="center">
  FuelMyAgent builds free, open-source plugins that give AI agents real web data: property listings, license checks,<br>
  job postings, travel fares, used-car prices, leads, competitor ads and more. Each plugin knows which sources to use,<br>
  runs them as Apify Actors on your own Apify account, and you pay only for the results that come back.
</p>

<br>

## Plugins

| Plugin | Ask your agent to | Actors |
| :-- | :-- | :-: |
| [**Real Estate Research**](https://github.com/FuelMyAgent/real-estate-research) | Find homes for sale and to rent in 11 countries, check sold prices and comps, pull property records, find agents, get US neighborhood reports | 26 |
| [**Business Verification**](https://github.com/FuelMyAgent/business-verification) | Check contractor and professional licenses, company registry records and filings, UK sanctions, and build vendor due-diligence reports from public records | 37 |
| [**Job Market Research**](https://github.com/FuelMyAgent/job-market-research) | Search jobs on 13 boards, see what a company is hiring for on Greenhouse and Ashby, benchmark pay, send job digests | 17 |
| [**Travel Fare Finder**](https://github.com/FuelMyAgent/travel-fare-finder) | Compare train, bus and flight fares, find the cheapest day, plan trips with stays, restaurants, events and EV charging. Never books | 20 |
| [**Vehicle & Equipment Market**](https://github.com/FuelMyAgent/vehicle-equipment-market) | Search used cars in the US, Europe, New Zealand and the Gulf, check a fair price, follow Cars & Bids, Bring a Trailer and Copart auctions, price heavy equipment. Never bids or buys | 18 |

**Also on [fuelmyagent.com](https://fuelmyagent.com/plugins):**
[Package Tracker](https://fuelmyagent.com/plugins/trackbuddy-parcel-tracker) ·
[Local Business Leads](https://fuelmyagent.com/plugins/local-business-leads) ·
[Social Media & Ad Research](https://fuelmyagent.com/plugins/social-media-ad-research) ·
[E-commerce Product Research](https://fuelmyagent.com/plugins/ecommerce-product-research) ·
[AI Visibility & GEO Audit](https://fuelmyagent.com/plugins/ai-visibility-geo-audit)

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

**1. Install a plugin.** In Claude Code, add its marketplace and install it:

```bash
claude plugin marketplace add FuelMyAgent/real-estate-research
claude plugin install real-estate-research@fuelmyagent-real-estate
```

**2. Connect Apify.** Connect the plugin's server (`/mcp` in Claude Code) and sign in to Apify in the browser window that opens. Free Apify accounts include monthly usage credit, so you can try a plugin without adding a card.

**3. Ask.** *"3-bedroom houses for sale in Austin, TX under USD 500,000."* The agent picks the source, runs it and shows one table.

## How we build

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Free and open source</b><br>
      Every plugin is MIT-licensed, and its <code>.mcp.json</code> lists exactly which Apify Actors it can call.
    </td>
    <td width="50%" valign="top">
      <b>Pay per result</b><br>
      Apify bills each result on your own account at the Actor's published price. No subscription to us.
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
