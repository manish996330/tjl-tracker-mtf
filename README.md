# TJL Tracker V2: market structure and zones for TradingView

A free, open-source indicator written in Pine Script™ v5. It marks breaks of structure (BOS), draws a zone at the last pullback before each break, and shows trend direction on five timeframes.

It is a charting aid, not a trading system. Its signals have no published test results, so do not assume they make money. Nothing here is financial advice.

## What it does

* **Swing points:** a swing high is confirmed after two down candles in a row, the second closing below the first one's low. A swing low is the mirror image.
* **Break of structure:** a BOS is marked when a candle body moves past the last confirmed swing high or low.
* **Zones (TJL 2 A+):** drawn from the last pullback candle before the break, using its wick plus a small share of its body. The three most recent zones are kept.
* **Zone status:**
  * *Pending:* price has not touched the zone.
  * *Tapped:* price has entered the zone.
  * *Breached:* a candle closed through the far side.
* **Dashboard:** shows the bias for 5M, 15M, 1H, 4H and 1D, plus the latest zone for the chart's own timeframe.
* **Confirmation label:** appears when all five timeframes point the same way.
* **Alerts:** "price approaching a pending zone" and "timeframes aligned". They can be sent to other tools through TradingView's webhook alerts.

## Install

1. Open [TradingView](https://www.tradingview.com/) and then the **Pine Editor**.
2. Copy the code from `src/tjl_tracker_v2.pine` and paste it in.
3. Click **Add to chart**. A 5-minute chart is recommended.

## Settings

| Setting | Default | What it changes |
| :--- | :--- | :--- |
| Structure Lookback Period | 30 | How many candles back to search for a swing high or low |
| Zone Body % | 5.0 | How much of the candle body is added to the wick |
| Show BOS Lines | On | Draws the break lines |
| Show Multi-TF Table | On | Shows the dashboard |
| Alert Distance (pips) | 10 | How close price must be to trigger the zone alert |
| Pip Size | 0.0001 | Set 0.01 for JPY pairs, 0.1 for gold |

## Limits

* Signals on a candle that is still forming can appear and then disappear. This includes the higher-timeframe bias. Wait for the close.
* On charts above 5 minutes, the 5M reading is not reliable.
* The "Show R:R Calculator" setting does nothing yet.

## Credits

The method is based on the TopG Trading Course. This project is an independent implementation and is not endorsed by its authors.

## Contributing

Pull requests are welcome. For larger changes, please open an issue first.

## License

[MIT](LICENSE)
