# Fastest Top-10 Word Counter

make.fun bounty entry: **Fastest Top-10 Word Counter** (`u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4`).

`main.ts` (Node.js 22, standard library only) reads the single text file in
`/input/<id>.in` and writes the 10 most frequent words with their counts to
`/output/<id>.out`, one `<word> <count>` line each, sorted by count (highest
first), ties by word in byte order. A word is a maximal run of ASCII letters;
every other byte separates words. Words are compared case-insensitively and
printed in lower case. Fewer than 10 distinct words: all of them are printed;
no words: the output is empty.

## How it is fast

This is a speed bounty: among entries that pass every hidden test, the least
CPU time wins. The program is shaped for that:

- **One byte scan** over the input `Buffer` with 256-entry letter/lowercase
  tables; each word is case-folded into a small scratch buffer and turned
  into a string exactly once, as the `Map<string, number>` key.
- **No full sort**: the top 10 are kept by insertion into a 10-slot sorted
  list, instead of sorting all distinct words (up to 250,000 in the hidden
  tests).
- A second implementation pass was measured and **rejected on evidence**: slicing
  all-lowercase words straight out of the input buffer was slower on 4 of 5
  synthetic cases — the extra per-byte branches cost more than the scratch
  copy saved. The insertion top-10 change alone cut the 250k-distinct-word
  case from ~398 ms to ~254 ms.

## Verification

- All 6 public examples in the kit pass byte-for-byte against the references.
- 5 synthetic inputs mimicking the hidden tests (5 MiB natural text, 1.4 MiB
  with 250,000 distinct words, 1 MiB dense non-ASCII, 3 MiB random words,
  1 MiB all-mixed-case text) all match an independent slow reference
  implementation, and two runs on each produce byte-identical output.
- Median wall time per case on this machine (including ~115 ms Node startup,
  which the grader's null-entry control nets out): 5 MiB natural text
  ~319 ms, 250k distinct words ~251 ms, 3 MiB random words ~260 ms,
  1 MiB mixed-case ~170 ms, 1 MiB non-ASCII ~227 ms — far inside every
  hidden-test time cap (0.625 s–2.4 s).

Run it locally the way the grader does:

```
mkdir -p out && MAKEFUN_INPUT_DIR=input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.

[![competition](https://make.fun/badge/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4/competition.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4)
[![rank](https://make.fun/badge/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4/rank.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4)
[![reward](https://make.fun/badge/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4/reward.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4)
