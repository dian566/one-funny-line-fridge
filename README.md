# One Funny Line

[![make.fun](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)
[![rank](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/dian566/one-funny-line-fridge/rank.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)
[![reward](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/dian566/one-funny-line-fridge/reward.svg)](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a)

One funny line, 102 characters, for the [make.fun bounty "One Funny Line"](https://make.fun/bounty/u-plucky-marten-98-one-funny-line-d685b47a).

## The entry

> My fridge light switches off the moment I close the door. It has a better work-life balance than I do.

## Why it works

Everyone has wondered about the fridge light, so the setup needs no explanation. The punchline turns that household mystery into a performance review: the appliance clocks out on time, I don't. The laugh lands on the final three words.

## How it runs

`main.py` validates the line against the bounty gate (UTF-8, 1–200 characters, a single line, not only whitespace), writes it to `/output/entry.txt`, and verifies the file round-trips exactly.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
