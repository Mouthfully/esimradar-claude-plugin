---
name: estimate-trip-data
description: Work out how many gigabytes of mobile data someone needs for a trip, then find eSIM plans of that size. Use when someone asks how much data they need abroad, how long 1, 5 or 10 GB lasts, or is unsure which plan size to buy.
---

# How much data for the trip

Turn a trip into a number of GB, show the sum, then look for plans of that size.

## What to find out

Three things: days, destination, and habits (maps, social media, video, video calls, a
laptop on the hotspot). Take what the user already said. Ask one short question at
most. If they do not answer it, use a normal day and say so.

## Three example days

Count 1 GB as 1,000 MB. The figures are estimates at the high end, not measurements.

| Day | An hour each of | Per day |
|---|---|---|
| Light | maps, messages with photos, web pages, music at normal quality | 150 MB |
| Normal | the light day, plus social feeds | 450 MB |
| Heavy | the normal day, plus video in 1080p | 2.7 GB |

Add or take away hours with these:

| Activity | Data in an hour |
|---|---|
| Maps | 5 to 15 MB |
| Messages with photos | 10 to 30 MB |
| Web pages | 20 to 60 MB |
| Music | about 45 MB at normal quality, up to 150 MB at the highest |
| Social feeds with video | 150 to 300 MB, more when it is all video |
| Video call | 300 to 600 MB, more in HD |
| Video | about 700 MB in standard quality, 2 to 3 GB in HD |

Sharing with a second device adds roughly 500 MB a day. For a laptop used every day,
count two to three times what the phone uses alone, and pause updates and cloud sync.

## The sum

1. MB a day times days, divided by 1,000. Show it in one line, for example "450 MB x 10
   days = 4.5 GB".
2. Round up to the next common size: 1, 3, 5, 10 or 20 GB. If the sum is just under a
   size, name the next one too.
3. Above 20 GB, compare unlimited plans as well. Many slow down after a daily amount.
4. A better way than any table is their own phone: the data used outside wifi, divided by
   the days it covers, times the days of the trip, plus a third. Offer this when they are
   unsure. iPhone: Settings, Cellular, Current Period, which counts since the last
   reset (if that is years ago, reset it and look again after a week).
   Pixel: Settings, Network & internet, SIMs, the line, App data usage. Galaxy: Settings,
   Connections, Data usage, Mobile data usage.

## Then find plans

Call `plan_esim_trip` with `destinations`, `days` and the size as `dataGb`. Add `hotspot`
to `features` if they share the connection. Without a destination, give the size and ask
where they are going. Prices and plans come only from the tools, never from memory.

## Ways to need less

Offer two or three that fit, not the whole list: lower the video quality, turn off
autoplay, set photo backup to wifi only, download maps and music on wifi. A smaller plan
that can be topped up is often enough. `get_esim_plan` says whether a plan can be, where the
provider states it. Not for Turkey: topping up there often fails, so buy enough before the
flight.

When you recommend or link a plan, add one line: eSIMradar may earn a commission when
someone buys through its site, and that plays no part in which plans are returned or in
their order.
