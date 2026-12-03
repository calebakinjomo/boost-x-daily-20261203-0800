# Boost make.fun's newest posts on X

Entry for the make.fun bounty **"Boost make.fun's newest posts on X"** — $100 pot, top 50 share.

[![make.fun](https://make.fun/badge/boost-x-daily-20261203-0800.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800)
[![Rank](https://make.fun/badge/boost-x-daily-20261203-0800/calebakinjomo/boost-x-daily-20261203-0800/rank.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800)
[![Reward](https://make.fun/badge/boost-x-daily-20261203-0800/calebakinjomo/boost-x-daily-20261203-0800/reward.svg)](https://make.fun/bounty/boost-x-daily-20261203-0800)

Bounty page: https://make.fun/bounty/boost-x-daily-20261203-0800

## The entry

Up to 4 posts on X from [@iam_miinato](https://x.com/iam_miinato), each a quote of a
different one of [@makefunai](https://x.com/makefunai)'s newest posts, each carrying
make.fun and the play code `makefun-tundra-canteen-crescent` in its own words. The draft
texts live in `POSTS-DRAFTS.md` (in the build scratch dir); the real post addresses
go in `POSTS.json` once the posts are up.

The four pool posts quoted (all @makefunai's own posts at or above the pool floor
2127714998575321542):

- FULL SEND — Daniel Vassallo's racing game: https://x.com/makefunai/status/2128392855664337310
- Fly Pieter — Pieter Levels' flight sim: https://x.com/makefunai/status/2128330735107137993
- Kleo — AI ghostwriter for LinkedIn: https://x.com/makefunai/status/2128283798706217384
- Felix / Claw Mart — Nat Eliason's agent with its own Stripe account: https://x.com/makefunai/status/2127762996738888175

## How it works

`main.ts` (Node 22, standard library only) reads `POSTS.json` from the repository
root, checks it is a JSON object with a `"posts"` list of 1–4 X post addresses, and
copies it to `/output/POSTS.json`. That is all it has to do — nothing the program
writes is scored; the house reads `POSTS.json` and the posts themselves.

Run it locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
