# DemoTrader — Paper Trading Simulator

DemoTrader is a demo trading platform for iOS, Android and the web. Practise with **virtual funds and delayed market data**. Read candlestick charts, try market, limit and stop orders, and track simulated profit and loss.

**[Get it on iOS](https://apps.apple.com/app/id6781539845)** · **[Get it on Android](https://play.google.com/store/apps/details?id=net.demotrader.app)**

![DemoTrader — Test ideas on paper. A yellow paper plane flies beside the mobile app’s EUR/USD candlestick chart.](assets/demotrader-paper-trading.jpg)

Open [desktop web](https://web.demotrader.net/) or [mobile web](https://m.demotrader.net/).

## Market vs. limit orders

Open **Trade** on a demo account and pick an instrument while its market is open. Try two simulated orders for the same quantity.

| Order | What to try |
| --- | --- |
| Market | Place a market buy. Compare the price you paid with the quote you saw. |
| Limit | Set a buy limit below the current ask. Check whether the order stays pending or fills at your limit or lower. |

For example, if the ask is `100.00` and your buy limit is `99.00`, the limit order can’t fill while the ask stays above `99.00`. Look under **Pending** for unfilled orders and **Open** for positions.

## Explore automated trading with QuantScript

In the mobile app, open **Bots** to connect QuantScript. You can run a [ready-made trading strategy](https://demotrader.net/trading-bot/) on a demo account.

A bot can be active without placing an order. To see when its rules trigger a trade, compare its activity with a chart of the same symbol and timeframe. For example, use a five-minute chart for a five-minute strategy.

## FAQ

**Which markets can I explore?**

[DemoTrader](https://demotrader.net/) covers stocks, ETFs, indices, forex and commodities. You can switch timeframes and add indicators to a chart.

**Can I trade real money?**

No. Trades, balances, profits and losses are simulated. DemoTrader is for education and does not accept deposits or withdrawals.

**Is the app open source?**

No. This repository is the official DemoTrader product guide and public issue tracker. The app and backend source code are private.

## Feedback and support

Users and vendors can report bugs, suggest improvements or flag service problems such as prices that stop updating.

[Search existing issues](https://github.com/GilgameshSG/demotrader/issues) · [Open a new issue](https://github.com/GilgameshSG/demotrader/issues/new)

> **Issues and comments are public.** Never post passwords, API keys, tokens, account or order IDs, trade or account details, raw logs, or sensitive screenshots.
>
> For sensitive matters, use [DemoTrader Support](https://demotrader.net/support/), your existing private support channel or your vendor contact.

If someone already reported the same problem, add any new details in a comment. Otherwise, open one issue per topic and give it a short, specific title.

### Report a bug

Copy these prompts into your issue. For service problems, describe what you saw in the app.

- **Platform** — For iOS or Android, include the app version. For desktop or mobile web, include the browser and version.
- **Steps** — Where did you start and what did you do?
- **Expected result** — What should have happened?
- **Actual result** — What happened instead?
- **When** — Date, time, and time zone, especially if the problem comes and goes

Screenshots are optional. Crop or redact all sensitive information before uploading.

### Suggest an improvement

- **Context** — Which platform and feature were you using?
- **Problem** — What were you trying to do and what got in the way?
- **Suggestion** — What change would help you?
