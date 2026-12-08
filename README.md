# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/melanoxstore-byte/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/melanoxstore-byte/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Every protocol with no token yet, ranked by what its launch would be worth — and how to farm it.
Built for [make.fun's “Build the best token launch radar” bounty](https://make.fun/bounty/token-radar-01) ($1,325 in USDC).

## What it is

`main.ts` reads a sealed DefiLlama snapshot (758 protocols, 14 Nov 2026), scores every
protocol that records no token, and writes a static dashboard plus the ranked board:

- `board.json` — 200 rows: the whole 40-protocol watchlist plus the 160 largest
  pre-token protocols below the watchlist floor, ranked by implied value.
- `dashboard/` — a static page (no network, no framework): sortable/filterable board,
  a detail view for every protocol with the value broken down step by step, the
  live-token set shown separately at market value, and a model sandbox that re-ranks
  live when you move the weights.
- `screenshots/` — the board, a protocol's detail view, and a filtered view.
- `dossier.json` — what the judge reads, written by the vendored make.fun library.

## The value model

Implied value is a **comparable-multiple valuation**, not a flat rate and never a
hardcoded list of names. One function scores all 200 rows, from the snapshot's own
figures:

```
multiple   = the category's median mcap/TVL among live-token protocols in this
             same snapshot (>= 3 comparables, else the global median 0.214),
             clamped to 0.05–1.50
implied    = TVL × multiple × growth × maturity
growth     = 1 + clamp(change_7d, -50%, +100%) / 100 × 0.5
maturity   = 0.70 + min(age_days, 1095) / 1095 × 0.30
```

Why a comparable multiple: the market already prices the same kind of cash flow.
Lending protocols trade near 0.13× TVL, DEXes near 0.34×, RWA near 0.28× — one flat
multiple would overprice lenders and underprice DEXes two to three times over. The
multiple is recomputed from the snapshot on every run, so it moves with the market
the snapshot records. Each row's detail view shows its multiple, how many live
comparables back it, and the full arithmetic.

Each protocol also gets a 7-step farm plan derived from its own record — category,
chains, TVL and age — with what each step costs and how long it takes. No plan is
written by hand for a name.

## Read it honestly

“Records no token” means DefiLlama's record carries no token for the protocol —
never that it has none. A protocol on this board may still have a token its record
does not carry. Implied value is this entry's own claim from the snapshot's figures,
not a prediction of whether or when a token is issued, and not investment advice.

## Run it

Node.js 22.18 or later, standard library only — nothing to install.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
# then open out/dashboard/index.html (it reads ../data.js, no network)
```

The run is deterministic: the same snapshot always writes the same bytes.

## Check it

```sh
python3 tests/check.py
```

Runs `main.ts` twice and checks the two runs write identical bytes, then checks
every rule the sealed scorer checks (board shape, ranks, order, watchlist coverage,
farm steps, dashboard files and network addresses, screenshots, dossier bytes) plus
the judge-visible ones: `data.js` agrees with `board.json`, and the dashboard's
sandbox math reproduces every submitted implied value.

## Layout

```
main.ts                  the program: snapshot in, /output out
lib/model.ts             the model: comparables, implied value, farm plans
vendor/makefun-board.ts  make.fun's dossier library (vendored from the kit)
dashboard/               index.html + app.css + app.js (static, no network)
screenshots/             1-board, 2-detail, 3-filtered
tests/check.py           the local gate check
```

## License

MIT — see [LICENSE](LICENSE).
