# Token Radar

[![Build the best token launch radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/vivid-raven-88/token-radar-01-run-20261205/rank.svg)](https://make.fun/c/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/vivid-raven-88/token-radar-01-run-20261205/reward.svg)](https://make.fun/c/token-radar-01)

An original token launch radar for the [Build the best token launch radar](https://make.fun/c/token-radar-01) bounty.

## What it is

A radar that reads a sealed snapshot of every protocol DefiLlama tracks and ranks the ones with no token on record by what their launch would be worth — then shows a reader how to farm each one.

- **Board:** 200 pre-token protocols ranked by implied value — the 40 on the snapshot's watchlist plus 160 early finds below the floor. A separate live-token view keeps protocols whose token already trades out of the ranking.
- **Value model (radar-2):** implied value follows from the snapshot's own figures — TVL times a peer mcap/TVL multiple (median of live-token protocols in the same category, shrunk toward the global median), adjusted by seven-day growth and by how long the protocol has run with no token. No protocol names are hardcoded; every peer median is computed from the snapshot at run time.
- **Farm plans:** every row carries concrete steps with the capital, gas, and time each one takes.
- **Dashboard:** a static page (no network, no framework) with search, category and chain filters, a watchlist-only toggle, sortable columns, and a detail dialog per protocol with a step-by-step model breakdown.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

The program is deterministic: the same snapshot always writes the same bytes.
