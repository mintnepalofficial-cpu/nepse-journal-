What It Does
This is a self-hosted, single-file web app that acts as a complete investment journal for NEPSE traders. It was built for personal use — no subscriptions, no ads, no data shared with anyone.
Core Features
Trade Logging

Log BUY, SELL, and DIVIDEND transactions with full details
Paste or drag-and-drop technical analysis chart screenshots directly into each trade entry
Write trade rationale and notes for every decision
Supports two brokers — Broker 58 and Broker 62 — tracked separately

Automatic Cost Calculation

Calculates effective buy rate (total cost per share after all charges)
Calculates effective sell rate (net receivable per share after all deductions)
Charges included: tiered broker commission (0.27%–0.40%), SEBON fee (0.015%), DP charge (Rs. 25 flat)
Capital Gains Tax: Short-term 7.5% / Long-term 5% — applied only on actual profit
Live breakdown updates as you type — see your net profit or loss before confirming any trade

Portfolio Tracking

WACC (Weighted Average effective Cost) calculated automatically as you add buys
Holdings update instantly after every logged sell
Sell entry shows only scripts you currently hold on the selected broker — prevents mistakes
Bonus share auto-adjustment: logging a bonus dividend automatically increases your holding units

Journal

Full filterable trade history — filter by broker, trade type, sector, profit, or loss
Edit any past entry including photos
Print / export to PDF with current filters applied

Analytics

Broker 58 vs Broker 62 return comparison
Win rate with visual progress bar
Average holding period across closed trades
Best and worst performing scripts
Monthly P&L summary table
Sector P&L comparison chart
Period filters: 1M, 3M, 6M, 1Y, All Time

Other

Dark mode and light mode — preference saved
Position sizing calculator with stop-loss based risk sizing
Cash & bank balance tracker for purchasing power
NEPSE Holiday Calendar
Export / Import all data as JSON backup
NEPSE-listed scripts organised by sector (Commercial Banks, Development Banks, Finance, Microfinance, Hydropower, Insurance, Hotels, Manufacturing, Trading, Investment)


Charges Used
ChargeRateBroker Commission0.40% (≤50k) / 0.37% (≤5L) / 0.34% (≤20L) / 0.30% (≤1Cr) / 0.27% (>1Cr)SEBON Fee0.015% of transaction valueDP ChargeRs. 25 per transactionCGT Short-term7.5% on profit (held < 1 year)CGT Long-term5% on profit (held ≥ 1 year)
All rates are editable in the Settings page.

Hosting
The app is hosted on GitHub Pages (free) with Firebase Firestore (free tier) for cross-device data sync.

Any device that opens the URL sees the same data
Firebase free tier: 1 GB storage, 50,000 reads/day — more than sufficient for personal use
No backend server required — pure frontend


Tech Stack

Plain HTML, CSS, JavaScript — single index.html file, no build step
Chart.js for charts
Firebase Firestore for cloud data sync
GitHub Pages for hosting


Data & Privacy

All your trade data is stored in your own Firebase project under your own Google account
No third party has access to your data
You can export a full JSON backup anytime from the Settings page


Local Development
No setup needed. Just open index.html in any browser.
bashgit clone https://github.com/yourusername/nepse-journal
cd nepse-journal
open index.html

License
Personal use only. Not intended for redistribution.
