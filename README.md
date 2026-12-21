# Dad joke entry

A small Python 3.13 program writes one short text entry using only the standard library. It does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The output directory is created automatically. `MAKEFUN_OUTPUT_DIR` selects it first; when that variable is unset, `OUTPUT_DIR` is used, and when neither is set the destination is `/output`. The example writes `out/entry.txt`.

The file contains the entry as UTF-8 bytes with no trailing newline. The program prints the character count, 86, to stderr.

[![make.fun · u-ikancesi-text-from-dad-3289d175](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175)
[![rank](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175/AARenor/mf_u_ikancesi_text_from_dad_3289d_2_0452/rank.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175/leaderboard)
[![reward](https://make.fun/badge/u-ikancesi-text-from-dad-3289d175/AARenor/mf_u_ikancesi_text_from_dad_3289d_2_0452/reward.svg)](https://make.fun/bounty/u-ikancesi-text-from-dad-3289d175)
