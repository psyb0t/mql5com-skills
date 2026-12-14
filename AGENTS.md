# mql5com-skills

This repository contains assistant skills for the MetaTrader Workshop products on the MQL5 Market. The skills live in `.agents/skills/` and ship with their own public references and examples.

The Claude Code and Codex plugin manifests live under `.agents/`. Keep their names and versions in sync. Keep skill documentation tied to the Market edition and its public guides. Test examples against the product or state in the skill which checks require access to MetaTrader.

Each skill covers one published MQL5 Market product. Include its MT4 and MT5 listings, installation and setup steps, and direct links to the public articles for the rules the product uses. Explain when the user has to act in MetaTrader and when the assistant can write the files.

The version tag workflow publishes the three Workshop product skills to ClawHub. Keep the workflow allowlist explicit.
