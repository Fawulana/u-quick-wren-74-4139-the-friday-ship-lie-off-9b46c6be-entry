# The Friday Ship Lie-Off

[![make.fun · u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/Fawulana/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be-entry/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/Fawulana/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be-entry/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)

One line, 140 characters or fewer: the most convincing lie a developer tells themselves right before shipping on a Friday — the one that gets the button pushed. The lie here reframes the reckless Friday deploy as the *safe* move: a whole empty weekend to fix it in secret is the safety net.

## Run

```sh
python3 main.py
```

Writes the line to `/output/entry.txt` (no trailing newline). Deterministic, offline, Python 3.13 stdlib only. If the write fails (e.g. a read-only filesystem), the program still exits 0.
