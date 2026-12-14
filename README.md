# Stopover eSIM

Get mobile data for your trip without leaving the conversation. Ask Claude for an eSIM for where you're going, and it compares current plans, gives you a USD quote, and opens a secure Stripe checkout when you say you want to buy. After you pay, it gives you iPhone and Android install steps. You can also check how much data is left on your eSIMs, top one up, and search cheap one-way flights and long-layover stopovers.

## Install

Add Stopover eSIM from Claude's plugin directory. To use only the connector, add `https://esim.stopover.fans/mcp` as a custom connector.

## Use it

- "I'm going to Japan for 10 days, which eSIM should I get?"
- "Install my eSIM" or "How much data do I have left?"
- "Find a cheap flight from Baku to Da Nang in January with a stopover"

Catalog, quotes, checkout and flight search work without an account. To see your own eSIMs or add data, connect the Stopover connector from the plugin's Connectors tab and sign in with Apple, Google or an email code.

## What it includes

- The Stopover connector at `https://esim.stopover.fans/mcp`
- Two skills: `travel-esim` (pick, buy, install and top up an eSIM) and `cheap-flights`

## Affiliate links

Flight results from `search_flights` include booking links to Kiwi.com and live-price links to Skyscanner. These are affiliate links: Stopover earns a commission when you book through them, at no extra cost to you. Claude says so when it shows the links. eSIM plans, quotes and checkouts are Stopover's own products and carry no affiliate links.

## Data

The plugin runs no code of its own. Claude sends your destination, chosen plan, optional email and flight search details to Stopover's server at esim.stopover.fans. Payments happen on Stripe's hosted page; card details never pass through Claude or Stopover.

- Privacy: https://stopover.fans/privacy
- Terms: https://stopover.fans/terms
- Support: support@stopover.fans
