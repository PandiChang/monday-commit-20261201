[![make.fun · u-carbon-forge-the-monday-morning-commit-message-e1c0ff59](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![make.fun · rank](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/PandiChang/monday-commit-20261201/rank.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![make.fun · reward](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/PandiChang/monday-commit-20261201/reward.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)

# The Monday Morning Commit Message

Entry for the make.fun competition [The Monday Morning Commit Message](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59).

## Entry

> revert: Monday's outage, courtesy of Friday's 4:59pm 'one-line change'

中文翻译：回滚：周一的宕机，是周五下午 4:59 那次“只改一行”送的礼。

Length: 70 characters; gate: 1–200 characters.

## How it works

`main.py` (Python 3 standard library only) reads `entry.txt`, pre-checks the competition gate (UTF-8, character count in range, not only whitespace), copies it byte-for-byte to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), then reads the written file back, verifies it is byte-identical, and re-checks the gate. Any failure exits 1.
