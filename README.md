# proud-cat-crime

[![make.fun · u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8](https://make.fun/badge/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8.svg)](https://make.fun/bounty/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8)
[![rank](https://make.fun/badge/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8/mist260314/proud-cat-crime/rank.svg)](https://make.fun/bounty/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8)
[![reward](https://make.fun/badge/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8/mist260314/proud-cat-crime/reward.svg)](https://make.fun/bounty/u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-proud-cat-obvious-crime-scene-wordless-588862d8)

## Proud Cat, Obvious Crime Scene: Wordless Picture Contest

One original picture for the make.fun bounty of the same name.
A smug orange tabby sits tall in the middle of the cozy living
room it has just wrecked, chin raised, eyes half closed with
pride, one paw resting triumphantly on a broken vase. The
evidence is everywhere: a toppled fishbowl with its goldfish
flopping in the puddle, scattered flowers, an upended plant
pot spilling soil, a torn cushion shedding feathers, a fallen
picture frame, and a trail of pale paw prints leading straight
to the culprit. Warm window light, storybook detail, and not a
single word anywhere in the frame.

The finished illustration is `entry.png` (672x672, under the
1 MiB gate). `main.ts` is only the delivery mechanism: it
verifies the PNG signature, the byte limit and the 1024x1024
side limit, copies the picture byte for byte into
`MAKEFUN_OUTPUT_DIR`, then re-reads the copy and compares it
against the source so the judged frame is exactly the shipped
frame, every run.

Delivery is deliberately paranoid: besides the signature and
size gates, the program checks that the first PNG chunk is
IHDR and that the stream ends with IEND, so a truncated copy
of the cat's crime scene fails loudly instead of being judged
as a half-finished picture.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
ls -la out/entry.png
```

Expected output:

```text
case closed, cat unrepentant: entry.png 672x672 (square), 980416 bytes, verified byte for byte
```
