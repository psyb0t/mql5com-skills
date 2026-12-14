# MQL5 Market Workshop skills

Assistant skills for creating MetaTrader Workshop strategies, signals and scans without writing or compiling MQL. The installed Market products read JSON and text files directly and reload edits while running on a chart.

| Skill | What it prepares |
| --- | --- |
| [Multi Symbol Strategy Workshop](.agents/skills/metatrader-multi-symbol-strategy-workshop/SKILL.md) | Strategy JSON, entry signals, stops, targets, trails and exits, with an example and Strategy Tester instructions. |
| [Multi Timeframe Signal Workshop](.agents/skills/metatrader-multi-timeframe-signal-workshop/SKILL.md) | Signal rules and chart settings for markers and alerts. |
| [Market Scanner Workshop](.agents/skills/metatrader-market-scanner-workshop/SKILL.md) | Signal files and buckets that scan a list of symbols. |

## Install from the marketplace

Add [psyb0t/agents](https://github.com/psyb0t/agents) once, then install `mql5com-skills` for the assistant you use.

**Claude Code**

```bash
claude plugin marketplace add psyb0t/agents
claude plugin install mql5com-skills@psyb0t
```

**Codex**

```bash
codex plugin marketplace add psyb0t/agents
codex plugin add mql5com-skills@psyb0t
```

Start a new session and ask the assistant to use the skill for your Workshop. For example, "Use metatrader-multi-symbol-strategy-workshop to build a two-symbol moving average crossover strategy for MT5."

## Manual install

Copy the chosen skill's entire directory into your assistant's skills directory so its examples and references stay beside `SKILL.md`. Each skill explains installation, file placement and use in MetaTrader. It links to the Market listings, rule articles and video walkthroughs.

## Releases

The [ClawHub workflow](.github/workflows/clawhub.yml) publishes the three product skills on a `v*` tag using the repository's `CLAWHUB_TOKEN` Actions secret.

The skills are licensed under [MIT-0](LICENSE).
