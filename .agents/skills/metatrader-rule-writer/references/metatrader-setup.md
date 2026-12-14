# Getting it into MetaTrader

Three MetaTrader programs on the MQL5 Market read this rule language:

| Program | Kind | What it does with a rule | Listings | Navigator entry |
| --- | --- | --- | --- | --- |
| Multi Timeframe Signal Workshop (free) | **Indicator** | Marks where a signal fires on the chart and alerts. Never trades | [MT5](https://www.mql5.com/en/market/product/207714), [MT4](https://www.mql5.com/en/market/product/207716) | **Indicators > Market** |
| Market Scanner Workshop (paid) | **Indicator** | Lists the symbols where a signal fires and alerts. Never trades | [MT5](https://www.mql5.com/en/market/product/210286), [MT4](https://www.mql5.com/en/market/product/210295) | **Indicators > Market** |
| Multi Symbol Strategy Workshop (paid) | **Expert advisor** | Opens trades on a signal and manages them with level and exit rules. Places real orders | [MT5](https://www.mql5.com/en/market/product/216774), [MT4](https://www.mql5.com/en/market/product/216775) | **Expert Advisors > Market** |

The user installs the program from its listing, signed in with their MQL5 account, or from the terminal's own Market tab. You cannot buy or install it for them.

## Put a rule file in place

Each program reads its rule files from the terminal's data directory, in its own directory under `MQL5\Files` (`MQL4\Files` on MT4); see [the paths](rules.md#market-installation-and-file-paths). The programs never read each other's files: copy a signal file to each program that should use it.

1. Ask the user to open **File > Open Data Folder** in the terminal they trade in and paste the path from the file explorer's address bar. Never guess it: one computer often has several terminals, each with its own data directory under `...\MetaQuotes\Terminal\<long id>\`.
2. If you can write to that path from where you run (the same computer, or the Wine prefix of a terminal on Linux or macOS, `drive_c/users/<user>/AppData/Roaming/MetaQuotes/Terminal/<id>/`), write the file yourself, creating missing directories, and read it back.
3. Otherwise give the user the file in a code block with its exact name and directory, and these steps: in the data directory open `MQL5` (`MQL4` on MT4), `Files`, then the program's directory, creating any that is missing; open Notepad, paste, **File > Save as**, **Save as type** **All files (\*.\*)**, **Encoding** **UTF-8**, the exact name with `.txt`. Windows hides extensions by default, so check it is not saved as `....txt.txt`.

## Use it

- Multi Timeframe Signal Workshop: drag it onto a chart, then on its panel **+ Signal > Load from file**, pick the signal, **Save**.
- Market Scanner Workshop: on a spare chart (it takes over the whole window), add the signal to a bucket with **Edit > Add signal > Load from file**, or name it in the bucket file.
- Multi Symbol Strategy Workshop: pick the file in a setup's signal, stop, target, trail or exit. The expert starts Off; turning it On, and allowing automatic trading (the toolbar's **Algo Trading** button on MT5, **AutoTrading** on MT4), is the user's decision.

Each program reads a changed file again within a few seconds.
