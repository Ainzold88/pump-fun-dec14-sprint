# Dec 14 Sprint: Momentum Filter

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/Ainzold88/pump-fun-dec14-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/Ainzold88/pump-fun-dec14-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

A deterministic paper-trading bot for the make.fun `pumpfun-replay` template
(`pumpfun-forward-6h`, ranked by net PnL). It trades 10 SOL of paper money on a
live 6-hour Pump.fun replay. No real funds are traded.

## Strategy

Probe first, staged-load the proven, bank the winners:

- **Cohort tournament.** Every batch, young launches (first 3 slots, 3+ trades,
  at most 2 distinct non-creator buyers, 1–30 SOL real reserve, creator buy at
  most 2.5 SOL, sells not outweighing buys, creator not selling) are ranked by
  fresh-buyer count, trade count and net demand per SOL of reserve. Only the
  top of the cohort gets a slot — at most 5 positions are open at once.
- **Probe, then staged loads.** First buy is a 0.05 SOL probe. A coin that
  proves itself earns up to three winner top-ups (0.10 / 0.10 / 0.15 SOL),
  each only once the price has stepped +3% / +6% / +12% above the previous buy
  with live net flow — adding into strength, never chasing a flat tape.
- **Probe graduation.** An older coin whose curve is already deep (60–82 SOL
  real reserve) and still drawing 5+ fresh buyers with net inflow gets a
  0.03 SOL probe on its way to completion, then the same staged loads.
- **Deep-curve dip pyramid.** A pullback of −6% is bought, not feared, when
  the curve is deep (8+ SOL), 3+ fresh buyers still defend it and recent net
  flow is positive. Shallow curves keep a tight −8% stop; deep ones get −14%
  room for the pyramid to work.
- **Bank the win, ride the runner.** At +50% over cost the bot banks 60% of
  the tokens and lets the remainder ride toward +120% under a wider trailing
  stop; full exits also on a −15% trailing stop once up 5%, a 60-slot hold
  limit, or the creator selling after entry. (Banking only at +80% was
  graded locally first and gave back too much: −1.13 SOL on the dev window,
  versus +0.10 SOL for banking at +50%.)
- **Continuous equity reload.** Order sizes scale with current equity
  (free cash plus open cost, clamped 0.7×–1.6×), so freed capital is
  reloaded into the next cohort at the size the run has earned.
- **Probe floor.** If fewer than 20 coins have completed a round trip, one
  0.012 SOL probe at a time runs on a liquid, recently active curve and
  closes on the next batch — cheap insurance for the guardrail.
- **Fully deterministic.** No clock, no environment reads, no randomness; the
  two graded executions produce byte-identical action logs.

## Run

```sh
node main.ts
```

The grader runs it as `node /bot/main.ts` (Node 22.18+ runs the TypeScript
as-is; no build, no install). `vendor/makefun-bot.ts` is the kit's SDK shim,
vendored unchanged. The bot speaks the `agent-fun/replay/v2` protocol: one
`hello` line, then one reply per `batch` line on stdin/stdout.

## Local test

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --worktree
```

Entered on [make.fun](https://make.fun/?ref=0wy36rh6&utm_source=github&utm_medium=referral&utm_campaign=bounty-entry)
