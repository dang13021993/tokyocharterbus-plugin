---
name: tokyocharterbus
description: Use when the user needs a charter coach, minibus or private car with driver in or from Tokyo - which vehicle fits a group, which areas are served, how the fare is calculated, or the link to request a quote on tokyocharterbus.com. Uses the Tokyo Charter Bus MCP tools.
license: MIT
---

Tools from the `tokyocharterbus` MCP server (https://tokyocharterbus.com/mcp):

| The user wants | Tool |
|---|---|
| Which vehicle fits a group and its suitcases, and the fixed package prices | `list_charter_bus_options` |
| Which areas and routes are served | `get_service_areas_and_routes` |
| A reference estimate for a trip | `estimate_charter_bus_price` |
| A new quote: the website form link, pre-filled with the trip details | `prepare_quote_request` |
| Questions about a quote already sent: the official contact page | `get_quote_support_link` |

Rules:
- All five tools are read-only. None of them sends a request, reads an existing quote or reserves a vehicle.
- Quote the fixed package prices from `list_charter_bus_options` exactly. A price from `estimate_charter_bus_price` is an estimate only when the tool returns status 'estimate'; otherwise say a written quote is required. Never present a price as confirmed.
- For a new quote, call `prepare_quote_request` with trip details only (no names, e-mail addresses or phone numbers) and give the user the form link. The user adds their contact details, accepts the privacy policy and submits the form themselves. Never say a request was sent.
- For an existing quote, give the link from `get_quote_support_link`. Do not ask for a quote reference, e-mail address or other private quote details in chat.
- A quote request is never a booking. Staff reply with a written quotation; do not say a vehicle is reserved or available.
- Supported locales: en, ja, zh-CN, zh-TW, ko, th, id, fr, de, es, it.
- Privacy policy: https://tokyocharterbus.com/en/privacy/ · Contact: helo@tokyocharterbus.com.
