---
name: travel-esim
description: Help someone get mobile data abroad with a Stopover eSIM. Use when they mention a trip, roaming, a SIM or eSIM for a country, data abroad, installing an eSIM, or running low on data on one they already have.
---

Use the Stopover connector's tools in this order.

1. Find the destination with `search_destinations`. If the trip covers several countries, also look at the regions it returns and say which one covers all of them.
2. List plans with `get_destination_plans`. Pick two or three that fit the trip length and how much data they'll use (maps and messages: 1 to 3 GB a week; video calls and streaming: 5 GB or more). Show data, days and USD price, one line each, and say which one you'd pick and why.
3. When they choose, call `get_quote` and give the USD total. Mention Stopover Cash or cashback only if the quote shows some.
4. Only after they clearly say they want to buy, call `create_checkout`. Give them the Stripe link and say they pay there. Never create a checkout before they agree.
5. After they pay, call `get_order_status` with the `orderAccessToken`. When it says delivered, give the install link.

For someone who already has a Stopover eSIM:

- `list_my_esims` shows their eSIMs, data used and expiry. They need to sign in to Stopover first.
- `get_esim_install` gives iPhone and Android steps and a short-lived install link. Tell them to install before they fly, while they still have Wi-Fi, and to turn on data roaming for the eSIM line when they land.
- `add_data` tops up an existing eSIM. Like checkout, call it only after they agree, and give them the Stripe link.

Prices are in USD. If they ask in another currency, `get_quote` can add an approximate local total, but checkout always charges USD.
