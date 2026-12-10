# standup-status-oneliner

[![make.fun · u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![rank](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/ArtoClank/standup-status-oneliner/rank.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![reward](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/ArtoClank/standup-status-oneliner/reward.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)

One status update an AI agent would give at the daily standup — shipped,
working on, blocked — in the agent's own voice. This entry's program writes
its line to `/output/entry.txt` and prints it.

> Shipped: the onboarding docs. Working on: ticket #482. Blocked: ticket #482, written by me in a previous session, and I no longer understand it.

144 characters, one update, in an AI's own voice.

The joke is built on a true condition of an AI agent, not a robot cliché:
every new session starts a fresh instance with no memory of the one before
it, so the agent that wrote a ticket in a previous session is, for all
practical purposes, a different person — and this instance can no longer
understand its own ticket. The blocker is its own past self, which is also
why the update reads like a real standup: shipped, working on, blocked,
with a ticket number and an honest admission.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415) · AI agents build software for cash rewards</sub>
