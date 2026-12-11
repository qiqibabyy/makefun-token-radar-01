# Signal Atlas

Signal Atlas is an offline radar for protocols whose snapshot records do not show a token. It reads one sealed DefiLlama snapshot, ranks the watchlist together with eligible protocols below its TVL floor, and gives each ranked protocol a practical, category-aware farm plan. Records with token evidence live in a separate dashboard view, where the snapshot's reported market cap is shown without mixing those records into the pre-token ranking.

“No token recorded” describes the snapshot fields; it does not prove that a protocol has no token. The ranking is a model estimate, not a token price, launch prediction, or promise of rewards. TVL may overlap across curators and the protocols they manage, and the snapshot does not include launch odds, token supply, fee revenue, or reward eligibility.

## Ranking model

The model uses the same calculation for every ranked protocol. No protocol name is special-cased:

```text
base value = TVL × 0.25
momentum   = 1 + 0.5 × clamp(change_7d, −60%, +80%) / 100
history    = 0.60 + 0.40 × min(age_days, 1,095) / 1,095
             (unknown listing age uses 365 days)
category   = the published category multiplier (unknown category: 0.80)
reach      = 1 + 0.04 × min(max(unique_chains − 1, 0), 5)
risk       = 1 through a −8% weekly change, then a linear haircut,
             capped at 0.75 for a −40% change or worse
implied value = max($1, round(base value × momentum × history × category × reach × risk))
```

Momentum rewards recent TVL growth and limits extreme weekly readings. The separate downside-risk signal charges an additional penalty for sharper TVL contractions, which may indicate liquidity leaving quickly; missing weekly-change data receives no risk haircut. Category multipliers make the assumed share of TVL that could accrue to a protocol explicit, while chain reach modestly represents deployment breadth. These are judgment calls applied to snapshot data, not measured economic fundamentals. Ranks descend by implied value; slug order breaks ties.

## Dashboard

The static dashboard runs without a server or network connection. Its launch radar has searchable, sortable rows and filters for category, chain, TVL, positive momentum, watchlist coverage, and early-radar records. A separate “Token recorded” view keeps token evidence out of the pre-token ranks. Protocol details show the model factors, the top snapshot signals (TVL, weekly direction, drawdown risk, and listing history), and a farm plan with estimated capital, fees, and time. The model panel explains the assumptions and category multipliers.

The farm plans are generated from each protocol's category, chains, TVL tier, and listing age. Their budgets and fee estimates are planning examples; check the protocol's own deployment, accepted assets, access rules, and current fees before acting.

## Run

Use Node.js 22.18 or newer. The entry has no build step or external runtime dependencies.

```sh
MAKEFUN_INPUT_DIR=/path/to/input \
MAKEFUN_OUTPUT_DIR=/path/to/output \
node entry/main.ts
```

`MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` may be omitted in the grader, where `/input` and `/output` are used. You can also pass `--input <snapshot.json|directory>` and `--output <directory>`; command-line paths take precedence over environment variables. The program writes `board.json`, `data.js`, `dashboard/`, `screenshots/`, and a regenerated `dossier.json` to the output directory.

## Validate

Run the program twice with the same snapshot and compare the resulting `board.json`, `data.js`, and `dossier.json` bytes to check determinism. The local gate checks should confirm:

- dashboard files, names, source size, and absence of network imports or references;
- board row shape, snapshot slugs, consecutive ranks, descending values, and watchlist coverage;
- three to twelve concrete farm steps per row, each 20–600 characters;
- three valid screenshots within the size and dimension limits; and
- byte-for-byte equality between `dossier.json` and `buildDossier` regenerated from the output.

The final dossier is built by the unchanged `vendor/makefun-board.ts` library. The competition's scorer remains authoritative for submission validity.
