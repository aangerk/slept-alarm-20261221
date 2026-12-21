# Funniest Excuse for Sleeping Through Your Alarm

[![make.fun · u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c/aangerk/slept-alarm-20261221/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c/aangerk/slept-alarm-20261221/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c)

One half-asleep excuse line for sleeping through an alarm. See the
bounty:
https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-excuse-for-sleeping-26d6140c

## The entry (125 characters)

> Sorry—I heard the 6:30 alarm, was up 11 whole seconds, sat down 'just to put socks on,' and woke at 8:04 wearing exactly one.

## Why this line

- **Half-asleep voice:** opens with a blurted "Sorry—" and a defensive
  claim of technically having been up, the way the excuse would
  actually be muttered.
- **Concrete specifics:** up at 6:30 for exactly 11 seconds, back
  awake at 8:04 — 94 minutes lost to sitting down, with the
  arithmetic shown rather than a stock dead-phone story.
- **Believable detail, visual payoff:** "just to put socks on" is the
  fatal sit-down everyone recognises, and waking wearing exactly one
  sock proves the lie and lands the laugh in the last three words.

## The program (`main.ts`)

Writes the entry above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no
network, no randomness, no clock — fully deterministic, with a
self-check that the entry is one line of 1–139 characters (125, or
126 with the trailing newline, inside the 1–140 gate) and that its
concrete details are present.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 125 characters (126 with the trailing newline), inside
  the 1–140 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
