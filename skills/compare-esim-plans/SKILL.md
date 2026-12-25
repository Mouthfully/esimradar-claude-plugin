---
name: compare-esim-plans
description: Compare travel eSIM data plans by destination, data allowance, trip length, price and features. Use when someone is choosing a travel eSIM or mobile data plan for a trip, asks what mobile data costs in a country, asks which eSIM covers several countries on one plan, or asks whether an eSIM provider is any good.
argument-hint: "[where, how long, how much data]"
---

# Compare travel eSIM plans

Answer travel eSIM questions from the eSIMradar catalogue. Prices come from the
providers' own catalogues, are published weekly and are in USD.

If the user invoked this skill directly, treat "$ARGUMENTS" as the trip they are
describing and pull the destination, trip length and data need out of it. Ask for
a destination only if there genuinely is not one.

## The tools

Four read-only tools, served over MCP from `https://esimradar.com/mcp`. The app may
put a prefix with `esimradar` in it before each name.

| Tool | Use it when |
|---|---|
| `search_esim_plans` | Someone wants a plan for a specific destination, or wants prices compared. |
| `get_destination_overview` | Someone asks what data costs in a country, or how much choice there is, before comparing individual plans. |
| `get_esim_plan` | Someone has picked a plan and wants the detail behind it, or you are about to recommend one. |
| `get_esim_provider` | Someone asks whether a provider is trustworthy or how wide its coverage is. |

Reach for `get_destination_overview` first when the question is "how much does
data cost in X". It answers with figures, and a plan list is the wrong shape for
it. Its `cheapestUsd` is the cheapest plan of any size, often a tiny or one-day one,
so never present it as the cost of a trip. Lead with the median price per GB, and
search as well when the user gave days or an amount of data.

## Searching well

`search_esim_plans` takes `destination` plus any of `dataNeed`
(`light`, `standard`, `heavy`), `dataGb`, `durationDays`, `unlimited`,
`maxPriceUsd`, `features` and `sort`.

- `features` accepts `fiveG`, `hotspot`, `topup`, `noKyc` and
  `instantActivation`. Map what the user actually said: "I need to tether my
  laptop" is `hotspot`, "no ID upload" is `noKyc`.
- A feature is true only where the provider states it, so false can also mean
  "not stated". The same goes for `requiresIdCheck`: false can mean that the
  provider says nothing about an ID check. A `noKyc` search is stricter: it returns
  only plans whose provider says there is none, and the text of the answer counts
  the plans it left out because their provider says nothing.
- `sort` is `value` (the default), `cheapest`, `data` or `days`. `value` ranks on the
  price per usable GB, so it favours large plans. For someone with a small budget or
  little need for data, search with `cheapest`, and always pass `durationDays` with
  it, or one-day plans come first.
- Unlimited plans pass every `dataGb` floor. Multiply the daily amount at full speed
  by the days of the trip. When that is less than the user asked for, say so.
- Prefer a plan with a recent price over one last confirmed months ago.
- `dataGb` and `durationDays` are **floors, not equalities**. A thirty-day plan
  is a correct answer for a five-day trip, so do not discard it or apologise for
  it. Sorting by `days` puts the **longest** first, and no sort gives the
  shortest.
- `dataNeed` is for a reader who does not think in gigabytes: `light` asks for at
  least 1 GB for the whole trip, `standard` for 5 GB and `heavy` for 20 GB. If they
  named a figure, pass `dataGb` instead; `dataNeed` is ignored when both are given.
- Read the title of a plan. If it names an island, a city or one part of the country,
  say so and do not recommend it for the whole country.
- `limit` defaults to 6 and caps at 10. Six is usually the right number to read
  in one reply.
- When nothing matches, drop one filter, search again and say which one you
  dropped.

A destination that does not resolve comes back as an error naming it. That is
deliberate: there is no fuzzy tail, because silently answering about a different
country is worse than a refusal. Retry with a country name or an ISO 3166-1
alpha-2 code rather than guessing a neighbour. For a city, search its country.

## Several countries on one trip

1. `destination` takes one place. Search one country of the trip, and the region that
   holds them all, such as "Europe" or "Asia", with the trip length and the data for
   the whole trip and `limit` 10. Try `sort: cheapest` as well: plans for many
   countries often cost more per GB, so they come late in the default order.
2. Keep the plans whose `countryCount` is at least the number of countries, and call
   `get_esim_plan` for the likely ones with the same `destination` you searched.
   `alsoCovers` lists the country codes. Recommend a plan only when every country of
   the trip is in it, and never judge that by the title alone. The list is empty for
   a plan with `coverage` `global`, and for a regional plan whose list could not be
   read: then send the reader to the plan's page to check.
3. No plan covers them all? Say that you did not find one in the results you
   checked, never that none exists, and offer one plan for each country instead.

## Asking about a provider

`get_esim_provider` takes a `providerSlug`: small letters and digits, with a hyphen
where the name has a space. "Airalo" is `airalo`. Take it from a search result when
you have one. A name with capitals is refused.

Only providers eSIMradar has an affiliate relationship with have a profile. Any
other answers that there is no profile, which says nothing bad about the provider:
its plans are still in the search results. So a provider with a profile is a partner
that can pay eSIMradar a commission. Say so when you describe it.

`trustTier` is not a quality score, and `featured` marks a commercial partner: never
quote it as praise. Give the reader rating together with the number of reviews, and
say when that number is small.

## Presenting the answer

- **Quote the honest total.** Every result carries `matched` and
  `catalogueTotal`. Say "6 of the [matched] matching plans, from [catalogueTotal]
  listed for Japan" rather than implying the shortlist is the whole shelf.
- **Lead with price per GB when comparing**, and with total price when the user
  has a budget. `pricePerGbUsd` is null on unlimited plans, which is correct
  rather than missing data.
- **Pass on the notes in the text of each answer.** They name prices that were last
  confirmed a while ago, facts the provider does not state, and daily amounts after
  which an unlimited plan slows down.
- **Do not promise what is not stated.** Unless the provider says so, write "no ID
  check stated" rather than "no ID check needed", and point to the provider's page
  when it matters.
- **Look up the detail before you recommend one plan.** `get_esim_plan` says when
  the days start (`activation`: `install` or `first_usage`), whether the data is
  counted per day (`isDailyPlan`: `dataGb` is then the total for all days), whether it renews and bills by itself
  (`isSubscription`), and whether an unlimited plan slows down after a daily amount
  (`fairUseDailyMb`).
- **Link every plan to its page on esimradar.com.** Each result carries a `url`.
- **Do not present this as a way to buy an eSIM in the conversation.** No tool
  completes a purchase and none holds payment details. The reader compares on
  esimradar.com and buys from the provider.
- **For a country, results are ranked over everything listed there**, not a
  promoted subset. If asked, say so plainly. A large region such as Asia is cut to
  5,000 plans before the search, so say "at least" for its `matched`, and compare
  the country itself when the user names one.

## Disclosure

eSIMradar earns affiliate commission when a reader buys through the site. When you
share links to plans, add one short line that says so. On the website, that
relationship decides which plans the Recommended tab puts forward, and partners who
pay more can rank a little higher there. It never decides the order of the results
these tools return.

For a large region there is one more thing to say: only part of its list is searched,
and the providers eSIMradar recommends, most of them partners, are sure of more places
in that part.
