# Getting it into MetaTrader

Multi Symbol Strategy Workshop is a MetaTrader **expert advisor** (an automated trading program), not an indicator. It opens, manages and closes real trades on the account it runs on. It is a paid product on the MQL5 Market, with one product per platform: [MT5](https://www.mql5.com/en/market/product/216774) and [MT4](https://www.mql5.com/en/market/product/216775).

## Install

The user buys or rents and installs it from the listing, signed in with their MQL5 account, or from the terminal's own Market tab. Once installed it shows under **Navigator > Expert Advisors > Market** (`Ctrl+N` opens the Navigator). You cannot buy or install it for them.

## Put the files in place

The expert reads its strategy and rule files from the terminal's data directory, not from the install directory.

1. Ask the user to open **File > Open Data Folder** in the terminal they trade in and paste the path from the file explorer's address bar. Never guess it: one computer often has several terminals, each with its own data directory under `...\MetaQuotes\Terminal\<long id>\`. The directory holds `MQL5` on MT5 and `MQL4` on MT4.
2. If you can write to that path from where you run (the same computer, or the Wine prefix of a terminal on Linux or macOS, `drive_c/users/<user>/AppData/Roaming/MetaQuotes/Terminal/<id>/`), write the files yourself under `MQL5\Files\MultiSymbolStrategyWorkshop\` (`MQL4\...` on MT4), into `Strategies`, `Signals`, `Levels` and `Exits`, creating missing directories. Read each file back and parse the JSON.
3. Otherwise give the user each file in its own code block with its exact name and directory, and these steps:
   1. In the data directory, open `MQL5` (`MQL4` on MT4), then `Files`, then `MultiSymbolStrategyWorkshop`, then the file's directory (`Strategies`, `Signals`, `Levels` or `Exits`). Create a directory that is missing, with exactly that name.
   2. Open Notepad, paste the file's content, and pick **File > Save as**.
   3. Set **Save as type** to **All files (\*.\*)** and **Encoding** to **UTF-8**, type the exact name with its extension, such as `SMA cross.json` or `Two daily ATR.txt`, and save.
   4. Windows hides extensions by default, so check the file is not saved as `....json.txt` or `....txt.txt`.

## Run it

1. Drag **Multi Symbol Strategy Workshop** from **Navigator > Expert Advisors > Market** onto one chart, any symbol: one copy trades every symbol its strategy names. Press OK. A new copy starts Off and places no trades.
2. The expert reads new and changed files within 2 seconds. On its panel, open **Settings > Strategy** and pick the strategy by name. The panel says in red why a setup cannot trade, such as a symbol the broker does not have.
3. Test it in the Strategy Tester first (see the tester steps in [Strategy files](strategy-files.md#check-in-metatrader)).
4. Turning it On is the user's decision, never yours: the title bar's dropdown, On. It also needs automatic trading allowed: the toolbar's **Algo Trading** button on MT5 (**AutoTrading** on MT4 and older MT5 builds), and the expert's own permission on the **Common** tab of its settings. The panel turns amber and says so when the button is off. Recommend a demo account first.
