# Stock Portfolio widget for the Claude iPhone app

A Home Screen and Lock Screen widget that shows what your shares are worth, how the stock is trading right now, and — in two plain sentences written by Claude — **why it is moving today**.

It is built for the widget feature of the [Claude](https://claude.ai) iPhone app: Claude runs the widget's JavaScript on your phone and draws it natively. Change four settings and it works for any US-listed stock.

| Small and medium | Large: why it moves |
|---|---|
| ![Small and medium widgets](screenshots/small-and-medium.png) | ![Large widget with the recap](screenshots/large-why-it-moves.png) |

*Screenshots use made-up prices and headlines.*

## What it shows

- **Your holding's value** in US dollars and in a second currency (euros by default), at the live exchange rate.
- **A price line**: today's live line against yesterday's close (dashed) while the market trades, otherwise the last month.
- **Today's open, low and high** (large size).
- **The market status** under Nasdaq's 23-hours-a-day schedule (from December 6, 2026): Overnight, Pre-market, Market live, After-hours or Closed, with a live countdown to the opening bell, the close or the reopening. US market holidays and early closes are built in through 2027.
- **The pre-market and after-hours move**, like Apple's Stocks widget.
- **Why it moves**: Claude reads the day's numbers and the latest headlines and writes a short recap, followed only by the stories behind the move. Tap a story to open it.

Sizes: small, medium (tap the newspaper icon for "Why it moves"), large, and three Lock Screen styles.

## Set it up

You need an iPhone or iPad on iOS 26.4 or later and the newest Claude app with widgets available on your account.

1. Download [`src/widget.js`](src/widget.js) and [`src/widget.json`](src/widget.json).
2. Open the top of `widget.js` and change the settings:
   ```js
   const SYMBOL = "AAPL";   // the stock's ticker on Yahoo Finance
   const COMPANY = "Apple"; // its name, as the widget writes it
   const SHARES = 100;      // how many shares you own
   const HOME = "EUR";      // your second currency (EUR, GBP, CHF...)
   ```
   Or skip this step and tell Claude your numbers in step 3.
3. In the Claude app on your iPhone, start a new chat, attach both files and write something like: *"Make this into my Home Screen widget. Use MSFT, Microsoft, 50 shares, GBP."*
4. Claude builds the widget in that chat. Add it to your Home Screen: touch and hold an empty spot, tap Edit, then Add Widget, choose Claude, then pick this widget.

## How it works

- Prices, intraday data, the exchange rate, the Nasdaq Composite and news come from Yahoo Finance every 15 minutes or so. iOS decides the exact timing, so expect 15 to 60 minutes; the refresh button (↻) loads right away.
- The "Why it moves" recap is one question to Claude. The widget only asks for a new recap when there is a new set of headlines or a new trading session, and at most once an hour, so usually a handful of times a day and never more than about 24.
- The session names and countdowns follow the clock on their own between refreshes.

## Good to know

- **Not financial advice.** The recap explains the news; it does not tell you what to do.
- **Unofficial data.** Yahoo Finance's endpoints are free but not an official API. They can change or stop working without notice, and prices may be delayed.
- **Overnight trades.** It is not certain that Yahoo's feed includes Nasdaq's new overnight session; if it doesn't, the widget shows the status and countdown without a move.
- **Claude usage.** Each recap counts toward the Claude plan of whoever installs the widget.
- **Privacy.** Your number of shares stays on your phone. Claude only receives the ticker, the day's % moves and public headlines.
- **US stocks only.** The market hours, holidays and early closes are Nasdaq's. Holidays are listed through 2027 and need updating after that. On early-close days, after-hours is assumed to run until 8 PM New York time.

## License

[MIT](LICENSE)
