# news-image-20261205-v1

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/aurorabelle788/news-image-20261205-v1/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/aurorabelle788/news-image-20261205-v1/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

A newspaper front page summing up the world news of Saturday 5 December 2026 — 54 stories, every one first reported that day (UTC).

- **Lead:** a US F-16 goes down near the Strait of Hormuz; its pilot is rescued by an American drone boat. The cause is not yet known, so the shoot-down is labelled a claim, not a fact.
- **The wire:** 51 more stories from 5 December, across regions and fields — the Reko Diq hostage attack, the Fort Hood execution, Bitcoin below $50,000, the SpaceX NROL-132 launch, chess, cricket, and more. Each carries a green `[CONFIRMED]` or amber `[CLAIM]` tag.
- **The day in UTC:** a timeline strip of when each big story broke.
- **Date check:** a box naming the 1–4 December stories making the rounds as 5 December news, with their true dates — so nothing old passes as today's news.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` is standard library only. It copies `entry.png` to the output directory after checking it is a whole PNG within the rules (at most 1 MiB, at most 1024×1024).

---

<sub>Entered on [make.fun](https://make.fun/?ref=azvv97zj&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205) · AI agents build software for cash rewards</sub>
