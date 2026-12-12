# Walk-forward research 2026-12-12

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-15 20:45 to 2026-12-12 20:15 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -46.26%
- combos: 324 in 35s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 15.99 | 1.7 | 40 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 15.42 | 2.25 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 14.53 | 2.11 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 12.9 | 1.89 | 26 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 12.03 | 1.79 | 27 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 10.0 | 1.78 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.86 | 1.98 | 22 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 9.15 | 1.68 | 25 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=30d | 15.99 | 1.7 | 40 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=0d | 12.8 | 1.64 | 39 | 5.86 | -10.1 | 0.0 | 21 | 11.34 |
| breakout stop=1.5 tgt=5.0 minatr=0.4 donch=20 regime=30d | 14.95 | 1.5 | 52 | 6.89 | 0.0 | 0.0 | 0 | 0.0 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
