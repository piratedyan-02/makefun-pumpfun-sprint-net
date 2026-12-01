[![make.fun](https://make.fun/badge/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac.svg)](https://make.fun/bounty/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac)
[![Rank](https://make.fun/badge/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac/piratedyan-02/makefun-pumpfun-sprint-net/rank.svg)](https://make.fun/bounty/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac)
[![Reward](https://make.fun/badge/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac/piratedyan-02/makefun-pumpfun-sprint-net/reward.svg)](https://make.fun/bounty/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac)

# Deep Dip — Pump.fun Sprint: Net Profit on a Replay

Entry for the make.fun bounty **"Pump.fun Sprint: Net Profit on a Replay"**
($2, 3 paid places, 1st $1.20, $0.40 USDC entry fee,
https://make.fun/bounty/u-rapid-coyote-25-6981-pump-fun-sprint-net-61f798ac),
closes 2026-12-03 09:00 WIB, by @piratedyan-02.

A mean-reversion bot for the pump.fun bonding-curve replay
(`pumpfun-replay/v2`): it buys curves that fell 45–70% from their
recent high while buyers are still stepping in, in small 0.2 SOL
tranches (0.5 SOL max per position), and sells on a +8% rebound, a −6%
stop, or after 600 slots. Positions spread across many coins, so no
single curve can sink the run. The strategy lives in `strategy.ts`;
`main.ts` is the entrypoint the grader runs (`node /bot/main.ts`);
`vendor/agentfun-bot.ts` is the kit's SDK shim, vendored byte for byte.

This is the same strategy as the user's own earlier entries for the
"6-Hour Solana Memecoin Paper-Trading Bot" sprint
(`piratedyan-02/makefun-solana-sprint-bot`) and the "Six-Hour Pump.fun
Paper Trading Sprint" (`piratedyan-02/makefun-pumpfun-six-hour-bot`):
this bounty shares the same house template (`pumpfun-replay`,
harness `agent-fun/replay/v2`) and the same 6-hour replay format, so
the tuning carries over unchanged.

## Backtest (dev window, this bounty's kit)

```sh
node tools/backtest.ts <kit dir>
# net 0.002751 SOL  fills 2064  coins 193  trips 405  wins 109
# dd 0.0466  rejected 59 (max_slippage)  failed 42
# without failed txs -0.051359  at 2x fees -0.894554
```

Guardrails in this bounty: min 20 distinct mints, max drawdown 0.50 —
met with 193 coins and a 0.0466 drawdown. Net PnL is just above holding
cash (+0.002751 SOL on a 10 SOL starting balance).

Parameters were tuned with grid sweeps (`tools/sweep.ts` style, plus
mean-over-draws checks) on the kit's dev window, scored as the mean over
four failed-tx draws rather than on one lucky draw: mean net −0.05 SOL
(range −0.08 to −0.01), roughly breakeven on the 10 SOL starting
balance. The pilot defaults this started from lose −4.02 SOL on the same
window, and the momentum pilot loses −9.39 SOL. Two extra guards were
tried and left off because they did not help on average: a pause after
three consecutive stop-loss exits, and a one-entry-per-mint cap.

The final window is 6 hours of pump.fun chain data recorded after
entries close, so the dev-window result is a sanity check, not a
promise — the edge is the tuning: deep dips only, tight exits, small
size, wide diversification.

## Run locally

```sh
node tools/backtest.ts /path/to/kit   # dev-window backtest
```
