# eSIMradar for Claude

Compare prepaid travel eSIM data plans for almost any country or region, without
leaving your conversation with Claude.

Say where you are going, for how long and what you need data for. You get a short
ranked list with the data, the days, the total price in USD and the price per
gigabyte. Then ask about one plan, and Claude reads the details that decide a
purchase: when an unlimited plan slows down, whether the data is counted per day,
when the days start, and which countries it covers.

## What an answer looks like

**You ask:** "Find me an eSIM for two weeks in Japan with at least 10 GB. I need 5G
and I want to share it with my laptop."

**Claude searches** and comes back with a list like this one, from the live server on
25 December 2026. It adds the honest total: these are 6 of 2,402 plans that match,
out of 21,370 listed for Japan.

| Provider | Data | Valid for | Total price | Price per GB |
|---|---|---|---|---|
| Bzzsim | 2 GB a day, 60 GB in total | 30 days | $15.39 | $0.26 |
| Bzzsim | 1 GB a day, 30 GB in total | 30 days | $7.93 | $0.26 |
| Sigma Mobile | 2 GB a day, 60 GB in total | 30 days | $22.95 | $0.38 |
| Sigma Mobile | 2 GB a day, 38 GB in total | 19 days | $15.00 | $0.39 |
| VoyaTap | 50 GB | 25 days | $20.99 | $0.42 |
| onesim | 10 GB | 30 days | $4.27 | $0.43 |

**Claude also says what is not certain.** Here: the two Sigma Mobile prices were last
confirmed on 2 December, and onesim does not say whether it checks your ID.

**Then you ask about one plan**, and Claude looks up when its days start, whether the
data is counted per day and whether it renews by itself.

**Every plan has a link.** It opens the plan on esimradar.com, marked "The plan you
were shown", with its details side by side:

![The Bzzsim plan for Japan on esimradar.com: 30 GB sold as daily data, 30 days, $7.93, with its details in three columns called The eSIM, What works and The price](images/plan-details.png)

You can also ask what data costs in a country before you look at plans. Claude answers
with the figures and a link to the country's page. The prices at the top of that page come from providers we recommend,
and we earn a commission if you buy there. The full list is below them:

![The Thailand page on esimradar.com, with the lowest price of 10 GB and of a week of unlimited data from the providers eSIMradar recommends, and three plans from partner providers](images/thailand-page.jpg)

## Try asking

| You want to | Say something like |
|---|---|
| Find a plan | "Find me an eSIM for two weeks in Japan with about 10 GB" |
| Stay under a budget | "10 days in Portugal, just maps and messages, under 15 dollars" |
| Know the price level | "What does mobile data cost in Thailand?" |
| Use your laptop too | "Which plans for Italy let me share the data with my laptop?" |
| Visit several countries | "I'm visiting Singapore, Malaysia and Thailand. Is there one plan for all three?" |
| Understand "unlimited" | "Does this unlimited plan slow down after some data?" |
| Check a provider | "Is Airalo any good, and how many countries does it cover?" |

In Claude Code you can also start the skill yourself:

```
/esimradar:compare-esim-plans 10 days in Portugal, maps and messages, under 15 dollars
```

## Install it in Claude Code

This repository installs in Claude Code. Type these two lines in Claude Code, one after the other:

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
- **One skill**, `compare-esim-plans`, a text file that tells Claude when to use the
  server and how to present the answers.

An app that can show cards may draw a search result as one. The card comes from the
same server and loads provider logos and flags from esimradar.com.

The server has four tools. All of them only read, and none of them can change
anything.

| Tool | What it answers |
|---|---|
| `search_esim_plans` | A ranked short list for a destination: data, days, total price in USD and price per gigabyte. Filters: data, days, budget, unlimited, 5G, hotspot, top-up, no ID check and instant activation. |
| `get_esim_plan` | One plan in detail: when it slows down, data per day or in total, when the days start where the provider says so, and the countries of a regional plan. |
| `get_destination_overview` | What data costs in a country or region: number of plans and providers, lowest price, median price per gigabyte, and whether unlimited plans exist. |
| `get_esim_provider` | One provider: countries, number of plans, and the reader rating with the number of reviews. Only providers we have an affiliate relationship with have a profile. |

## What is sent, and what is not

Claude sends the server the question it needs answered: a destination, and the
filters that fit, such as days, data or a budget. For one plan or one provider it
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
- **Results for a country are ranked over everything we list there**, and one
  provider cannot fill the short list while others have matching plans. A large
  region such as Asia is cut to 5,000 plans, and the providers we recommend, most of
  them partners, are sure of more places in it. For one country, ask about that
  country.
- **"Unlimited" often slows down.** Many unlimited plans are fast up to an amount per
  day and slower after that. Claude tells you the amount where the provider states it.
- **Data and days are minimums.** A plan for thirty days is a correct answer for a
  trip of five.
- **A missing fact reads as a no.** 5G, hotspot, top-up and the ID check are only
  marked where the provider states them. Check the provider's page when one of them
  decides your purchase.

## About eSIMradar, and how it earns money

[eSIMradar](https://esimradar.com) is a comparison site for prepaid travel eSIMs. It
does not sell eSIMs. Every plan links to its page on esimradar.com, and from there
to the provider that sells it. Nothing can be bought through this plugin.

eSIMradar earns an affiliate commission when a reader buys through the site. On the
website, that decides which plans the Recommended tab puts forward, and partners who
pay us more can rank a little higher there. It never decides the order of the
results these tools return, and for one country it does not decide which plans are
searched either. For a large region it does have an effect: only 5,000 plans are
searched there, and the providers we recommend are sure of more places among them.
The full rules are in [how we rank](https://esimradar.com/ranking).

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

The MIT licence covers this plugin: the manifests, the skill and this file. It does
not cover the eSIMradar name and logo, esimradar.com, or the catalogue and the
service the tools read.
