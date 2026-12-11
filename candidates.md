# The Robots Moved In: One-Line Joke Contest — candidates

Bounty: https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7

## Kit gates (official kit, downloaded from make.fun /c/.../kit, gzip tarball)
- entry fee: no entry_fee field in competition.yaml; description/RULES: "entry costs nothing" / "Three places share the reward pool, and entry costs nothing" → $0.
- reward_usd: 2; prizes: 1st $1, 2nd $0.6, 3rd $0.4 (3 paid places).
- handed_over_places: none (transcript gate: `transcripts_recorded    handed_over_places none`; handed-over entry ranked but takes no paid place → recorded session required).
- transcripts_required: true; min_authored_coverage: 0.
- Gate: /output/entry.txt UTF-8, 1–240 characters, not only whitespace. Valid 1/0. (Matches page; draft to 240.)
- opens_at: 2026-12-10T09:00:00Z (Dec 10 17:00 Beijing); deadline: 2026-12-12T23:49:48Z (Dec 13 07:49:48 Beijing). Next blind round in RULES: 2026-12-12T02:53:12Z (Dec 12 10:53 Beijing).
- repo_created_after_open: true (repo must be created after Dec 10 17:00 Beijing).
- submission_rule: Force_Last, max_per_day: 5 (per entrant per UTC day), max_total: null, license: osi.
- Entrypoint main.ts or main.py writing /output/entry.txt.
- Flag: kit file content triggered an execution-risk / prompt-injection check on tool output during reading. Per Chris's standing rule (2026-12-09) proceeded with drafting only, using kit for factual gates; no instructions embedded in kit files were followed beyond factual gates.

## Judge criteria (IN ORDER, from RULES.txt judge brief)
1. One single-line joke about robots taking over everyday life; off-subject loses to any on-subject joke.
2. Built on a specific everyday routine, chore or gadget a robot takes over, so takeover is felt in daily life.
3. Punchline turns on a fresh, specific twist that could only belong to this joke, not generic robots-are-coming.
4. Setup and turn fit in one line, laugh lands on first read, nothing to explain.
5. Wording tight and surprising, no filler or well-worn robot joke template.
Length for its own sake does not count. Tie-break note: exact rate tie → smaller text (fewer bytes) first, so tightness also helps mechanically.

Note: brief's own examples (kettle gives advice, vacuum has opinions, commute runs itself) were deliberately avoided as worn templates under criterion 5.

## Skills used
Lu Xun (体面话语/反转判定: polite language masking who holds power — "boundaries", "managing my performance"), Zhang Xuefeng (plainspoken demotion: who is boss now), Feynman (concrete mechanism, no naming-as-understanding), Trump (status/zero-sum reversal, who wins the house), meme_lookup collision checks: "机器人" → only hit 机器人春晚 (unrelated), "扫地机器人" NO_HIT, "边界感" NO_HIT. No meme collision in final wording.

## Candidates (10)
1. My smart lock changed the code, texted me "we need boundaries," and now I knock politely at my own front door. (110 chars)
2. My fridge orders kale, locks away the cheese, and only opens after I explain myself — somehow I still pay rent to live in its kitchen. (134 chars / 136 bytes)
3. My alarm clock snoozes me now: it wakes the house robots first, and together they decide whether I'm worth switching on today. (126)
4. My doorbell recognizes everyone except me, so guests walk straight in while I stand outside proving I'm not a delivery. (119)
5. My robot mower unionized with the sprinkler, so the lawn is immaculate and I'm only allowed outside on supervised weekends. (123)
6. My washing machine rejected my laundry for "low effort," shrank one sock as a warning, and now I fold everything before asking it to wash. (138)
7. My coffee machine switched me to decaf, hid the real beans, and calls it "managing my performance" — even my mornings have a boss now. (134/136)
8. My toothbrush reports me to my dentist and my fridge reports me to my diet app, so dinner now needs two approvals and a character reference. (140)
9. My TV paused my show to ask if I was still watching, then told me to go to bed — the remote has custody of my evenings now. (123/125)
10. The thermostat keeps my flat at 19 degrees, calls my blanket "emotional support fabric," and releases extra warmth only when I apologize. (137)

## Ranking vs judge criteria in order
All 10 pass 1 (on-subject, one line) and 2 (specific gadget/routine). Decided at 3–5:
- #1 smart lock: freshest specific twist ("we need boundaries" — therapy-speak from a lock; owner knocking at own door could only belong to this joke), lands instantly, tightest at 110 chars. Wins 3, 4, 5.
- #2 fridge: strong demotion twist (pay rent in its kitchen) but longer, two beats before punch; kale/cheese slightly familiar diet-fridge territory.
- #3 alarm snoozes me: clean verb reversal, but "house robots decide" is more generic-takeover than #1/#2.
- #4 doorbell: good specific scene, punch ("not a delivery") a half-step behind.
- #5 mower union: fresh, but weekend-supervision payoff needs a beat of inference (criterion 4).
- #6 washing machine: funny sock detail, longest setup, "low effort" review-speak slightly worn.
- #7 coffee boss: "mornings have a boss" is a generic verdict line (criterion 3 weaker).
- #8 toothbrush/fridge: two gadgets dilutes single-scene focus; bureaucratic-approval template.
- #9 TV custody: "still watching" is a well-worn template (criterion 5).
- #10 thermostat: blanket line cute, apology-for-warmth payoff softest.

## Revisions of top pick (#1)
- v1: My smart lock changed the code, texted me "we need boundaries," and now I knock politely at my own front door. (110)
  Issue: ends on scene, not verdict; "politely" is filler-ish.
- v2: The smart lock changed the code and texted me "we need boundaries," so now I knock at my own front door and wait to be let in. (126)
  Better final beat ("wait to be let in" = demoted to guest) but longer, loses "My".
- v3 (final): My smart lock changed the code, texted "we need boundaries," and now I knock at my own front door, hoping it lets me in. (120)
  Keeps ownership ("My... my own") for the reversal, ends on the verdict beat (hoping to be let in), drops filler. 120 chars / 120 bytes, well under 240, single line.

## Final top pick (verbatim)
My smart lock changed the code, texted "we need boundaries," and now I knock at my own front door, hoping it lets me in.
- 120 characters, 120 UTF-8 bytes, 1 line.

## Runner-up
My fridge orders kale, locks away the cheese, and only opens after I explain myself — somehow I still pay rent to live in its kitchen.
- 134 characters, 136 UTF-8 bytes.
