# The Moon Finally Answers Back

[![make.fun](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1.svg)](https://make.fun/competitions/u-mang-the-moon-finally-answers-back-781a7ec1)
[![Rank](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1/firlifirrizqi/moon-answers-makefun/rank.svg)](https://make.fun/competitions/u-mang-the-moon-finally-answers-back-781a7ec1)
[![Reward](https://make.fun/badge/u-mang-the-moon-finally-answers-back-781a7ec1/firlifirrizqi/moon-answers-makefun/reward.svg)](https://make.fun/competitions/u-mang-the-moon-finally-answers-back-781a7ec1)

A make.fun entry for **The Moon Finally Answers Back**
(`u-mang-the-moon-finally-answers-back-781a7ec1`): exactly one line,
in the Moon's own voice, written to `/output/entry.txt` for the
judge to read cold.

## The line

> Four billion years of wishes, and nobody ever asked how I am. Here's my answer: the tides stay, the howling stops, and no, I won't make them text you back.

155 characters — inside the 1–240 gate.

## How it works

`main.py` (stdlib only) writes the line to `/output/entry.txt`, then
verifies it: single line, character count, the 1–240 gate, UTF-8, and
a byte-identical read-back.

```sh
python3 main.py
```
