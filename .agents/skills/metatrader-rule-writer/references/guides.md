# Workshop guides

These public guides on the MQL5 blog are the source of truth for the rule language and for each Workshop. Fetch the guide for each part of the job before writing it. Never guess a field name, a flag, a function or a setting.

| Guide | Read it for |
| --- | --- |
| [Rule language reference](https://www.mql5.com/en/blogs/post/779986) | The language every Workshop rule uses: names (`<timeframe>.<indicator>.<field>`), settings and flags, comparisons, math, functions such as `cross_above`, `within_bars` and `symbol()`, states and events |
| [Price, EMA, SMA, VWAP, Bollinger Bands, Keltner and Donchian channels](https://www.mql5.com/en/blogs/post/783298) | Every setting, line and flag of those indicators |
| [RSI, MFI, Stochastic, Stochastic RSI, CCI, Williams %R, MACD and the Quad Stochastic](https://www.mql5.com/en/blogs/post/783300) | Every setting, line and flag of those indicators |
| [Supertrend, Parabolic SAR, Ichimoku, ADX, ATR, Volume, OBV and the Volume Profile](https://www.mql5.com/en/blogs/post/783299) | Every setting, line and flag of those indicators |
| [Swings, market structure, the trend vote and the Fibonacci retracement](https://www.mql5.com/en/blogs/post/783301) | Every setting, line and flag of those indicators |
| [Fair value gaps, order blocks, support and resistance, supply and demand](https://www.mql5.com/en/blogs/post/783302) | Every setting, line and flag of those zones |
| [Stops, targets, trails and exits](https://www.mql5.com/en/blogs/post/784611) | What only Multi Symbol Strategy Workshop adds: the `position.*` fields, levels (rules that give a price) and exits (rules that give yes or no) |
| [Multi Symbol Strategy Workshop: user guide](https://www.mql5.com/en/blogs/post/784612) | Where its signal, level and exit files go and how a setup picks them |
| [Multi Timeframe Signal Workshop: user guide](https://www.mql5.com/en/blogs/post/779985) | The chart indicator: signal files, groups, the condition editor and alerts |
| [Market Scanner Workshop: user guide](https://www.mql5.com/en/blogs/post/781588) | The scanner: buckets of symbols and signals, signal files, alerts |
| [Market Scanner Workshop: scan examples and bucket files](https://www.mql5.com/en/blogs/post/781589) | Ready-made scans to start from |

The rule language reference covers what all three Workshops share. The `position.*` fields work only in Multi Symbol Strategy Workshop's levels and exits, never in a signal of any Workshop.

For each indicator a rule reads, open its family's guide and take the exact field name, its settings and their defaults from there.
