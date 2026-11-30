# Walk-forward research 2026-11-30

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-03 17:00 to 2026-11-30 16:30 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -39.73%
- combos: 324 in 36s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 15.9 | 1.71 | 40 | 7.16 | -1.02 | 0.0 | 2 | 1.72 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 19.41 | 2.33 | 29 | 3.94 | -1.48 | 0.0 | 2 | 1.48 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 16.8 | 2.0 | 32 | 3.94 | -1.48 | 0.0 | 2 | 1.48 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 14.5 | 2.14 | 24 | 3.94 | -1.48 | 0.0 | 2 | 1.48 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 11.99 | 1.8 | 27 | 3.94 | -1.48 | 0.0 | 2 | 1.48 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=20d | 16.05 | 1.92 | 27 | 5.94 | -1.99 | 0.0 | 2 | 1.99 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 12.51 | 1.84 | 30 | 4.9 | -1.48 | 0.0 | 2 | 1.48 |
| breakout stop=1.5 tgt=8.0 minatr=0.5 donch=30 regime=20d | 14.0 | 1.77 | 28 | 5.94 | -1.99 | 0.0 | 2 | 1.99 |
| breakout stop=1.0 tgt=5.0 minatr=0.5 donch=30 regime=20d | 9.42 | 1.56 | 35 | 4.01 | -1.48 | 0.0 | 2 | 1.48 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.81 | 2.01 | 22 | 5.94 | -1.99 | 0.0 | 2 | 1.99 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 9.12 | 1.69 | 25 | 3.94 | -1.48 | 0.0 | 2 | 1.48 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
