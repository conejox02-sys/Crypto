# Walk-forward research 2026-12-18

- data: file:data/sol-15m.json, 17279 x 15m bars, 2026-06-21 11:15 to 2026-12-18 10:45 UTC
- train: first 11519 bars; test (out of sample): last 5760 bars
- buy & hold over test: -46.89%
- combos: 324 in 36s

| config | train ret% | train PF | train n | train DD% | TEST ret% | TEST PF | TEST n | TEST DD% |
|---|---|---|---|---|---|---|---|---|
| **current params** | 17.02 | 1.77 | 38 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=20d | 15.42 | 2.25 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=30d | 15.39 | 2.23 | 23 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=20d | 12.9 | 1.89 | 26 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=20 regime=30d | 12.86 | 1.88 | 26 | 4.82 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=10.0 minatr=0.5 donch=30 regime=0d | 13.49 | 1.68 | 38 | 5.41 | -10.59 | 0.0 | 22 | 12.46 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=20d | 10.0 | 1.78 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.0 tgt=8.0 minatr=0.5 donch=30 regime=30d | 9.97 | 1.77 | 24 | 4.02 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=30d | 17.02 | 1.77 | 38 | 7.16 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=10.0 minatr=0.5 donch=30 regime=30d | 13.89 | 1.98 | 21 | 5.94 | 0.0 | 0.0 | 0 | 0.0 |
| breakout stop=1.5 tgt=8.0 minatr=0.4 donch=30 regime=0d | 16.74 | 1.52 | 57 | 7.16 | -8.61 | 0.46 | 28 | 8.97 |

## Verdict

KEEP current params: no train-best config beat them out of sample with >= 6 trades and PF > 1.1.
