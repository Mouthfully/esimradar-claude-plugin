# eSIMradar for Claude

Compare prepaid travel eSIM data plans for almost any country or region, without
leaving your conversation with Claude.

Say where you are going, for how long and what you need data for. You get up to three
plans that last the whole trip, each with the rule that chose it. Or ask for a list,
and filter it by data, days, budget, 5G, hotspot, calls and more. Then ask about one
plan or one provider, and Claude tells you what is known and what the provider does
not say. Claude can also work out how much data you need,
and help you set up an eSIM or fix one that does not connect.

**Payment plays no part in which plans you see or in their order.** That is decided by
price, data, days and what you asked for, over every provider we list. We may earn a
commission when you buy through our site. More on that
[below](#about-esimradar-and-how-it-earns-money).

## What an answer looks like

**You ask:** "I'm in Japan for 10 days and need about 20 GB."

**Claude answers** with up to three plans, here from the catalogue of 25 December 2026:

| Why this one | Plan | Data for the trip | Total price |
|---|---|---|---|
| Lowest price for at least 20 GB | Bzzsim, 2 GB a day, 10 days | 20 GB | $5.39 |
| Most data for up to 50% more | Bzzsim, 3 GB a day, 10 days | 30 GB | $6.89 |
| Lowest price for unlimited data | eSIM Sepeti, 10 days | No daily limit stated | $5.59 |

In Claude Code you read this as text. An app that can show cards may draw it like this:

![A card for Japan, 10 days, at least 20 GB, with three plans side by side: lowest price, more data and unlimited, each with its price and provider](images/trip.png)

**Then you ask about one plan**, and Claude looks up the details: when the days start,
when a day ends, the hotspot limit, the top speed, the networks, calls and texts. What
the provider does not state is named, not guessed:

![A card for one plan with its price, its details in rows, and a line that lists what the provider does not state](images/plan.png)

**Every plan has a link** to its page on esimradar.com, where you can compare it with
the others.

## Try asking

| You want to | Say something like |
|---|---|
| Plan a trip | "10 days in Japan with 20 GB" |
| Use one eSIM in several countries | "Two weeks in France, Italy and Spain on one eSIM" |
| Compare a list | "Show me 5G plans for Portugal under 15 dollars" |
| Use your laptop too | "Which plans for Italy let me share the data with my laptop?" |
| Make phone calls | "I need an eSIM for Turkey that includes calls" |
| Know the price level | "What does mobile data cost in Thailand?" |
| Understand "unlimited" | "Does this unlimited plan slow down after some data?" |
| Check a provider | "What do readers say about Airalo?" |
| Know how much data you need | "How many GB do I need for 10 days in Italy with maps and Instagram?" |
| Check a plan before you pay | "Does this plan fit two weeks in Vietnam, and what is the catch?" |
| Set up or fix an eSIM | "My eSIM has full bars but nothing loads. What now?" |

In Claude Code you can also start a skill yourself, for example:

```
/esimradar:compare-esim-plans 10 days in Portugal, maps and messages, under 15 dollars
```

## Install it in Claude Code

Type these two lines in Claude Code, one after the other:

```
/plugin marketplace add Mouthfully/esimradar-claude-plugin
/plugin install esimradar@esimradar
```

Then ask your first question. To check the connection, type `/mcp`: the list should
show `esimradar` as connected. If it does not, start a new session and look again.

To remove it, type `/plugin` and choose it there.

To try it from a copy of this repository instead, run
`claude --plugin-dir /path/to/esimradar-claude-plugin` from another folder.

## What the plugin runs and connects to

This repository is the whole plugin. It runs nothing on your computer: there are
no scripts, no hooks and nothing to download or build. It has two parts:

- **One remote MCP server**, `https://esimradar.com/mcp`, run by eSIMradar and
  declared in `.mcp.json`. It needs no account, no key and no sign in, and it is the
  only one the plugin connects to.
- **Four skills**, text files that tell Claude when to use the server, what to check and
  how to present the answers:

| Skill | What it helps with |
|---|---|
| `compare-esim-plans` | Finding and comparing plans, and asking about a provider. |
| `estimate-trip-data` | Working out how many GB a trip needs, with the sum shown, then finding plans of that size. |
| `check-esim-before-buying` | Checking one plan: does it fit the trip, what are the catches, and what is not stated. |
| `set-up-travel-esim` | Installing an eSIM on iPhone, Pixel or Galaxy, switching it on after landing, and fixing one that does not connect. |

The steps and the data figures in these skills come mostly from the guides on
[esimradar.com](https://esimradar.com/blog). Menus and apps change, so take them as a guide.

An app that can show cards may draw a trip, a list, a plan or a provider as one. The
card comes from the same server and loads provider logos and flags from esimradar.com.

The server has six tools. All of them only read, and none of them can change
anything.

| Tool | What it answers |
|---|---|
| `plan_esim_trip` | Up to three plans that last a whole trip: the lowest price with enough data, more data for a little more, and unlimited. For one to four countries, with one eSIM that works in all of them. |
| `search_esim_plans` | A ranked short list for a country or region: data, days, total price in USD and price per gigabyte. Filters: data, days, budget, unlimited, 5G, hotspot, top-up, no ID check, instant activation, calls and texts. |
| `get_esim_plan` | Everything known about one plan, and what its provider does not state. |
| `get_destination_overview` | What data costs in a country or region: number of plans and providers, lowest price, median price per gigabyte, and whether unlimited plans exist. |
| `get_esim_provider` | One provider: countries, number of plans, reader reviews, and what is known about refunds, support, moving to a new phone and ways to pay, with its voucher code if it gave us one. Works for every provider we list. |
| `get_esim_voucher_codes` | The codes that providers gave us, for one provider or for all. For when you ask for a code. |

## What is sent, and what is not

Claude sends the server the question it needs answered: one or more destinations, and
what fits, such as days, data or a budget. For one plan or one provider it
sends the plan's id or the provider's name. No tool has a field for your name, your
account, your device or your own location, and your conversation is not sent.

The tools store nothing. Our web host keeps ordinary request logs, as it does for
any website. In Claude Code the request comes from your own computer, so that log
holds your IP address. The [privacy policy](https://esimradar.com/privacy) has a
section about questions that come from assistants.

## How to read the results

- **Prices are in USD and published weekly**, from the providers' own catalogues. An
  older price comes with the day it was last confirmed. Check the final price on the
  provider's page before you buy.
- **For a country, every plan we list there is searched.** In a list, one provider
  cannot fill the first places while others have matching plans. A trip leaves out plans
  that renew by themselves, and old prices while there are current ones.
- **For a region such as Asia, a part is searched:** the best plans by rank, the
  lowest prices and an equal share from every provider. A list or a trip says how many.
  When you know the countries, name them.
- **"Unlimited" often slows down.** Many unlimited plans are fast up to an amount per
  day and slower after that. Claude tells you the amount where the provider states it.
- **Data and days are minimums.** A plan for thirty days is a correct answer for a
  trip of five.
- **"Not stated" is not a no.** It means that we do not know. Check the provider's page
  when that fact decides your purchase.
- **A provider's rules carry the day they were checked.** They are its own rules and
  can change. For our partners, the providers that pay us a commission, we also
  read their websites, so more is known about them.

## About eSIMradar, and how it earns money

[eSIMradar](https://esimradar.com) is a comparison site for prepaid travel eSIMs. It
does not sell eSIMs. Every plan links to its page on esimradar.com, and from there
to the provider that sells it. Nothing can be bought through this plugin.

**We earn a commission** when someone buys from one of our partners through our site.
For the answers you get here that changes nothing: it does not decide which plans are
found, nor their order, nor who wins a tie. What payment can do is end a listing: a
partner that does not pay its invoice can be removed, as our
[terms for providers](https://esimradar.com/get-listed/terms) say.

Our website works differently. It shows ads, its Recommended tab shows plans from
partners, and commercial relationships affect what comes first there. The site explains
this in [how we rank](https://esimradar.com/ranking). The links in these answers lead to
that website.

## Questions and problems

Open an [issue](https://github.com/Mouthfully/esimradar-claude-plugin/issues) here
for anything about the plugin, or write to the address in
our [privacy policy](https://esimradar.com/privacy) about your data or a security
problem. The
[FAQ](https://esimradar.com/faq) covers eSIM basics, and the
[about page](https://esimradar.com/about) says who runs the site. For help with a
plan you bought, ask the provider that sold it.

[Privacy](https://esimradar.com/privacy) |
[Terms](https://esimradar.com/terms) |
[Licence](https://github.com/Mouthfully/esimradar-claude-plugin/blob/main/LICENSE)

The MIT licence covers this plugin: the manifests, the skills and this file. It does
not cover the eSIMradar name and logo, esimradar.com, or the catalogue and the
service the tools read.
