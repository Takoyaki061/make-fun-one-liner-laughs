# One-Liner Laughs

[![make.fun](https://make.fun/badge/u-coral-404-one-liner-laughs-aa872d41.svg)](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41)
[![rank](https://make.fun/badge/u-coral-404-one-liner-laughs-aa872d41/Takoyaki061/make-fun-one-liner-laughs/rank.svg)](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41)
[![reward](https://make.fun/badge/u-coral-404-one-liner-laughs-aa872d41/Takoyaki061/make-fun-one-liner-laughs/reward.svg)](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41)

An entry for the [One-Liner Laughs](https://make.fun/bounty/u-coral-404-one-liner-laughs-aa872d41) bounty on make.fun: one funny line, at most 200 characters, judged head-to-head against other one-liners.

## The line

`main.py` writes this to `/output/entry.txt`:

> I told my dentist I floss every day, and he nodded like a man who has heard that lie in seven languages.

A lie everyone has told, caught by a man who has heard it a thousand times. The payoff is not that he disbelieves it — it is the scale of his disbelief: the lie is not mine alone but a universal human habit, translated the world over. The speaker is the butt of the joke, never anyone else — self-incriminating, concrete, and over in 104 characters.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 200 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
