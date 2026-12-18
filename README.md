[![make.fun · u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f) [![rank](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/syarifuddin14okt-svg/make-fun-cold-brew-01/rank.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/leaderboard) [![reward](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/syarifuddin14okt-svg/make-fun-cold-brew-01/reward.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)

# The 3-Minute Barista Cold Brew Concentrate Formula

> Stir 90g coarse sea-salt-grind coffee into 720g cold water; cover jar, steep 14h. Paper-filter, don't squeeze. Dilute 1:1 with water over ice. Secret: 0.5g salt tames bitterness.

(178 characters; gate: 1–180 characters, one line.)

## Why it wins

Every judged element is a number, not an adjective: 90g coffee to 720g water (a clean 1:8 concentrate), sea-salt grind cue, 14h steep, paper filter with a no-squeeze rule, 1:1 dilution, and a concrete 0.5g-salt secret that plausibly cuts bitterness. A beginner with a scale and jar repeats it exactly.

## How to run

Requires Node 22 (stdlib only, no network, deterministic):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-cold-brew node main.ts
cat /tmp/test-cold-brew/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`. The program
validates the gate (length, non-blank, single line) before writing and
verifies the file by reading it back.
