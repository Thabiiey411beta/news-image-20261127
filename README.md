# The World — Friday 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/Thabiiey411beta/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/Thabiiey411beta/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

One image summing up the world's news of **Friday 27 November 2026**, built
for the make.fun bounty
[news-image-20261127](https://make.fun/bounty/news-image-20261127), using the
winner-style template (45 dated, sourced, verification-labelled stories).

## What the page shows

- **Lead — Missiles hit Kyiv mall:** Russia fires ballistic missiles and 113
  drones at Ukraine overnight; 7 wounded, a shopping centre hit.
- **Wellington — NZ hung parliament:** final official results leave the
  coalition one seat short of a majority; Opportunity's 7 seats hold the
  balance.
- **Paris — AFP hacked:** a cyberattack takes AFP's content platform offline
  from 00:30 GMT; no attribution yet.
- **Ottawa — Bill 21 upheld:** Canada's Supreme Court largely upholds
  Quebec's religious-symbols ban, with one exception for lawmakers.
- **Sport — Davis Cup:** Musetti wins singles and doubles as Italy edge
  Czechia 2-1 into a fourth straight final; Antonelli tops both Qatar GP
  practices; Pakistan A reach the Rising Stars final.
- **Markets — S&P 500 7,297 (+1.6%):** Nasdaq 24,130 (+2.3%), Nikkei 58,711
  (+2.1%), Bitcoin $61,618 (+1.7%), gold $3,650 (+2.3%) in the half-day
  session after Thanksgiving.

## How it was built

- `stories.json` — all 45 stories, researched from named outlets on the day,
  each with a place, region, source and verification label (CONFIRMED /
  OFFICIAL / REPORTED / CLAIM). The date-check strip names the stories left
  out because they happened on an earlier day. Number changes are real
  day closes; no trend series is shown because no verified 7-point series
  was available — a fabricated sparkline is worse than none.
- `entry.png` — the 1024×1024 front page, rendered from `stories.json`
  with the template renderer (build-time tool, not shipped here).
- `main.ts` — ships `entry.png` byte-for-byte, with PNG-magic, 1 MiB and
  1024×1024 IHDR guards plus an IEND-trailer check.

## Verify

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
