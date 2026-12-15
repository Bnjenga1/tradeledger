# TradeLedger: Personal Trading Journal

A dark, responsive trading journal configured for Forex, XAUUSD, ICT, RSI divergence and prop-firm account tracking.

## Features
- Dashboard: realised P&L, win rate, profit factor, expectancy, balance and closed-trade drawdown.
- Trade log: instrument, direction, session, strategy, setup, entry, stop, target, dollar risk, lot size, outcome, P&L, R multiple, thesis, notes and screenshot URL.
- Analytics by instrument, strategy and session, plus average winner/loser and best/worst trade.
- Monthly P&L calendar.
- Multiple accounts with editable balance, daily loss, maximum loss, risk and target settings.
- Pre-trade execution checklist.
- JSON backup export/import.
- Responsive desktop and mobile layout.

## Run locally
Download or clone this repository, then open `index.html` in a modern browser. No build step or server is required.

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `tradeledger`.
2. Upload `index.html`, `styles.css`, `app.js` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your site URL will be shown in the Pages section.

## Important data and risk notes
- This version stores data in the browser's local storage on the device and browser where you use it. It does not sync between devices or browsers.
- Export a JSON backup regularly. Clearing browser data can erase the journal.
- Screenshot URL accepts a link; it does not upload image files.
- P&L and risk monitoring use trades you manually record. This is not connected to MT4/MT5 or a prop firm's live dashboard.
- The drawdown shown is a simple peak-to-trough calculation on logged closed trades. Prop firms may use equity-based, intraday, static or trailing drawdown rules. Verify official rules and floating loss in the firm's dashboard.
- Enter realised P&L net of commissions and swaps if you want the journal's figures to match your statement.
- The seeded Maven and FundedNext accounts are editable examples based on previously discussed account parameters. Verify all limits against your current account agreement before relying on them.

## Customisation
Edit `checklistItems` in `app.js` to change the pre-trade checklist. Strategy and instrument dropdowns can be expanded in `index.html`.
