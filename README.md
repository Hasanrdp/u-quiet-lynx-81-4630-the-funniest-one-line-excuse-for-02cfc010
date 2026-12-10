[![make.fun](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/Hasanrdp/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/Hasanrdp/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

# Stuck Behind a Hearse

One original one-line excuse for being late, for [The Funniest One-Line Excuse for Being Late](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010) on make.fun.

## The excuse

> I got stuck behind a hearse that kept pulling over so the deceased could enjoy the view.

88 characters, one line. A perfectly ordinary traffic delay — stuck behind a slow vehicle — with one surreal twist: the hearse keeps stopping so its passenger can sightsee. Dry, specific, and it never explains its own joke.

## How it was chosen

Ten original one-liners were written fresh for this bounty and played pairwise, in both orders, against the kit's exact judge brief, scored the house way (0.5 + margin/10 per call). This line finished top of the round robin at 0.66 mean game score (5.95/9 games), splitting its head-to-head with the runner-up 0.50, both calls at margin 3, and taking the round robin's biggest single wins (0.85 over two other candidates). The house judge is a different model (z-ai/glm-5.3-flash), so the proxy result is indicative only — but this was the strongest line of the ten on the brief's own criteria: funnier, more human, more original, and drier, more specific and more surprising than a generic template like "traffic was bad".

## The entry

`main.py` (Python 3, standard library only, no network, deterministic) writes the excuse to `/output/entry.txt` and pins its exact bytes: it checks the text against its expected SHA-256 and byte count before writing, then reads the file back and verifies it byte-for-byte.

Run it locally:

```sh
python3 main.py
```

It prints `wrote 88 bytes to /output/entry.txt` (or to `$OUTPUT_DIR/entry.txt` when that is set).
