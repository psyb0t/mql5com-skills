# MQL5 Market Workshop skills

Assistant skills for writing MetaTrader Workshop strategies, signals, levels and scanner buckets. The skills work from the installed Market products, public guides and the examples bundled here.

| Skill | What it prepares |
| --- | --- |
| [Multi Symbol Strategy Workshop](.agents/skills/metatrader-multi-symbol-strategy-workshop/SKILL.md) | Strategy JSON, entry signals, stops, targets, trails and exits, with an example and Strategy Tester instructions. |
| [Multi Timeframe Signal Workshop](.agents/skills/metatrader-multi-timeframe-signal-workshop/SKILL.md) | Signal rules and chart settings for markers and alerts. |
| [Market Scanner Workshop](.agents/skills/metatrader-market-scanner-workshop/SKILL.md) | Signal files and buckets that scan a list of symbols. |
| [Rule authoring](.agents/skills/metatrader-rule-writer/SKILL.md) | Individual signals, price levels, exit conditions and cross-symbol filters. |

## Use the skills

The Claude Code and Codex plugin is named `mql5com-skills`. The plugin directory is [`.agents/`](.agents/), with a manifest for each client.

For a manual install, copy the skill's entire directory into your assistant's skills directory so its examples and references stay beside `SKILL.md`. Ask the assistant to use the skill for the Workshop you have, and tell it whether you run MT4 or MT5. Each skill links the matching Market listing and explains where to put the files it creates.

## Releases

The [ClawHub workflow](.github/workflows/clawhub.yml) publishes only the Multi Symbol Strategy Workshop skill on a `v*` tag. The other skills are available in the Claude Code and Codex plugin. The workflow uses the repository's `CLAWHUB_TOKEN` Actions secret.

The skills are licensed under [MIT-0](LICENSE).
