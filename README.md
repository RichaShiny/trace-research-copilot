# Trace — API Change Tracker

Trace monitors the top-level fields in three public API responses. Open the shared timeline to see when a source was checked and which fields appeared or disappeared. [Open the live demo](https://trace-evidence-research.richa-tigiripally.chatgpt.site/)

## What Trace monitors

| Source | Response checked |
| --- | --- |
| GitHub | REST API root |
| Open-Meteo | Current weather for New York City |
| USGS | Past-day earthquake feed |

## How the shared timeline works

A [GitHub Actions workflow](.github/workflows/monitor-public-apis.yml) is scheduled every six hours and can also be run manually. For each source, it compares the current set of top-level field names with the previous snapshot. It saves the latest 60 snapshots across all three sources in the [shared history](dist/data/monitor-history.json).

A commit titled `update API monitoring history` records a successful check. Even when the response has the same fields, the check produces a new timestamp. To see whether the structure changed, inspect the `added` and `removed` lists in the snapshot.

## What a change means

If the weather API adds a top-level field, Trace records its name. A new temperature value or a change inside the existing `current` object leaves the top-level field list unchanged. The same limit applies to individual earthquakes inside the USGS `features` array.

The static interface lives in [dist/](dist/). In addition to the shared timeline, visitors can run live checks and keep snapshots in their own browser.
