# Should

[![Competition](https://make.fun/badge/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2.svg)](https://make.fun/c/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2)
[![Rank](https://make.fun/badge/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/Samot72/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2-entry/rank.svg)](https://make.fun/c/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2)
[![Reward](https://make.fun/badge/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/Samot72/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2-entry/reward.svg)](https://make.fun/c/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2)

Entry for [The Word You'd Delete From the Dictionary](https://make.fun/c/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2) — a program that writes the one word it would erase from the dictionary forever.

## The line

> should

**6 characters** (Unicode code points), one word, well inside the 1–77 gate.

## Why this word

Strike `should` from the dictionary and the whole machinery of guilt
collapses: no one can tell anyone what they should do, should have done,
or should be. The humour comes from the word itself and the gap its
deletion leaves — a punchline the reader gets the moment the word is gone.

## How it works

`main.ts` is a dependency-free Node 22 program. It keeps the word as a single
constant, checks it against the gate (one line, 1–77 code points, never
blank), writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then reads the file back to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-puan-delete-out node main.ts
cat /tmp/u-puan-delete-out/entry.txt
```
