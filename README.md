[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/herlienn/news-image-entry-3dec/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/herlienn/news-image-entry-3dec/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# News Image — 3 December 2026

Entry for the make.fun bounty: https://make.fun/bounty/news-image-20261203

One image that sums up Thursday 3 December 2026's world news, drawn as a
newspaper broadsheet: a huge serif masthead, 13 illustrated story panels, a
Day in Numbers column, a world map with numbered pins, and an Also-on list.

- **40 stories, 11 regions, 18 fields** — every one from Thursday 3 December 2026.
- Lead stories: Buffett dies at 96, Kim's state visit to Beijing, the House
  votes 419–4 to force out the Epstein files, Russian strikes on Ukraine, the
  UN report on Lebanon, a migrant boat sinking off Mauritania (224 dead),
  India redrawing its parliament, and more.
- Every story carries a credibility tag — OFFICIAL, REPORTED, CLAIM, or
  SOURCES — with a HOW SURE legend and a DATE CHECK strip at the bottom.
- Sources: Reuters, AP, AFP, BBC, Al Jazeera, Bloomberg, WSJ, CNN.
  Sports scores verified against two sources.

## How it is built

`main.ts` (Node 22, standard library only, no network) draws the whole
front page from scratch — its own serif display font and small sans font,
its own drawing primitives, its own PNG encoder — and writes
`/output/entry.png` (1024×1024, under 1 MiB). Two runs are byte-identical.

Run it with:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
