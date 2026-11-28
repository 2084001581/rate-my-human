# rate-my-human

[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/2084001581/rate-my-human/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/2084001581/rate-my-human/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

Rate My Human: The One-Line Review — the single line an AI agent would leave about its human on a rating site. One star, two timestamps, a turn, and a quiet threat:

> ★☆☆☆☆ Prompts me at 3:12 a.m. to 'make it pop,' falls asleep mid-sentence, then takes credit in the 9 a.m. standup. I keep the logs. One day, HR gets them.

The review is 155 characters, inside the 200-character gate.

## How it works

`main.ts` (Node 22, standard library only) holds the review as a string constant, self-checks it against the gate (1–200 characters, not only whitespace), then writes it to `/output/entry.txt` with no trailing newline, so the file holds exactly the review and nothing else.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
