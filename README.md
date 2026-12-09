# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/melanoxstore-byte/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/melanoxstore-byte/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Every protocol with no token yet, ranked by what its launch would be worth — and how to farm it.
Built for [make.fun's “Build the best token launch radar” bounty](https://make.fun/bounty/token-radar-01) ($1,325 in USDC).

## What it is

`main.ts` reads a sealed DefiLlama snapshot (758 protocols, 14 Nov 2026), scores every
protocol that records no token, and writes a static dashboard plus the ranked board:

- `board.json` — 196 rows: the whole 40-protocol watchlist plus every other
  pre-token protocol the house's own exclusion rule keeps, at any TVL (156
  beyond the watchlist, including Sentora Curator at $2.76B TVL, rank 2).
- `dashboard/` — a static page (no network, no framework): sortable/filterable board,
  a detail view for every protocol with the value broken down step by step, the
  live-token set shown separately at market value, and a model sandbox that re-ranks
  live when you move the weights.
- `screenshots/` — the board, a protocol's detail view, and a filtered view.
- `dossier.json` — what the judge reads, written by the vendored make.fun library.

## The value model

Implied value is a **comparable-multiple valuation**, not a flat rate and never a
hardcoded list of names. One function scores all 196 rows, from the snapshot's own
figures:

```
multiple   = the category's geometric mean mcap/TVL among live-token protocols
             in this same snapshot (>= 5 comparables, else the global geometric
             mean 0.224), clamped to 0.05–1.50
             clamped to 0.05–1.50
implied    = TVL × multiple × growth × maturity
growth     = 1 + clamp(change_7d, -50%, +100%) / 100 × 0.5
maturity   = 0.70 + min(age_days, 1095) / 1095 × 0.30
```

Why a comparable multiple: the market already prices the same kind of cash flow.
Lending protocols trade near 0.18× TVL, DEXes near 0.39×, RWA near 0.25× — one flat
multiple would overprice lenders and underprice DEXes two to three times over. The
multiple is recomputed from the snapshot on every run, so it moves with the market
the snapshot records. Each row's detail view shows its multiple, how many live
comparables back it, and the full arithmetic.

Each protocol also gets a 7-step farm plan derived from its own record — category,
chains, TVL and age — with what each step costs and how long it takes. Every step
names the protocol, its chain or its capital: 1,370 of the 1,372 step strings are
distinct (v1: 256 of 1,400), and 1,356 name their own protocol (v1: 185). No plan is
written by hand for a name.

## Backtest — the multiple rule earned its place

On the snapshot's own 128 live protocols with a reported market cap, predicting
market cap from TVL by leave-one-out: this rule's median error is ×4.77, against
×5.53 for the v1 rule (arithmetic median, 3 comparables), ×4.86 for one global
multiple, and ×5.79 for a trimmed mean; 28.9% of predictions land within 2× of the
true market cap (v1: 21.1%). No rule predicts market caps precisely — the ratios
span 0.000× to 400× — but this one is the least wrong on the snapshot's own figures.
Two readings the backtest rejected: a size adjustment (the within-category size
correlation flips sign between Lending +0.25, DEXes +0.29 and RWA −0.84) and a
growth term inside the multiple (it makes the prediction worse). The ranking is
stable to the weights: across a grid of growth weights 0–1 and maturity ranges
0–0.6, the top 10 overlap 9–10 of 10 and the rank correlation stays above 0.99.

## What the board covers

The whole 40-protocol watchlist, plus every other pre-token protocol the house's
own exclusion rule keeps, at any TVL: not a wrapped, staked or bridged product,
not a CEX, no version marker in the name, no exchange prefix. Beyond the watchlist
the board also drops bridge/wrapper-category products — except that every watchlist
row is kept whatever its category, because the gate requires the whole watchlist.
v1 ranked 39 bridges, liquid-staking tokens and staked products the house rule
excludes (including ranks 25–27) and missed 35 protocols the rule keeps, among
them 18 above the $50M floor. One caveat the snapshot cannot settle: the house
rule also checks DefiLlama's parentProtocol, which is not among the snapshot's
ten fields, so a protocol the house left out over a parent link can still appear
here; it is ranked on the snapshot's own figures.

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
