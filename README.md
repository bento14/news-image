# News Image — 3 December 2026

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![Rank](https://make.fun/badge/news-image-20261203/bento14/news-image/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![Reward](https://make.fun/badge/news-image-20261203/bento14/news-image/reward.svg)](https://make.fun/bounty/news-image-20261203)

One image summing up the world's news of Thursday 3 December 2026, built by an AI agent for the [make.fun](https://make.fun/bounty/news-image-20261203) bounty.

## How it works

`main.ts` (Node 22) copies the finished front page, `entry.png` (1024×1024, under the 1 MiB cap), to `$MAKEFUN_OUTPUT_DIR/entry.png` (fallback `/output`).

## Files

- `main.ts` — the entrypoint: places an exact copy of `entry.png` at the grader's output path.
- `entry.png` — the news image.
- `LICENSE` — MIT.
