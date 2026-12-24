---
description: Compare travel eSIM data plans by destination, data allowance, trip length, price and features. Use when someone is choosing a travel eSIM or mobile data plan for a trip, asks what mobile data costs in a country, asks which eSIM covers several countries on one plan, or asks whether an eSIM provider is any good.
---

# Compare travel eSIM plans

Answer travel eSIM questions from the eSIMradar catalogue. Prices come from the
providers' own catalogues, are published weekly and are in USD.

If the user invoked this skill directly, treat "$ARGUMENTS" as the trip they are
describing and pull the destination, trip length and data need out of it. Ask for
a destination only if there genuinely is not one.

## The tools

Four read-only tools, served over MCP from `https://esimradar.com/mcp`. Claude
Code puts a prefix with `esimradar` in it before each name.

| Tool | Use it when |
|---|---|
| `search_esim_plans` | Someone wants a plan for a specific destination, or wants prices compared. |
| `get_destination_overview` | Someone asks what data costs in a country, or how much choice there is, before comparing individual plans. |
| `get_esim_plan` | Someone has picked a plan and wants the detail behind it: fair-use throttling, whether the allowance is per day, activation, identity checks, roaming carriers, other countries covered. |
| `get_esim_provider` | Someone asks whether a provider is trustworthy or how wide its coverage is. Only providers we have an affiliate relationship with have a profile; any other answers `not_found`, and its plans are still in `search_esim_plans` results. |

Reach for `get_destination_overview` first when the question is "how much does
data cost in X". It answers with figures, and a plan list is the wrong shape for
it.

## Searching well

`search_esim_plans` takes `destination` plus any of `dataNeed`
(`light`, `standard`, `heavy`), `dataGb`, `durationDays`, `unlimited`,
`maxPriceUsd`, `features` and `sort`.

- `features` accepts `fiveG`, `hotspot`, `topup`, `noKyc` and
  `instantActivation`. Map what the user actually said: "I need to tether my
  laptop" is `hotspot`, "no ID upload" is `noKyc`.
- A feature is true only where the provider states it, so false can also mean
  "not stated". The same goes for `requiresIdCheck`: false, and a `noKyc` match,
  mean that no ID check is stated, not that there is none.
- `sort` is `value` (the default), `cheapest`, `data` or `days`.
- `dataGb` and `durationDays` are **floors, not equalities**. A thirty-day plan
  is a correct answer for a five-day trip, so do not discard it or apologise for
  it. Sorting by `days` puts the **longest** first, and no sort gives the
  shortest.
- `dataNeed` is for a reader who does not think in gigabytes. If they named a
  figure, pass `dataGb` instead; `dataNeed` is ignored when both are given.
- `limit` defaults to 6 and caps at 10. Six is usually the right number to read
  in one reply.

A destination that does not resolve comes back as an error naming it. That is
deliberate: there is no fuzzy tail, because silently answering about a different
country is worse than a refusal. Retry with a country name or an ISO 3166-1
alpha-2 code rather than guessing a neighbour.

## Presenting the answer

- **Quote the honest total.** Every result carries `matched` and
  `catalogueTotal`. Say "6 of 919 matching plans, from 2,730 listed for Japan"
  rather than implying the shortlist is the whole shelf.
- **Lead with price per GB when comparing**, and with total price when the user
  has a budget. `pricePerGbUsd` is null on unlimited plans, which is correct
  rather than missing data.
- **Do not promise what is not stated.** Say "no ID check stated" rather than "no
  ID check needed", and point to the provider's page when it matters.
- **Look up the detail before you recommend one plan.** `get_esim_plan` says when
  the days start (`activation`: `install` or `first_usage`) and whether an
  unlimited plan slows down after a daily amount (`fairUseDailyMb`).
- **Link every plan to its page on esimradar.com.** Each result carries a `url`.
- **Do not present this as a way to buy an eSIM in the conversation.** No tool
  completes a purchase and none holds payment details. The reader compares and
  buys on esimradar.com.
- **For a country, results are ranked over everything listed there**, not a
  promoted subset. If asked, say so plainly. A large region such as Asia is cut to
  5,000 plans before the search, so say "at least" for its `matched`, and compare
  the country itself when the user names one.

## Disclosure

eSIMradar earns affiliate commission when a reader buys through the site. That
relationship decides which plans the website puts forward on one of its tabs, and
gives the providers we recommend more places in the list of a large region. It
never decides the order of the results these tools return. Say this if a user asks how the site makes money or whether
the ranking is paid for.
