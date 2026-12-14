# Workshop rule examples and checks

## Market installation and file paths

Check the terminal's Navigator for the Workshop under **Expert Advisors > Market** for Strategy Workshop or **Indicators > Market** for the other two. If it is missing, use the matching listing. The user handles any purchase, sign-in or activation.

| Program | MQL5 Market editions | Directory under `MQL5\Files` or `MQL4\Files` |
| --- | --- | --- |
| Multi Symbol Strategy Workshop (paid) | [MT5](https://www.mql5.com/en/market/product/216774), [MT4](https://www.mql5.com/en/market/product/216775) | `MultiSymbolStrategyWorkshop\Signals` for entries, `MultiSymbolStrategyWorkshop\Levels` for prices, `MultiSymbolStrategyWorkshop\Exits` for conditions |
| Multi Timeframe Signal Workshop (free) | [MT5](https://www.mql5.com/en/market/product/207714), [MT4](https://www.mql5.com/en/market/product/207716) | `MTFSignalWorkshop\Signals` |
| Market Scanner Workshop (paid) | [MT5](https://www.mql5.com/en/market/product/210286), [MT4](https://www.mql5.com/en/market/product/210295) | `MarketScannerWorkshop\Signals` |

Use **File > Open Data Folder** in the target terminal to locate its Files directory. Save each rule as a plain `.txt` file with a distinct name. A rule is available to pick by its filename without the extension. Select it in the strategy setup, chart signal list or scanner bucket that should use it.

## Rule roles

| Role | Result | File content |
| --- | --- | --- |
| Entry or chart signal | True or false | `marker: bullish` or `marker: bearish` before the expression in a signal file. No `position.*` fields. |
| Scanner signal | True or false | Signal format. Include a fixed native timeframe so the scanner has a bar close to check against. Use the bucket's symbols to choose what to scan. |
| Stop, target or trail | A price | Expression with optional `#` comments. Position fields are available in Strategy Workshop. |
| Exit condition | True or false | Expression with optional `#` comments. The strategy JSON controls the action and when to check it. |

## Moving average cross and RSI

```text
marker: bullish

cross_above(D1.sma50.value, D1.sma200.value)
```

`cross_above(a, b)` detects the move from at or below on the preceding closed bar to above on the latest closed bar. `a > b` stays true while the relationship holds. Use `cross_below` for the other direction. The marker sets the arrow and supplies the initial side when picking the signal in Strategy Workshop. Check the setup's saved side separately.

```text
marker: bullish

H4.rsi(14).value < 30 and D1.price.value > D1.ema200.value
```

In `H4.rsi(14).value`, `H4` is the timeframe, `rsi(14)` supplies the period, and `value` selects the numeric line. `Chart` follows the chart timeframe in programs that support it. Use fixed native periods when a rule must behave identically across charts. Check MT4 before choosing an intermediate timeframe such as `H2`.

## Cross-symbol filter

```text
marker: bullish

cross_above(H1.price.value, H1.sma50.value)
and symbol("US500", D1.price.value > D1.sma200.value)
```

The H1 cross reads the current setup, scan or chart symbol. The D1 filter reads the broker's exact name for the index, written here as `US500`. Change it to the name the broker actually offers. The wrapper does not add that symbol to the trade list. Do not nest `symbol()` or put position fields inside it. Check history for the filter symbol as well as the primary symbol.

## Prices and position exits

```text
position.entry - position.side * 2 * D1.atr.value
```

This stop is two daily ATR below a long entry and above a short entry. `position.side` is +1 for long and -1 for short. A target at 2 R is `position.entry + position.side * 2 * position.risk`, where `position.risk` is the price distance to the initial stop. For a break-even exit use `position.profit_r >= 1` as the condition, then choose the break-even action on the setup.

Historical operators such as `bars_ago` and `cross_above` cannot read position fields that have no historical values. Missing history produces no usable result. Even an unused branch of `or` can require data. Check the first relevant bar or trade against the expected values. See the [signal language reference](https://www.mql5.com/en/blogs/post/779986), [scanner examples](https://www.mql5.com/en/blogs/post/781589) and [strategy levels and exits guide](https://www.mql5.com/en/blogs/post/784611).
