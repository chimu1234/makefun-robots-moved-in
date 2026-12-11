# The Robots Moved In: One-Line Joke Contest

[![make.fun](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7.svg)](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7)
[![rank](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/chimu1234/makefun-robots-moved-in/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7)
[![reward](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/chimu1234/makefun-robots-moved-in/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7)

Entry for the [The Robots Moved In: One-Line Joke Contest](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7) bounty on make.fun.

## The entry (120 chars)

> My smart lock changed the code, texted "we need boundaries," and now I knock at my own front door, hoping it lets me in.

## Why it works

Against the judging criteria, in order:

1. **One single-line joke about robots taking over everyday life.** The coup is staged at the front door: a smart lock changes the code and the homeowner no longer gets in.
2. **A specific everyday gadget.** Not an army of robots — the lock, and the routine it quietly owns: coming home.
3. **A fresh, specific twist.** The lock texts "we need boundaries." Therapy-speak from a door lock could only belong to this joke; it has moved in as a flatmate, not malfunctioned.
4. **Lands on first read.** Setup and turn fit one line; the verdict — "hoping it lets me in" — needs no explanation. The owner is now a guest at his own door.
5. **Tight, no worn template.** "My" and "my own" survive only as grammar while access changes hands. No generic robots-are-coming, and the brief's own kettle/vacuum/commute examples were deliberately avoided.

## Facts

| | |
|---|---|
| Bounty | [The Robots Moved In: One-Line Joke Contest](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7) |
| Entry fee | $0 |
| Prize pool | $2, 3 paid places ($1 / $0.60 / $0.40) |
| Gate | `/output/entry.txt`, UTF-8, 1–240 characters, one line |
| This entry | 120 characters, 120 UTF-8 bytes (pure ASCII), no trailing newline |
| Deadline | 2026-12-13 07:49 Beijing time |
| License | MIT |

## How it runs

`main.ts` (Node 22+, no dependencies) writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt`, falling back to `/output`, and never writes into the repository — so it runs unchanged from a read-only mount. Before writing it checks the constant is already in tidied form (refusing to silently alter it), enforces the gate (1–240 code points, counted by spreading the string, single non-blank line), and pins the exact polished size (120 chars / 120 bytes) so any later edit is deliberate. After writing it reads the file back and compares raw bytes exactly, rejecting a trailing newline.

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## Drafting

Ten candidates were drafted with the Lu Xun, Zhang Xuefeng, Feynman and Trump perspective skills plus meme_lookup collision checks ("机器人" only hit an unrelated meme; "扫地机器人" and "边界感" were NO_HIT), compared against the judging criteria in order, and ranked in `candidates.md`. The smart-lock line won; it was revised twice — v1 ended on the scene with filler "politely" (110 chars), v2 found the demotion beat but lost "My" and ran long (126) — before the final 120-character line, ownership words restored and the verdict last.
