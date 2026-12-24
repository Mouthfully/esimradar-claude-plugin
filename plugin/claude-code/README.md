# eSIMradar for Claude Code

Compare prepaid travel eSIM data plans for almost any country or region, from
inside Claude Code.

Ask for a trip and you get a ranked shortlist with the data allowance, validity,
total price in USD and price per gigabyte, plus the detail that actually decides
a purchase: fair-use throttling, whether the allowance is per day, activation,
identity checks, and which other countries a regional plan covers.

```
/plugin marketplace add Mouthfully/esimradar-claude-plugin
/plugin install esimradar@esimradar
```

## About eSIMradar

[esimradar.com](https://esimradar.com) is a comparison site for prepaid travel
eSIMs: the data plans a traveller buys for a trip rather than a contract with a
home carrier. Prices come from the providers' own catalogues and are published
weekly, so check the final price on the provider's page before you buy.

Two things shape how it works. **Results for a country are ranked over
everything we list there** rather than a promoted subset, and **no single provider is
allowed to occupy a shortlist**. Where a commercial relationship does influence
what the site puts forward, it is disclosed on the page it affects and again in
[how we rank](https://esimradar.com/ranking).

| | |
|---|---|
| [Destinations](https://esimradar.com/country) | Every country we cover, with what data costs there |
| [Providers](https://esimradar.com/provider) | Coverage, catalogue size, reader reviews and what we have verified |
| [Unlimited plans](https://esimradar.com/unlimited) | Where truly unlimited data exists, and what the fair-use limits are |
| [Compare](https://esimradar.com/compare) | Providers head to head |
| [Vouchers](https://esimradar.com/vouchers) | Current discount codes |
| [How we rank](https://esimradar.com/ranking) | The ordering rules, in full |
| [FAQ](https://esimradar.com/faq) | eSIM basics, and the questions worth asking before buying |
| [About](https://esimradar.com/about) | Who runs it and how it makes money |
| [Blog](https://esimradar.com/blog) | Destination guides and pricing analysis |

Been somewhere with an eSIM? [Write a review](https://esimradar.com/write-review).
Reviews are moderated before they appear, so nothing publishes automatically.

## What this repository is

The Claude Code plugin, and nothing else. It is a thin wrapper: it registers
the eSIMradar MCP server at `https://esimradar.com/mcp` and ships one skill that
tells Claude when to reach for it and how to present what comes back. There is
nothing to build, nothing to run locally, and no credentials. The server is
unauthenticated and every tool is read-only.

To try it without installing, from a clone of this repository:

```
claude --plugin-dir ./plugin/claude-code
```

### The tools

Four read-only tools:

| Tool | Answers |
|---|---|
| `search_esim_plans` | A ranked shortlist for a destination, with allowance, validity, total price in USD and price per GB. |
| `get_destination_overview` | What data costs in a country or region: plan and provider counts, cheapest entry price, median price per GB, whether unlimited exists. |
| `get_esim_plan` | The detail behind one plan: fair-use throttling, per-day allowances, activation model, identity checks, roaming carriers, other countries covered. |
| `get_esim_provider` | A provider's coverage, catalogue size, reader reviews and how much of it we have verified. Only providers we have an affiliate relationship with have a profile. |

Plus the `compare-esim-plans` skill, which routes between them and carries the
presentation rules.

Ask for a trip and it works from there:

```
Find me a cheap eSIM for two weeks in Japan with about 10 GB
What does mobile data cost in Thailand?
Which eSIM covers Japan, Korea and Taiwan on one plan?
Is Airalo any good? How many countries do they cover?
```

### Three things worth knowing

**Country results rank over everything we list.** The website opens a destination on a
Recommended tab narrowed to commercial partners, disclosed in six places with
three sorts that carry everything. None of that disclosure survives into a chat
reply, so for a country these tools deliberately rank over everything instead. A large
region such as Asia is the exception: its list is cut to 5,000 plans, and
providers we recommend, most of them partners, are sure of more places in it.

**`dataGb` and `durationDays` are floors, not equalities.** A thirty-day plan is
a correct answer for a five-day trip. Sorting by `days` puts the longest plans
first.

**A missing fact reads as a no.** `fiveG`, `hotspot`, `topup` and
`requiresIdCheck` are true only where the provider states it. A false can mean
that the provider says nothing, so check its page when one of them decides the
purchase.

## Using it without this plugin

The MCP server is open, so any MCP client can use it directly. It speaks
streamable HTTP, needs no key, and writes nothing:

```
claude mcp add --transport http esimradar https://esimradar.com/mcp
```

The site also publishes [llms.txt](https://esimradar.com/llms.txt), and
destination, provider, region and blog pages each have a Markdown twin for
agents that would rather read prose than HTML. Add `.md` under `/md`, as in
[/md/country/japan.md](https://esimradar.com/md/country/japan.md), and the
ordering matches the page it mirrors rather than being a second ranking.

## For eSIM providers

If you sell travel eSIMs and want your catalogue listed, see
[get listed](https://esimradar.com/get-listed) for what that involves and
[the API](https://esimradar.com/developers) for the versioned interface that
registers a provider and pushes a catalogue.

## Disclosure

eSIMradar earns affiliate commission when a reader buys through the site. That
relationship decides which plans the website puts forward on one of its tabs, and
gives those providers more places in the list of a large region. It never decides
the order of the results these tools return. No tool completes a purchase or
holds payment details: every plan links to its page on esimradar.com, where the
reader compares and buys.

Privacy policy: <https://esimradar.com/privacy>.
Terms: <https://esimradar.com/terms>.
Cookies: <https://esimradar.com/cookies>.

## Licence

MIT, in `LICENSE`. It covers this plugin: the manifest, the skill and this file.
It does not cover the eSIMradar name and logo, esimradar.com, the catalogue the tools read, or the service
behind them, which are not distributed here and are not MIT.
