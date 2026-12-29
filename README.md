# Locked Keys Excuse

A small Python 3.13 program that writes one short excuse to `entry.txt`. It uses only the standard library and makes no network requests.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/` when necessary and writes `out/entry.txt`. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used instead; when both are unset, the destination is `/output`.

The output is UTF-8 encoded and has no trailing newline. The program asserts that the text is between 1 and 280 characters and prints its character count to stderr.

[![make.fun · u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)
[![rank](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/AARenor/mf_u_zbgdsb_your_keys_locked_them_2_0845/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/AARenor/mf_u_zbgdsb_your_keys_locked_them_2_0845/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)
