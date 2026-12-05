# Walk-forward research 2026-12-05

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-08 23:15 to 2026-12-05 22:45 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -53.47%
- combos: 324 in 35s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 15.96 | 1.7 | 41 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.69 | 1.99 | 25 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 14.47 | 2.11 | 25 | 4.9 | 0.0 | 0.0 | 0 | 0.0 |
| pullback+breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 13.62 | 1.71 | 38 | 5.7 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 11.21 | 1.7 | 28 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 11.13 | 1.7 | 29 | 4.9 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=30d | 15.96 | 1.7 | 41 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=5.0 minatr=0.4 donch=20 regime=30d | 14.91 | 1.5 | 53 | 6.89 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 12.74 | 1.85 | 23 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 8.35 | 1.59 | 26 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=5.0 minatr=0.4 donch=30 regime=30d | 12.73 | 1.48 | 49 | 6.3 | 0.0 | 0.0 | 0 | 0.0 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
