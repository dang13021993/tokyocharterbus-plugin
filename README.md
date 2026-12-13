# Tokyo Charter Bus

Chartered group transport with a driver in and from Tokyo: charter coaches, minibuses and, where published, private cars. Use it to compare vehicles, see the areas served, understand the fare structure and get a pre-filled quote form on [tokyocharterbus.com](https://tokyocharterbus.com).

This package contains configuration only. It connects your assistant to the public MCP server at `https://tokyocharterbus.com/mcp` (Streamable HTTP, no sign-in, no API key). The server exposes 5 tools:

| Tool | What it does |
|---|---|
| `list_charter_bus_options` | Bus and coach types, the 7-seat private car with driver and add-on cars: seats, luggage, verification status, fixed package prices, and an optional vehicle recommendation for a passenger and suitcase count. |
| `get_service_areas_and_routes` | Areas served from Tokyo with typical facts, approximate distance and drive time, and the page for each. |
| `estimate_charter_bus_price` | Fare structure under Japan's time + distance fare system; a yen reference estimate only when the rate table is verified and all inputs are present, otherwise status 'quote_required'. Never a confirmed price. |
| `prepare_quote_request` | The website quote form link, pre-filled with trip details (no personal data). Does not send anything: the user reviews, adds contact details, accepts the privacy policy and submits the form. |
| `get_quote_support_link` | The official contact page for questions about an existing quote. Accepts no input and reads no quote. |

All five tools are read-only. The server never sends a quote request, reads an existing quote or reserves a vehicle; a quote request is never a booking.

## Install

| Client | Command |
|---|---|
| Claude Code | `/plugin marketplace add dang13021993/tokyocharterbus-plugin` then `/plugin install tokyocharterbus@tokyocharterbus` |
| Gemini CLI | `gemini extensions install https://github.com/dang13021993/tokyocharterbus-plugin` |
| Qwen Code | `qwen extensions install dang13021993/tokyocharterbus-plugin` |
| Kimi Code | `/plugins install https://github.com/dang13021993/tokyocharterbus-plugin` |
| DeepSeek Harness | `dsh plugin --profile <profile> add github:dang13021993/tokyocharterbus-plugin` |
| Any MCP client | Streamable HTTP URL `https://tokyocharterbus.com/mcp` |

## Example prompts

- "We are 30 people with 30 suitcases arriving at Narita. Which bus fits us?"
- "How much is a day trip from Tokyo to Mt. Fuji by charter bus?"
- "Prepare a quote form for a coach from Haneda to Hakone on 3 April."

## Privacy and contact

Privacy policy: https://tokyocharterbus.com/en/privacy/


helo@tokyocharterbus.com · https://tokyocharterbus.com · License: MIT.
