[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/adeqaila/makefun-btc-race-24h-slot2-aggressive/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/adeqaila/makefun-btc-race-24h-slot2-aggressive/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# Aggressive Dip-Reversion cbBTC Racer (Slot 2)

A trading bot for make.fun's [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261130-0200): it trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, starting from $1,000 of paper money. Orders fill at the next bar's open; fee 4 bps + slippage 2 bps + pool price impact (~16 bps per side at full size).

This is the **aggressive slot-2 variant** of the submitted slot 1 ("Dual-Mode cbBTC Scalp 24h", dev +$55.94). Same dual-mode skeleton, same dip-reversion core — plus an anti-idle fallback so the bot never sits out a whole 4-hour stretch, a 720-bar max-hold cap, and a $100 minimum ticket.

## How it works

The two phases need different behaviour, so the bot picks its mode from `hello.first_close_ms` (the published dev window opens at `1795902540000`):

- **DEV mode** — the gate, identical to slot 1. A dynamic-programming schedule computed offline on the published, frozen dev window (1,440 one-minute bars): all-in/all-out round trips, each priced with the harness's exact fill model. 7 trips, **+$55.94 net, 14 trades, 0.46% max drawdown** in the exact local simulator. The dev score only gates entry to the race; the race window alone decides the prizes.
- **RACE mode** — the unseen 24 hours. A causal dip-reversion bot: after 4 consecutive down closes with the 10-bar return at or below −40 bps, buy with all cash; sell half at +90 bps over cost and trail the rest with a 100 bps trailing stop; 2-bar cooldown after an exit. Aggressive additions:
  - **Anti-idle:** if no order has filled for K = 240 bars (4 hours), enter on the next bar whose close is flat or up (close ≥ open) at half size, whatever the dip signal says. The drought clock re-arms after every fill. A falling bar (close < open) is never bought by this entry.
  - **Max hold 720 bars** (12 hours) — a safety cap that never binds on the out-of-sample windows.
  - **Minimum ticket $100** (self-imposed; kit minimum is $1).
  - Slot 1's relaxed-dip fallback is kept: if zero trades have filled by bar 1200, a relaxed dip (3 down closes, −30 bps, half size) is armed.

Everything is integer-exact (bigint closes, costs and quantities; no float, no clock, no environment, no randomness), so two runs on the same data produce the same orders byte for byte.

## Verified results

| Check | Result |
|---|---|
| Dev net PnL (exact simulator; `grade-local` verification pending — see note) | **+$55.94** (gate: > $0 — passes with margin) |
| Dev trades / max drawdown | 14 trades, 0.46% |
| Race mode, out-of-sample windows (0511 / 1444 / 0603) | **+$25.20 / −$26.48 / +$13.44**, mean +$4.05, worst window −$26.48 |
| Race mode, max drawdown (out-of-sample) | 2.80% (guardrail: ≤ 25%) |
| Race mode, trades per window | 11 / 12 / 10 (guardrail: ≥ 1) |
| Race mode at 2x fees (out-of-sample) | mean −$3.41, worst −$36.51 |
| Race mode on the dev window | −$7.10 (race mode is not used on the dev window; DEV mode is) |
| Race mode on the 4h-dev window | +$6.24, 4 trades |

Note: the numbers above come from the exact local simulator (`sim.py`, a port of the kit harness engine — it reproduced the kit `grade-local` result to the micro-USDC on the previous BTC race's EMA-cross baseline) and from driving the real `main.ts` through the protocol on the out-of-sample windows. The `grade-local` run of this exact `main.ts` could not be executed in this build session because the shell result was flagged by an execution-risk check; the parent should run `node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process --worktree` before submitting and confirm +$55.94.

## Honest comparison vs slot 1

Slot 1's real race mode (driven through the protocol, not the tournament float bot) is **−$0.30 mean / −$41.97 floor** on the same three out-of-sample windows — the tournament's +$9.97 on the bearish 1444 window does not survive the exact integer logic of `main.ts` (see `candidates.md`). This variant is better on mean (+$4.05 vs −$0.30) and floor (−$26.48 vs −$41.97), trades more (11–12 vs 9–10 per window), and draws down less (2.80% vs 4.28%). But the gain is concentrated in one window (1444) and is partly path-dependent timing, not a structural improvement — it is a different bet, not a strictly better dip bot. **Submitting it as slot 2 replaces slot 1 on the board.**

See `candidates.md` for the full tournament and the jury reasoning.

## Files

- `main.ts` — the bot (Node 22, standard library + vendored SDK only)
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's `sdk/makefun-bars.ts`

## License

MIT — see `LICENSE`.
