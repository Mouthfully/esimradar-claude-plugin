# eSIMradar for Claude Code

Compare travel eSIM data plans from 69 providers across 234 destinations, from
inside Claude Code.

The plugin is a thin wrapper: it registers the eSIMradar MCP server at
`https://esimradar.com/mcp` and ships one skill that tells Claude when to reach
for it and how to present what comes back. There is nothing to install, nothing
to run locally, and no credentials. The server is unauthenticated and every tool
is read-only.

## Install

```
/plugin marketplace add Mouthfully/esimradar-claude-plugin
/plugin install esimradar@esimradar
```

To try it without installing, from a clone of this repository:

```
claude --plugin-dir ./plugin/claude-code
```

## What you get

Four read-only tools, namespaced `mcp__esimradar__*`:

| Tool | Answers |
|---|---|
| `search_esim_plans` | A ranked shortlist for a destination, with allowance, validity, total price in USD and price per GB. |
| `get_destination_overview` | What data costs in a country or region: plan and provider counts, cheapest entry price, median price per GB, whether unlimited exists. |
| `get_esim_plan` | The detail behind one plan: fair-use throttling, per-day allowances, activation model, identity checks, roaming carriers, other countries covered. |
| `get_esim_provider` | A provider's coverage, catalogue size, reader reviews and how much of it we have verified. |

Plus the `compare-esim-plans` skill, which routes between them and carries the
presentation rules.

Ask for a trip and it works from there:

```
Find me a cheap eSIM for two weeks in Japan with about 10 GB
What does mobile data cost in Thailand?
Which eSIM covers Japan, Korea and Taiwan on one plan?
Is Airalo any good? How many countries do they cover?
```

## Two things worth knowing

**Results rank over the whole catalogue.** The website opens a destination on a
Recommended tab narrowed to commercial partners, disclosed in six places with
three sorts that carry everything. None of that disclosure survives into a chat
reply, so these tools deliberately rank over everything the destination carries
instead.

**`dataGb` and `durationDays` are floors, not equalities.** A thirty-day plan is
a correct answer for a five-day trip. Sort by `days` if you want the shortest
thing that fits.

## Disclosure

eSIMradar earns affiliate commission when a reader buys through the site. That
relationship decides which plans the website puts forward on one of its tabs. It
never orders the results these tools return. No tool completes a purchase or
holds payment details: every plan links to its page on esimradar.com, where the
reader compares and buys.

Privacy policy: <https://esimradar.com/privacy>.
Terms: <https://esimradar.com/terms>.

## Licence

MIT, in `LICENSE`. It covers this plugin: the manifest, the skill and this file.
It does not cover esimradar.com, the catalogue the tools read, or the service
behind them, which are not distributed here and are not MIT.
