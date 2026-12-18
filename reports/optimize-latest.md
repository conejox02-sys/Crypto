# Walk-forward research 2026-12-18

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-21 21:15 to 2026-12-18 20:45 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -45.29%
- combos: 324 in 20s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 17.02 | 1.77 | 38 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 16.27 | 2.39 | 22 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 15.39 | 2.23 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 13.73 | 1.99 | 25 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 10.81 | 1.89 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 12.86 | 1.88 | 26 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=0d | 13.49 | 1.68 | 38 | 5.41 | -10.62 | 0.0 | 23 | 12.49 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 9.97 | 1.77 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=30d | 17.02 | 1.77 | 38 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.89 | 1.98 | 21 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=0d | 14.1 | 1.67 | 34 | 6.06 | -4.34 | 0.68 | 22 | 7.38 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
