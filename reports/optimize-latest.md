# Walk-forward research 2026-12-24

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-27 12:30 to 2026-12-24 12:00 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -39.83%
- combos: 324 in 21s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 17.02 | 1.77 | 38 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 16.27 | 2.39 | 22 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 15.39 | 2.23 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 13.73 | 1.99 | 25 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=0d | 17.07 | 1.97 | 33 | 6.13 | -9.93 | 0.0 | 22 | 12.52 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 10.81 | 1.89 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 12.86 | 1.88 | 26 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=0d | 18.26 | 1.6 | 53 | 7.16 | -2.03 | 0.86 | 29 | 8.2 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 9.97 | 1.77 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=30d | 17.02 | 1.77 | 38 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.89 | 1.98 | 21 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
