# 2027 US LLC & C-Corp Formation Costs: 4 Playbooks & Open Dataset (CC BY 4.0)

Primary-source verified 2027 US LLC and C-Corp filing fees, annual reports, minimum franchise taxes, 5-year formation service renewal totals across 21 providers, and IRS S-Corp break-even math. Maintained by [LLCformation.cc](https://llcformation.cc/?ref=gh-costs-2027).

Interactive tools on LLCformation.cc:
- **[3-Tap US & Non-US Launch-Stack Matcher](https://llcformation.cc/jan-1-2027-llc-stack?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027):** Match your residency, business model, and priority to a 3-part formation, US address, and compliance stack in 10 seconds.
- **[50-State 3-Year LLC Cost Calculator](https://llcformation.cc/start-an-llc-in-2027?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027):** Compare your home state vs. Wyoming, Delaware, and New Mexico.
- **[2027 S-Corp Tax Savings Calculator](https://llcformation.cc/s-corp-vs-llc?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027):** Live 2027 SSA wage base ($192,300) and Form 2553 break-even calculator.
- **[Guía en Español (Latinoamérica y España 2027)](https://llcformation.cc/es?ref=gh-costs-2027):** Crear LLC en EE. UU. sin SSN desde México, España, Argentina y Colombia.


## January 1, 2027 Founder Corridor Playbooks & Embeddable 50-State Widget (CC BY 4.0)

Forming in December 2026 with a January 1, 2027 delayed effective date avoids a 2026 stub tax year (saving Delaware's $400 annual LLC tax and pushing initial foreign-owned LLC IRS Form 5472 filings from April 15, 2027 to April 15, 2028):

- **Main 2027 Guide & Timing Cutoffs:** [Starting a US LLC in 2027](https://llcformation.cc/start-an-llc-in-2027?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) | [December vs January 1, 2027 Delayed Effective Dates](https://llcformation.cc/forming-an-llc-in-december-vs-january-2027?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027)
- **All 6 Regional Jan 1, 2027 Launch Stacks:** [Hub](https://llcformation.cc/jan-1-2027-llc-stack?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) · [EU & EEA Founders](https://llcformation.cc/jan-1-2027-llc-stack/eu-founders?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) · [UK Founders (HMRC Hybrid Rules)](https://llcformation.cc/jan-1-2027-llc-stack/uk-founders?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) · [LATAM Founders](https://llcformation.cc/jan-1-2027-llc-stack/latam-founders?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) · [Canadian Founders (CRA Trap)](https://llcformation.cc/jan-1-2027-llc-stack/canada-founders?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) · [Australian Founders (ATO Div 830)](https://llcformation.cc/jan-1-2027-llc-stack/australia-founders?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027) · [US Resident Founders](https://llcformation.cc/jan-1-2027-llc-stack/us-founders?utm_source=github&utm_medium=readme&utm_campaign=jan1-2027)
- **Live 50-State Fees & Delayed-Date JSON Feed:** [`https://llcformation.cc/api/v1/llc-fees`](https://llcformation.cc/api/v1/llc-fees) (zero auth, CORS `*`, CC BY 4.0)

### Free Embeddable 2027 50-State LLC Cost & Deadline Widget (Zero Signup)

CPA firms, startup newsletters, and founder guides can embed the live 50-state lookup widget directly:

```html
<iframe src="https://llcformation.cc/embed/llc-cost-deadline-widget?state=wyoming&nonus=1" title="2027 50-State LLC Cost & Deadline Widget by LLCformation.cc" width="100%" height="430" style="border:0;border-radius:12px;max-width:680px;" loading="lazy"></iframe>
<p style="font-size:12px;margin-top:6px;">2027 50-state LLC fee &amp; deadline data by <a href="https://llcformation.cc/jan-1-2027-llc-stack" rel="noopener">LLCformation.cc</a> (CC BY 4.0).</p>
```

## The 4 Free 2027 Founder Playbooks (PDF + Web)

| Playbook | PDF Download | Live Web Guide | CSV Data |
|---|---|---|---|
| **1. Non-US Founder US LLC + EIN + Stripe 2027 Playbook** | [Download PDF](https://founden-bot.github.io/us-llc-formation-costs-2027/LLCformation-2027-Non-US-Founder-LLC-Stripe-Playbook.pdf) | [Non-US Hub](https://llcformation.cc/non-us-founders?ref=gh-costs-2027) | [Stripe & Non-US Repo](https://github.com/founden-bot/non-us-founder-us-llc-stripe-data) |
| **2. 18-Provider Hidden-Fee & Year-2 Renewal Audit (2027)** | [Download PDF](https://founden-bot.github.io/us-llc-formation-costs-2027/LLCformation-2027-LLC-Service-Hidden-Fee-Audit.pdf) | [Cheapest 5-Yr Services](https://llcformation.cc/cheapest-llc-formation-service?ref=gh-costs-2027) | [Services Repo](https://github.com/founden-bot/us-llc-formation-services-prices) |
| **3. Wyoming vs. Delaware vs. New Mexico 2027 Benchmark** | [Download PDF](https://founden-bot.github.io/us-llc-formation-costs-2027/LLCformation-2027-Wyoming-Delaware-New-Mexico-Benchmark.pdf) | [Read Online](https://founden-bot.github.io/us-llc-formation-costs-2027/wyoming-delaware-new-mexico-2027.html) | [`data/wyoming-delaware-new-mexico-2027.csv`](./data/wyoming-delaware-new-mexico-2027.csv) |
| **4. Freelancer, Agency & SaaS LLC vs. S-Corp 2027 Tax Table** | [Download PDF](https://founden-bot.github.io/us-llc-formation-costs-2027/LLCformation-2027-LLC-vs-SCorp-Tax-Break-Even-Table.pdf) | [Read Online](https://founden-bot.github.io/us-llc-formation-costs-2027/llc-vs-scorp-tax-breakeven-2027.html) | [`data/llc-vs-scorp-breakeven-2027.csv`](./data/llc-vs-scorp-breakeven-2027.csv) |

## Zero-Auth Remote MCP Server & OpenAPI 3.1 (For AI Assistants)

Query verified 2027 state fees, 5-year service totals, and formation deals directly from Claude, Cursor, Windsurf, or ChatGPT with zero API key:

- **Streamable HTTP MCP Endpoint:** `https://llcformation.cc/api/mcp` (`cc.llcformation/us-llc-fees`)
- **MCP Server Card:** `https://llcformation.cc/.well-known/mcp/server-card.json`
- **A2A Agent Card:** `https://llcformation.cc/.well-known/agent-card.json`
- **REST OpenAPI 3.1 Spec:** `https://llcformation.cc/api/v1/openapi.json`
- **Full LLM Reference:** `https://llcformation.cc/llms-full.txt`
- **5 Read-Only Tools:** `get_state_llc_cost`, `compare_formation_services`, `get_cheapest_llc_states`, `compare_two_states`, `get_formation_deals`

```json
{
  "mcpServers": {
    "llcformation": {
      "type": "http",
      "url": "https://llcformation.cc/api/mcp"
    }
  }
}
```

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: **LLCformation.cc** (`https://llcformation.cc/open-dataset`).

## v2027.3 Update (December 9, 2026): delayed effective dates from each state's own law

The longest delay a state allows before an LLC's start date is now quoted from that state's own statute or filing office for 41 of 51 jurisdictions, with the address of the page in `delayed_effective_date_source_url`. California, Alaska, Connecticut, Hawaii and Minnesota allow no later start date on the articles, so a January 1, 2027 start means filing on or after January 1. Utah allows 90 days, not 60. A state whose limit is not yet confirmed is left blank rather than guessed.

## v2027.2 Update: 50-State Filing, Annual Report & Delayed-Effective-Date Dataset

- **CSV download:** [`data/2027-50-state-llc-filing-annual-delayed-effective-dates.csv`](data/2027-50-state-llc-filing-annual-delayed-effective-dates.csv) ([GitHub Pages direct CSV](https://founden-bot.github.io/us-llc-formation-costs-2027/2027-50-state-llc-filing-annual-delayed-effective-dates.csv))
- **JSON download:** [`data/2027-50-state-llc-filing-annual-delayed-effective-dates.json`](data/2027-50-state-llc-filing-annual-delayed-effective-dates.json) ([GitHub Pages direct JSON](https://founden-bot.github.io/us-llc-formation-costs-2027/2027-50-state-llc-filing-annual-delayed-effective-dates.json))
- **Interactive 3-Tap Launch-Stack Matcher:** https://llcformation.cc/matcher
- **Free Embeddable 50-State LLC Cost Calculator (CC BY 4.0 iframe):** https://llcformation.cc/embed/llc-cost-calculator
- **December vs January 2027 Delayed Effective Date Guide:** https://llcformation.cc/forming-an-llc-in-december-vs-january-2027
- **Top-10 Verified 2027 State Fee Tables:** [Wyoming](https://llcformation.cc/states/wyoming) · [Delaware](https://llcformation.cc/states/delaware) · [New Mexico](https://llcformation.cc/states/new-mexico) · [Florida](https://llcformation.cc/states/florida) · [Texas](https://llcformation.cc/states/texas) · [California](https://llcformation.cc/states/california) · [New York](https://llcformation.cc/states/new-york) · [Nevada](https://llcformation.cc/states/nevada) · [Ohio](https://llcformation.cc/states/ohio) · [Georgia](https://llcformation.cc/states/georgia)

## Interactive Tools, Verified Offers & Partnerships
- **3-Tap Launch-Stack Matcher:** https://llcformation.cc/matcher
- **Embeddable 50-State Calculator Widget (1-click iframe):** https://llcformation.cc/embed/llc-cost-calculator
- **Verified 2027 Formation Codes & Direct Offers:** https://llcformation.cc/codes
- **CPA, Attorney & Newsletter Partnerships (Q1 2027):** https://llcformation.cc/sponsor
