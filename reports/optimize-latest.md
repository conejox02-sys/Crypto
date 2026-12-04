# Walk-forward research 2026-12-04

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-07 14:00 to 2026-12-04 13:30 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -44.87%
- combos: 324 in 36s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 15.96 | 1.7 | 41 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 21.11 | 2.52 | 27 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 18.47 | 2.14 | 30 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.69 | 1.99 | 25 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=20d | 17.82 | 2.06 | 26 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 14.11 | 2.0 | 28 | 4.9 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.5 donch=30 regime=20d | 15.74 | 1.9 | 27 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=20d | 18.32 | 1.68 | 45 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=5.0 minatr=0.5 donch=30 regime=20d | 10.97 | 1.69 | 33 | 4.49 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=20 regime=20d | 11.65 | 1.72 | 31 | 4.9 | 0.0 | 0.0 | 0 | 0.0 |
| pullback+breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 13.52 | 1.7 | 41 | 5.7 | 0.0 | 0.0 | 0 | 0.0 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
