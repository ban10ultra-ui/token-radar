[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=badge&utm_campaign=token-radar-01)
[![make.fun rank](https://make.fun/badge/token-radar-01/ban10ultra-ui/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=badge&utm_campaign=token-radar-01)
[![make.fun reward](https://make.fun/badge/token-radar-01/ban10ultra-ui/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=badge&utm_campaign=token-radar-01)

# Launch Radar — pre-token protocols, ranked by implied value

A token launch radar built from a sealed snapshot of every protocol DefiLlama
tracks. It finds the protocols that record no token and are not a wrapped, staked
or bridged product of one that trades, ranks them by what their launch would be
worth, and shows a reader how to farm each one.

## What it does

- **Board** — every rankable pre-token protocol in the snapshot (202 rows), ranked
  by implied value, with the full watchlist covered. Each row shows TVL, 7-day
  growth, age with no token, and its implied value with a bar.
- **Value model** — one function of the snapshot's own figures, stated on the page:
  `implied = round(tvl x category_multiple x growth_mult x maturity_mult x chain_mult)`.
  No protocol name is special-cased. The page recomputes every row from the same
  figures and checks the number board.json carries.
- **Detail view** — click any row for its model breakdown (TVL, category multiple,
  growth, age, chains, implied value) and its six-step farm plan with what each
  step costs and how long it takes.
- **Filters** — search by name, category or chain, filter by category and chain,
  sort by implied value, TVL, growth, age or name. A Live token tab sets aside the
  protocols whose token already trades, with their market caps shown.
- **Offline** — the dashboard is static files with no network. The data is the
  sealed DefiLlama snapshot of 2026-11-14.

## How to run it

Node.js 22.18 or later, standard library only, no install:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
# writes out/board.json, out/data.js, out/dashboard/, out/screenshots/, out/dossier.json
```

Then open `out/dashboard/index.html` in a browser (it reads `out/data.js` beside
it). `main.ts` runs twice with byte-identical outputs.

## Files

- `main.ts` — the entrypoint: reads the snapshot, scores the board, copies the
  dashboard and screenshots, writes the dossier.
- `lib/model.ts` — the model: snapshot parsing, the implied-value function, the
  farm plans, the board builder and the gate checks.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied unchanged from
  the kit.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`.
- `screenshots/` — three real renders of the page: the board, a protocol's
  detail view, and a filtered view.
