---
name: check-esim-before-buying
description: Check one specific travel eSIM plan before paying, and name the catches. Use when someone has a plan in mind and asks whether it fits their trip, what the catch is, or whether its unlimited data is really unlimited. For a question about a provider alone, use compare-esim-plans.
---

# Check an eSIM before buying

Give a short verdict on one plan: does it fit the trip, what are the catches, and what
does the provider not say.

## Get the facts

1. For a plan found earlier in this conversation, call `get_esim_plan` with its `planId`
   and the destination.
2. For a plan the user names, call `search_esim_plans` with the destination, `limit` 10,
   the plan's own days and data, and `maxPriceUsd` just above its price if you know it. The
   tool cannot search by provider or plan name. If the plan is there, call `get_esim_plan`
   with its `planId`. If not, say that it was not among the results, which does not mean
   that eSIMradar does not list it, and check only what the user pasted.
3. Call `get_esim_provider` for the company.
4. Need the days, the places and the use? Take them from the conversation, or ask once.

Never fill a gap from memory. A fact that is not stated is not a "no": in the
fields, `false` can also mean "not stated". The text of the answer lists what is not
stated, so go by that.

## What to check

| Question | What to look at |
|---|---|
| Long enough? | Days of the plan against days of the trip. 365 can also stand for no end date: the text of the answer says so, and then say "no end date" |
| Works everywhere? | For several countries, `alsoCovers`. That list can be cut short, and is empty for global plans. When it is shorter than `countryCount`, a missing country is unknown. When `countryCount` is 1, the plan works only in the country it was found under |
| Enough data? | The total, or the amount per day. With a daily amount, tell the user to ask whether unused data carries over |
| Really unlimited? | The daily amount at full speed (`fairUseDailyMb`). When it is null, read the text of the answer: the name of the plan may give a daily amount. If no limit is stated, that is not a promise that there is none |
| When do the days start? | On first use: install at home, then leave the line off until landing, because a plan that covers the home country can start there. On installation: install after landing, on wifi. On purchase: buy on the day of travel. Not stated: ask the provider before installing |
| Buying early? | "Start within" in the text of the answer is how many days after buying the plan can still be started. After that it can expire or start by itself. Not stated: ask the provider, or buy shortly before the trip |
| Laptop on the hotspot? | Whether it is allowed, and any limit |
| Calls and texts? | Many travel eSIMs are data only |
| ID needed? | Some plans ask for a passport or other ID before they work |
| Does it renew? | A subscription goes on until it is cancelled |
| If it goes wrong? | Refunds and support, where known |

The phone matters too. Ask the user to dial `*#06#`: an EID number means that it takes
an eSIM. No EID is not yet a no: look for "Add eSIM" in the SIM settings. The phone must
also be free of a carrier lock. On an iPhone, Settings, General, About, Carrier Lock should
say "No SIM restrictions". For other phones, the carrier that sold it knows.

## How to answer

- Start with the verdict in one sentence: fits, fits with a catch, or does not fit.
- Then only what matters for this trip: up to three good points and up to three catches.
- Then one line with what is not stated, and where to ask: the provider.
- Give the price and the link to the plan's page on esimradar.com. An old price comes
  with its date, so pass that on.
- If it does not fit, offer to search with `plan_esim_trip`. Do not push another plan if it
  does.
- Few reviews? Say how many there are. `trustTier` is not a score of quality.
- Do not call a company a scam or safe. Say what is known and what is not.

When you recommend or link a plan, add one line: eSIMradar may earn a commission when
someone buys through its site, and that plays no part in which plans are returned or in
their order.
