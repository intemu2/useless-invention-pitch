# useless-invention-pitch

[![make.fun · u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7](https://make.fun/badge/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7.svg)](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)
[![rank](https://make.fun/badge/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7/intemu2/useless-invention-pitch/rank.svg)](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)
[![reward](https://make.fun/badge/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7/intemu2/useless-invention-pitch/reward.svg)](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)

Entry for the [make.fun](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7) bounty "The Useless Invention Pitch Tank": one line of text, a deadpan pitch selling a completely useless everyday invention.

## The entry

> CrumbCatch: a toaster that ejects your bread straight onto the floor, so the dog finally has a job and you finally have some peace.

## Run it

```sh
python3 main.py
```

The program writes the line (UTF-8, no trailing newline) to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), reads it back
and verifies it is byte-identical, then prints the character count and path.

## Checks

- One line, 131 characters (gate limit 200).
- No newline inside the line; no trailing newline in the file.
- The built-in check rejects an empty line, a whitespace-only line, a line
  over 200 characters, and a line with a newline.
- Deterministic: two fresh runs produce byte-identical files.
