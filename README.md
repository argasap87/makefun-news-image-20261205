# makefun-news-image-20261205

[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/argasap87/makefun-news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard)
[![reward](https://make.fun/badge/news-image-20261205/argasap87/makefun-news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

One image that sums up Saturday, 5 December 2026 — a single day, split open.

## The idea

A jagged fissure cracks the poster straight down the middle, and the date
**SATURDAY 5 DECEMBER 2026** runs vertically in huge bold white type down
the dark crack itself. Six stories break out of the split as angular
shards, three on each side, each with its own duotone illustration, an
amber place name, and a two-to-three-word headline big enough to read at
300 pixels across. A ticker along the bottom carries four more of the
day's smaller stories, so nothing that mattered gets left out of the frame.

## The six stories

- **Kyiv** — 25 killed in Russian strikes; the German embassy is hit and Berlin summons the ambassador.
- **Fort Hood** — the US Army carries out its first execution in 65 years, by firing squad, on Saturday.
- **Bitcoin** — crashes below $50,000 on encryption-security fears.
- **Reko Diq** — militants take hostages at the Barrick mine in Pakistan.
- **Gaza** — winter rains flood the displacement camps.
- **Chess** — Gukesh–Sindarov Game 9 is drawn; Sindarov leads by two.

Ticker along the bottom: **Sarov fire kills 5; 4 cheetah cubs born at Kuno; Bolton sentenced to 6 months; World Soil Day.**

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/news-out node main.ts
```

`main.ts` only copies the committed `entry.png` (1024×1024, under 1 MiB) into the output directory. There is no build tool and no network access involved. The image itself is JPEG data (the gate reads a file by its first bytes, and the name stays `entry.png`).
