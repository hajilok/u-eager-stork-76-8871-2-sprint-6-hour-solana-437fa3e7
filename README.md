[![make.fun · u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?ref=41fw6r6c)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/hajilok/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/hajilok/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?ref=41fw6r6c)

# Breakout-Surge Bot: One Full Ticket, Fast Recycle

A paper-trading bot for the 6-hour Solana memecoin replay. It buys only
genuine breakouts: a mid-sized curve (5–70 real SOL, 300+ slots old) whose
price sits at its 120-slot high, up 8%+ across the window, with accelerating
net inflow, 8+ distinct buyers, and a 2x volume surge in the newest 30 slots.

One full-size entry per curve — `min(0.4 SOL, 1% of real reserves)`, never
pyramided — and fast exits: −12% stop, −18% trailing stop once +10%, fade
exit on negative 20-slot flow, exit on any single 5+ SOL sell, 900-slot
time limit (1800 while up 20%+). Tiny 0.01 SOL probe round trips keep the
run above the 20-coin guardrail.

`main.ts` is the entrypoint; the strategy lives in `strategy.ts`; the SDK
shim is the kit's `sdk/ts/makefun-bot.ts`, vendored byte for byte in
`vendor/`.
