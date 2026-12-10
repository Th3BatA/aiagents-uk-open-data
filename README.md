# UK AI prices and AI agent availability: open data from aiagents.org.uk

The data behind the trackers on [AI Agents UK](https://aiagents.org.uk/), an independent UK guide to AI agents. Every row is checked against the vendor's own page, and every row shows the date it was checked.

| File | What it holds | Rows | Checked | Source page |
|---|---|---|---|---|
| `data/uk-ai-prices.csv` / `.json` | UK monthly prices for 33 AI plans (assistants, coding tools, automation, meeting and image tools) plus 24 plans from Chinese providers: price in pounds, the price as published, VAT note, vendor source and date checked | 57 | 8 to 9 December 2026 | [UK AI price tracker](https://aiagents.org.uk/uk-ai-price-tracker/) |
| `data/uk-ai-agent-availability.csv` / `.json` | Which AI agents work in the UK, which are limited and which are not here yet, with the UK catch | 25 | to 3 December 2026 | [AI agents UK availability](https://aiagents.org.uk/ai-agents-uk-availability/) |
| `data/uk-ai-facts.json` | 93 quotable facts, one sentence each, from the two datasets above plus the [UK AI adoption statistics](https://aiagents.org.uk/uk-ai-adoption-statistics/) and [what UK adults use AI for](https://aiagents.org.uk/what-uk-adults-use-ai-for/) pages, each with its source and date | 93 | 9 December 2026 | [UK AI data](https://aiagents.org.uk/open-data/) |
| `data/uk-ai-cheapest-routes.csv` / `.json` | The cheapest paid route to each main assistant in the UK | 6 | 21 November 2026, **out of date**: use the price tracker for current figures | [UK AI price tracker](https://aiagents.org.uk/uk-ai-price-tracker/) |
| `data/local-llm-mac-fit.csv` / `.json` | Which local models fit a Mac with 8 to 128 GB of memory | 40 | 21 November 2026 | Now kept by [Local AI Scout](https://localaiscout.com/can-i-run-it/) |

Last updated: 10 December 2026.

## How the data is made

- **Prices** are read from each vendor's UK pricing page or the UK App Store. Where a vendor publishes pounds, that figure is used as it is. Where it publishes only dollars, the dollar price is kept in `price_as_published` and converted at 77p to the dollar. VAT is recorded as the vendor states it: included, excluded or not stated.
- **Availability** is read from each maker's help pages, country lists and launch notes. "Limited" means it works in the UK with a named restriction.

Prices and availability change often. Check the vendor before you buy. Spotted something out of date? Open an issue or email annie@brands3.xyz.

## Using the data

See [TERMS.md](TERMS.md). In short: quote it, cite it and chart it freely with a link back to the source page; don't republish the whole dataset or sell it. This data is not under an open licence.

Cite as: Vane, A. (2026). UK AI prices and AI agent availability. AI Agents UK. https://aiagents.org.uk/open-data/
