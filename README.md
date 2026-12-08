# Epos Now API integration and MCP server: connect Epos Now to ChatGPT, Claude and any AI agent

**Epos Now API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Epos Now account.** Epos Now has no official MCP server and no ChatGPT or Claude app; Zapier sells its own Epos Now MCP, and its API is open through an API device in Back Office (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Epos Now account to any AI agent, so you ask in plain words and the AI helps you put End of Day totals in a sheet, match sales with QuickBooks or Xero, reorder low stock and add products.

## What you can ask

> Pull yesterday's End of Day report for each site and put the totals (sales, cash, card, VAT) in my sheet.

> Compare the Sales Report totals for last month with what is in QuickBooks and list the days that differ.

> List the top 10 and bottom 10 products by sales for each site this month, with units and revenue.

> Start a stock take list for the bar, show which products are under their minimum level and make a reorder list by supplier.

> List the open purchase orders by supplier and show what we bought from each supplier last month.

## What owners and managers of cafes, pubs, restaurants and shops on Epos Now ask their AI to do in Epos Now

From owners and managers of cafes, pubs, restaurants and shops on Epos Now' posts on Reddit, forums, review sites and the Epos Now help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| End of day report for the bookkeeper | "Pull yesterday's End of Day report for each site and put the totals (sales, cash, card, VAT) in my sheet." | Daily |
| Match Epos Now sales with QuickBooks or Xero | "Compare the Sales Report totals for last month with what is in QuickBooks and list the days that differ." | When you ask |
| Best sellers and slow movers per site | "List the top 10 and bottom 10 products by sales for each site this month, with units and revenue." | Monthly |
| Stock take and low stock | "Start a stock take list for the bar, show which products are under their minimum level and make a reorder list by supplier." | Weekly |
| Supplier orders and purchase orders | "List the open purchase orders by supplier and show what we bought from each supplier last month." | When you ask |
| Menu changes: new items, options and prices | "Add three new dishes with prices and the extra options, and set the lunch prices for Monday to Friday. Show the list first." | When you ask |
| Check subscription billing and charges | "List my Epos Now invoices for the last 12 months, any new charge such as a payments fee, and the contract end date." | When you ask |
| Reporting dashboard for the owner | "Set up a dashboard with today's sales, card vs cash and top products, and send me the numbers every Monday." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Epos Now API

Epos Now has a public REST API and webhooks; the merchant registers an API device in Back Office, which uses one device license, and sends its access key and token as Basic auth (checked 26 Nov 2026). Docs: https://developer.eposnowhq.com/Setup/APISetup . Cotlet.dev needs no API key: your AI agent works in your own signed-in Epos Now account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Epos Now tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"eposnow":{"command":"uvx","args":["eposnow-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t eposnow-mcp .
docker run -i --rm -e COTLET_API_KEY eposnow-mcp
```

Tools: `eposnow_guide`, `eposnow_status`, `eposnow_open`, `eposnow_read`, `eposnow_click`, `eposnow_type`, `eposnow_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install eposnow-mcp        # or run it once: uvx eposnow-mcp connect
eposnow-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 eposnow_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 eposnow_agent.py status    # is Epos Now ready in your Cotlet.dev account
python3 eposnow_agent.py guide     # Epos Now screens and sign-in link
python3 eposnow_agent.py read      # open Epos Now, read the page, close the browser
python3 eposnow_agent.py tools     # list Cotlet.dev tools
python3 eposnow_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Epos Now

These are real jobs Epos Now users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Epos Now account.

### End of day and the books

#### Can ChatGPT or Claude pull the Epos Now end of day report for each site and put the totals in my sheet for the bookkeeper?

Yes. Epos Now's Bookkeeping report is made for your accountant, but it is one report at a time. With Cotlet, your agent opens End of Day in your signed-in Back Office for each site and adds sales, cash, card and VAT as one row per site. Nothing is added until you say yes.

Ask your agent: "Pull yesterday's End of Day report for each Epos Now site and put sales, cash, card and VAT in my sheet, one row per site."

As an API endpoint: Yes. Save the End of Day read as an endpoint in Cotlet and call it every morning from n8n, Make, Zapier or a script to fill the sheet.

#### Can AI check my Epos Now sales against QuickBooks or Xero and list the days that differ?

Yes. With Cotlet, your agent reads last month's Sales Report in Epos Now and the matching totals in QuickBooks or Xero, both signed in in your Cloud Browser, then lists each day where the two differ. It only reads, so nothing changes in either system.

Ask your agent: "Compare last month's Epos Now Sales Report totals per day with QuickBooks and list every day where the two totals differ, with both amounts."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it on the first of each month from n8n, Make, Zapier or a script.

### Sales, stock and suppliers

#### Can ChatGPT or Claude show the best sellers and slow movers per site in Epos Now?

Yes. With Cotlet, your agent opens Sales by Product in your signed-in Back Office for each site, then lists the top 10 and bottom 10 products for the month with units and revenue. It only reads, so nothing changes in Epos Now.

Ask your agent: "List the top 10 and bottom 10 Epos Now products by sales for each site this month, with units sold and revenue."

As an API endpoint: Yes. Save the product list as an endpoint in Cotlet that returns JSON per site, and call it monthly from n8n, Make or Zapier.

#### Can ChatGPT or Claude run a stock take list, find low stock in Epos Now and make a reorder list by supplier?

Yes. With Cotlet, your agent opens Stock Take and the stock reports in your signed-in Back Office, lists products under their minimum level and groups the reorder list by supplier. Starting a stock take in Epos Now waits until you say yes.

Ask your agent: "Start a stock take for the bar in Epos Now, list products under their minimum level and make a reorder list grouped by supplier."

As an API endpoint: Yes. Save the low stock list as an endpoint in Cotlet and call it every Monday from n8n, Make, Zapier or a script to get the reorder list by email.

#### Can ChatGPT or Claude list my open purchase orders and what I bought from each supplier in Epos Now?

Yes. With Cotlet, your agent reads the open purchase orders and the Supplier Report in your signed-in Back Office, then gives you one list by supplier with what you bought last month. It only reads, so nothing is ordered or changed.

Ask your agent: "List the open Epos Now purchase orders by supplier and show what we bought from each supplier last month, with totals."

As an API endpoint: Yes. Save the supplier list as an endpoint in Cotlet and call it at each month's end from n8n, Make, Zapier or a script.

### Menu and products

#### Can ChatGPT or Claude add new menu items, options and prices in Epos Now?

Yes. With Cotlet, your agent adds the new dishes with prices and Multiple Choice options in your signed-in Back Office and edits the prices on your list. A lunch price is switched on and off by an automation every day. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Add three new dishes to Epos Now with prices and the extra options, and set lunch prices for Monday to Friday. Show me the list first."

### Account and reporting

#### Can ChatGPT or Claude check my Epos Now subscription billing, invoices and new charges?

Yes. With Cotlet, your agent opens My account and Subscriptions in your signed-in Back Office, lists your invoices for the last 12 months, flags any new charge such as a payments fee and shows the contract end date. It only reads and pays nothing.

Ask your agent: "List my Epos Now invoices for the last 12 months, any new charge such as a payments fee, and the contract end date."

#### Can ChatGPT or Claude set up a reporting dashboard for me in Epos Now and send me the numbers every Monday?

Yes. With Cotlet, your agent sets up the Dashboard in your signed-in Back Office with today's sales, card against cash and top products. An automation reads the numbers every Monday and emails them from your signed-in webmail. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Set up my Epos Now Dashboard with today's sales, card against cash and top products, then give me those numbers."

As an API endpoint: Yes. Save the numbers as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send them to you by email.

## Questions from Epos Now users

**Does Epos Now have an API?**

Yes. Epos Now has a public REST API and webhooks; the merchant registers an API device in Back Office, which uses one device license, and sends its access key and token as Basic auth; the developer docs are at https://developer.eposnowhq.com/Setup/APISetup (checked 26 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Epos Now account.

**How do I connect Epos Now to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Epos Now once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Epos Now API key.

**Is there a way to use Claude with Epos Now?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Epos Now account.

**Is there a Epos Now MCP server?**

Epos Now has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Epos Now account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Epos Now have an official MCP server?**

No (checked 26 Nov 2026). Epos Now has no official MCP server or ChatGPT app. Cotlet.dev works in your Back Office in a cloud browser, on the same screens you use.

**Can AI check my Epos Now sales against QuickBooks?**

Yes. It reads the Sales Report and your accounting totals and lists days that differ. It changes nothing in either system without your OK.

## Find it on

- [Epos Now on Cotlet.dev](https://cotlet.dev/integrations/mcp/eposnow?utm_source=github&utm_medium=readme&utm_campaign=eposnow&utm_content=find)
- [PyPI package eposnow-mcp](https://pypi.org/project/eposnow-mcp/)
- [Odel](https://odel.app/modules/cotlet/eposnow)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/eposnow/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/eposnow?utm_source=github&utm_medium=readme&utm_campaign=eposnow

Start free: https://cotlet.dev/signup?app=eposnow&utm_source=github&utm_medium=readme&utm_campaign=eposnow
