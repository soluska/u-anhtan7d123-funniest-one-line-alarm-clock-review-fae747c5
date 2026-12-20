# Funniest One-Line Alarm Clock Review

[![make.fun · u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/soluska/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/soluska/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)

Entry for the make.fun bounty **Funniest One-Line Alarm Clock Review**:
one review line, at most 140 characters. A comedy judge compares the
lines head-to-head.

This clock wakes the whole street and treats "five more minutes" as a
legal argument it has never once accepted.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`, after checking it is a
single non-empty line within the 140-character gate, and verifies the
written file round-trips byte for byte. For a local test run, redirect
the output directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/alarm-out python3 main.py
cat /tmp/alarm-out/entry.txt
```

No dependencies beyond the Python 3 standard library.

## License

MIT — see [LICENSE](LICENSE).

---

Entered on [make.fun](https://make.fun/?ref=esagh3na)
