# png-squeeze-01

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/endog-ai/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/endog-ai/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG optimizer for make.fun's "Squeeze screenshots into the smallest PNG" bounty ($100 USDC). One program, `main.ts`, reads each screenshot at `/input/<id>/image.png` and writes the same pixels back at `/output/<id>/image.png` in as few bytes as possible, losslessly and deterministically.

How it squeezes:

- **Colour-type reduction per image** — a palette (transparent entries first) when the image holds at most 256 colours, grey or grey+alpha when every pixel is grey, RGB or RGBA otherwise, with a tRNS key when a single fully-transparent value can stand in for an alpha channel.
- **Per-row filter choice** — every row gets the filter (None, Sub, Up, Average, Paeth) that compresses best: fixed per image, the minimum-sum heuristic, the fewest-distinct-pairs heuristic, or brute force (each filter trial-compressed by zlib after the 32 KiB written before it).
- **A purpose-built deflate** — LZ77 with deep hash chains and lazy matching, iterated dynamic Huffman tables and block splitting, written from scratch on Node's built-ins; the smallest of its stream and zlib level 9 under several strategies wins. Every stream is verified by inflating it back to the exact filtered bytes before it is used.

## Run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` for every instance id and writes `/output/<id>/image.png`, creating the output directories itself. It needs only Node 22 and no dependencies, no network, and finishes a set of 8 screenshots well inside 60 seconds.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)</sub>
