---
name: compare-esim-plans
description: Compare travel eSIM data plans by destination, trip length, data, price and features. Use when someone is choosing a travel eSIM or mobile data plan for a trip, asks what mobile data costs in a country, wants one eSIM for several countries, or asks about an eSIM provider, such as its refunds, support or voucher code.
argument-hint: "[where, how long, how much data]"
---

# Compare travel eSIM plans

Answer travel eSIM questions from the eSIMradar catalogue. Prices come from the
providers' own catalogues, are published weekly and are in USD.

If the user invoked this skill directly, treat "$ARGUMENTS" as the trip they are
describing and pull the destination, trip length and data need out of it. Ask for
a destination only if the user has given none.

## The tools

Six read-only tools, served over MCP from `https://esimradar.com/mcp`. The app may
put a prefix with `esimradar` in it before each name.

| Tool | Use it when |
|---|---|
| `plan_esim_trip` | The user said how long they travel. The usual first choice. |
| `search_esim_plans` | They want a list, a budget limit or unlimited only, or gave no trip length. |
| `get_destination_overview` | They ask what data costs in a place, or how much choice there is. |
| `get_esim_plan` | They picked a plan, or you are about to recommend one. |
| `get_esim_provider` | They ask about a company: reviews, refunds, support, a new phone, ways to pay. |
| `get_esim_voucher_codes` | They ask for a voucher, promo or discount code. Never otherwise. |

## Planning a trip

`plan_esim_trip` takes `destinations` (one to four), `days`, and `dataGb` or
`dataNeed`: `light` is at least 1 GB for the whole trip, `standard` 5 GB, `heavy` 20 GB.
It also takes the `features` listed under the next heading.

- It returns up to three plans: the lowest price with enough data, more data for up to
  50% more, and the cheapest unlimited plan with no daily limit stated. Each has a
  `reason`. Give it, so the user can see why the plan is there.
- Name every country of the trip. Each plan returned then works in all of them. A
  region cannot be combined with another place: name its countries instead.
- "Somewhere in Europe" is one region on its own. Its plans may leave countries out, so
  say so, and check `alsoCovers` in `get_esim_plan` once the countries are known.
- Five countries or more: ask for the four longest stays, then check the others in
  `alsoCovers`. That list can be cut short, and is empty for global plans or when it could
  not be read. When it is shorter than the plan's `countryCount`, a missing country is
  unknown, not "not covered": send the user to the plan's page.
- `tripDataGb` is what the plan gives at full speed over the trip. Null means that the
  provider states no daily limit, which is not a promise that there is none.
- When the user gave no amount of data, the answer assumes one. Say which, and offer to
  search again with another.
- It has no budget filter. For one country, use `search_esim_plans` with
  `maxPriceUsd`. For several, compare the prices of the picks with the budget.
- No plan at all? Ask again for each country on its own, or with less data or fewer
  features, and say what you changed.

## Searching for a list

`search_esim_plans` takes one `destination` plus any of `dataNeed`, `dataGb`,
`durationDays`, `unlimited`, `maxPriceUsd`, `features`, `sort` and `limit`.

- `features` accepts `fiveG`, `hotspot`, `topup`, `noKyc`, `instantActivation`,
  `calls` and `texts`. "I need to tether my laptop" is `hotspot`, "no ID upload" is
  `noKyc`.
- A feature search returns only plans whose provider states the feature. The text of
  the answer counts the plans it left out because the provider says nothing. In the
  results, `false` can also mean "not stated".
- `sort` is `value` (the default), `cheapest`, `data` or `days`. `value` ranks on the
  price per usable GB, so it favours large plans. For a small budget use `cheapest`,
  and pass `durationDays` with it, or one-day plans come first. No trip length given?
  Ask, or assume one and say which.
- No provider gets more than two of the first six places while others match, so a list
  sorted by price is not strictly in price order.
- `dataGb` and `durationDays` are **floors, not equalities**. A thirty-day plan is a
  correct answer for a five-day trip. Sorting by `days` puts the **longest** first.
- Some plans have no end date, pay as you go credit among them. Their `durationDays`
  reads 365: say "no end date", never a number of days.
- Unlimited plans pass every `dataGb` floor. Multiply the daily amount at full speed
  by the days of the trip. When that is less than the user asked for, say so.
- `limit` defaults to 6 and caps at 10.
- When nothing matches, drop one filter, search again and say which one you dropped.

`get_destination_overview` answers "what does data cost in X" with figures. Its
`cheapestUsd` is the cheapest plan of any size, often a tiny or one-day one, so never
present it as the cost of a trip. Lead with the median price per GB.

A place that does not resolve comes back as an error naming it. Retry with a country
name or an ISO 3166-1 alpha-2 code rather than guessing a neighbour. For a city, use
its country.

## Asking about a provider

`get_esim_provider` takes the name as the user wrote it, a website or a slug, for every
provider eSIMradar lists.

- Give the reader rating together with the number of reviews, and say when that number
  is small.
- What it says about refunds, support, a new phone and payment are the provider's own
  rules, with the day they were checked. For many providers little is known. Say that
  it is not known, never that the provider has no such rule.
- `trustTier` is not a quality score. Do not quote it as praise.
- When the answer holds a voucher code, mention it only if it helps the user.
- An answer can say that a fact could not be read just now. Ask once more before you
  tell the user.
- A provider that is not listed is simply not listed. That says nothing about it.

## Presenting the answer

- **Pass on the notes in the text of each answer.** They name old prices, facts the
  provider does not state, and daily amounts after which an unlimited plan slows down.
- **Do not promise what is not stated.** Write "no ID check stated" rather than "no ID
  check needed", and point to the provider's page when it matters.
- **Look up the detail before you recommend one plan.** `get_esim_plan` says when the
  days start and end, whether the data is counted per day, the hotspot limit, the top
  speed, and whether the plan renews and bills by itself.
- **Read the title of a plan.** If it names an island, a city or one part of the
  country, say so and do not recommend it for the whole country.
- **Say how many plans matched** (`matched`), so the short list is not taken for all
  there is.
- **Lead with the total price** for a trip, and with price per GB when comparing a list.
  `pricePerGbUsd` is null on unlimited plans, which is correct.
- **A voucher code with `hasConditions`** has terms the user must read, on the page in
  `url`.
- **Link every plan to its page on esimradar.com.** Each result carries a `url`.
- **Do not present this as a way to buy an eSIM in the conversation.** The user compares
  on esimradar.com and buys from the provider.

## Disclosure

When you recommend or link a plan, or give a voucher code, add one short line:
eSIMradar may earn a commission when someone buys through its site, and that plays no
part in which plans are returned or in their order.

If asked for more:

- A country is searched in full. For a region such as Asia a part is searched: the best
  plans by rank, the lowest prices and an equal share from every provider.
- The website is different: its Recommended tab shows partners' plans, and commercial
  relationships affect what comes first there. The links lead to that website.
- For partners eSIMradar also reads the provider's website, so `get_esim_provider`
  knows more about them, and links to a page of their own. For other providers the link
  goes to the list of partners, so do not present it as the provider's page.
