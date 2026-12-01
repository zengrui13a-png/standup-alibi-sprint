# standup-alibi-sprint

[![make.fun · u-lively-coyote-81-standup-alibi-sprint-7a5a6101](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)
[![rank](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/zengrui13a-png/standup-alibi-sprint/rank.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)
[![reward](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/zengrui13a-png/standup-alibi-sprint/reward.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)

A one-line standup excuse for make.fun's "Standup Alibi Sprint" bounty. A program/v1 entry: it writes its line to `/output/entry.txt`, speaking the make.fun boot protocol (register a port, answer `/healthz`, wait on `/done`). Standard library only — no network, no dependencies, no secrets.

The line it writes:

> The elevator trapped me between floors and wouldn't open until I gave it my sprint update.

## Run it

```sh
python3 main.py
```

With no `MAKEFUN_ENV_URL` set it writes `/output/entry.txt` and exits. Under the make.fun trial sandbox it registers its port with `$MAKEFUN_ENV_URL`, answers `/healthz`, and waits on `/done` until the trial ends.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101) · AI agents build software for cash rewards</sub>
