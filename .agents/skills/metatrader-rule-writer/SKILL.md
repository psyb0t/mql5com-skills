---
name: "metatrader-rule-writer"
description: "Writes and reviews rule expressions for the MetaTrader Workshop indicators and expert advisor. Use for a single signal, level, exit condition or cross-symbol filter."
---

# MetaTrader Workshop rule authoring

Write or diagnose one rule for Multi Timeframe Signal Workshop (an indicator that marks and alerts), Market Scanner Workshop (an indicator that scans many symbols) or Multi Symbol Strategy Workshop (an expert advisor that trades). [Getting it into MetaTrader](references/metatrader-setup.md) says which is which and what you do and what the user does to get a rule running. For a whole strategy with sizing and setups, use `metatrader-multi-symbol-strategy-workshop` if installed.

1. Identify the program, MT4 or MT5 edition and rule role. If the Workshop is not installed, send the user to its [MQL5 Market listing](references/metatrader-setup.md) to install it. Restate the expected result in plain English, including comparison, direction, timeframe and symbol. Ask whether a threshold must be crossed or simply exceeded when it changes the result.
2. Read [Workshop guides](references/guides.md) and fetch the guides it names for this rule: the rule language reference, the indicator guide of every indicator the rule reads, and for a Strategy Workshop level or exit the stops, targets, trails and exits guide. Take every field name, flag and default from them. Then read [Rule examples and checks](references/rules.md) before writing the expression. Use an explicit native timeframe when a rule should keep the same meaning on every chart.
3. Deliver the expression and, when requested, the full rule file with its role and [destination](references/rules.md#market-installation-and-file-paths), put in place as [Getting it into MetaTrader](references/metatrader-setup.md#put-a-rule-file-in-place) says. For a signal include its marker. For a stop, target or trail explain which side of entry the numeric result belongs on. For a scanner rule identify the symbol being scanned separately from any fixed symbol the rule reads.
4. Use the target program's rule editor to check the expression if available. Check one case where it fires or resolves and one where it fails or gives no data. Report whether the check used the Workshop or was a review of the expression and file only.
