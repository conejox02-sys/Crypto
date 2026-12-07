# Walk-forward research 2026-12-07

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-10 17:00 to 2026-12-07 16:30 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -44.00%
- combos: 324 in 36s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 15.96 | 1.7 | 41 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 15.35 | 2.24 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.69 | 1.99 | 25 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 12.83 | 1.88 | 26 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 9.93 | 1.78 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 11.21 | 1.7 | 28 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=30d | 15.96 | 1.7 | 41 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=5.0 minatr=0.4 donch=20 regime=30d | 14.91 | 1.5 | 53 | 6.89 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 12.74 | 1.85 | 23 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=20d | 12.5 | 1.83 | 22 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 8.35 | 1.59 | 26 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
