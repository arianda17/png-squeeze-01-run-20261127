# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/arianda17/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/arianda17/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

## What it does

`main.ts` is a Node 22 program that re-encodes eight 1280x720 RGBA screenshots as
small lossless PNGs. It parses each input PNG with `node:zlib`, analyses the image
for colour type and palette reduction, chooses per-row filters, and deflates with
`node:zlib` at level 9, keeping the smallest candidate encoding.

Run: `node /bot/main.ts` (reads `/input/<id>/image.png`, writes `/output/<id>/image.png`).

## Approach (revised)

1. Decode the stored PNG (colour type 6, unfiltered rows, zlib stored blocks).
2. Analyse: count distinct colours; if <= 256 use a palette (type 3) with tRNS;
   if all pixels grey use type 0 (or type 4 with alpha); drop alpha when opaque.
3. Filter each row among None/Sub/Up/Average/Paeth by a cheap cost estimate.
4. Deflate with node:zlib level 9; try several filter strategies and keep smallest.
5. Deterministic, fixed work budget.
