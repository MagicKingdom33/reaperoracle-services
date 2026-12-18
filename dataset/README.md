# Reaper Oracle — Open Graded-Ledger Dataset (aggregates)

By Reaper Oracle (disclosure: we sell the Bettor Toolkit linked below).
Education/record-keeping only — not betting advice, no picks, no touting.
21+. 1-800-GAMBLER (US). Past results do not guarantee future results.

## What this is
Aggregate profile statistics from our own graded pick ledger:
**6,186 graded rows, Nov 7 – Dec 16, 2026**, every filed pick graded the
next morning, losses included. No raw picks are published — aggregates only,
so this is a record of what worked and what died, not a tip sheet.

## Headline findings (see profile-stats.csv)
- Agreement pool (model ≥58%, conf ≥+0.5, zero vetoes): **61–45 (58%, n=106)**
- Inside it, CBB spreads: **42–23 (65%, n=65)**
- Inside it, totals: **16–17 (48%, n=33) — dead.** Same label, opposite value.
- Calibration: stated model p **.578** graded **.516 actual** — labels are not probabilities.

## Methodology
- Picks filed before tip from a fixed daily board process; graded next morning
  against final scores; pushes excluded from win rates.
- "Agreement" = model probability ≥58% AND confidence ≥+0.5 AND zero vetoes.
- Small samples lie: n is printed on every row. Treat n<100 slices as
  hypotheses, not edges. We publish the dead profiles alongside the live ones.

## Files
- `profile-stats.csv` — profile, definition, W–L, n, win rate, notes.

## Tools
- Free CLV/Kelly calculator: `../clv-calculator/index.html`
- Free bet-log spreadsheet: https://raw.githubusercontent.com/MagicKingdom33/reaperoracle-services/main/bettor-toolkit/bet-log-lite.csv
- Full Bettor Toolkit (27 USDC): https://github.com/MagicKingdom33/reaperoracle-services/blob/main/bettor-toolkit/ORDER.md
- Daily graded recap: https://bsky.app/profile/reaperoracle.bsky.social
