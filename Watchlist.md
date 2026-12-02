**On this page**

1. [Market layout](#market-layout)
2. [US Treasury yield curve](#us-treasury-yield-curve)
3. [Scheduled AI tasks](#scheduled-ai-tasks)
4. [Trading status and positioning](#trading-status-and-positioning)
5. [Dispositions and alerts](#dispositions-and-alerts)
6. [Company announcements](#company-announcements)
7. [Screener](#screener)
8. [Market pulse and sectors](#market-pulse-and-sectors)


"Market → Market". Taiwan stocks (listed and OTC) you want to follow without holding them. **Each account has its own**, not split by securities account.

- **Add**: enter a code (for example 2330) and press "Add"; the name and whether it is listed or OTC are looked up from TWSE and TPEx open data
- **Each row**: close, change, change %, date, and a **mini trend** of the last 20 trading days (the dashed line is the first day's price; the colour follows the day's change). "Limit up" / "Limit down" lights up when the close hits the price limit (ordinary stocks and ETFs only)
- **Institutions**: the latest day's institutional net buying in total (lots), with the 5-day total and the buying or selling streak below. Only data already stored is used: a "—" fills in once you open the stock's trading status by clicking its code (listed stocks have none in commercial mode)
- **Several lists**: press "+ New list", type the **list's name** (e.g. "Watching", not a stock code) in the box and press "Create", then add stocks by code; the list is saved once you add the first one. "Delete this list" removes a list you no longer want together with its stocks (a list with nothing in it yet is simply dropped). A list also disappears when its last stock is removed (the default "Watchlist" always stays and cannot be deleted)
- **Order**: ▲▼ on the right of each row; ✕ removes it (no reordering while filtering by colour)
- **Colours**: the dot at the left of each row; click it to pick red, orange, yellow, green, blue, purple or gray, ✕ removes it. Once something is coloured a row of dots appears above the list; click one to see only that colour, "All" to see everything again
- **Columns**: "Columns" lets you tick which columns to show (trend, close, change, change %, institutions, date); the stock is always shown. Each account remembers its own
- **Export / import CSV**: "Export CSV" saves every list (with colours) in one file, "Import CSV" adds a file back; stocks already in a list are skipped and missing lists are created. The format is the same as "Watchlists" on the Import / Export page (list, symbol, quote symbol, name, colour); with a quote symbol (2330.TW, 6488.TWO) no lookup is needed, with only the code the app has to go online. Watchlists also travel with account and cloud backups
- Prices are **daily closes, not live intraday quotes**. In commercial mode only the closes TWSE and TPEx publish each day are available, so a newly added stock's trend starts from the day you add it

## Market layout

This page has eleven panels: watchlist, trading status, dispositions and alerts, company announcements, screener, market pulse, sectors, top movers, sector moves, scheduled AI tasks and the yield curve, arranged the way you like.

- **Built-in layouts**: "Standard", "Positioning", "Sectors" and "Screening" in "Layouts" switch with one click (the screener is only in "Screening"; add it to other layouts from "Add a panel")
- **Edit layout**: press "Edit layout" and each panel gets a toolbar: drag ⠿ (or press ◀ ▶) to reorder, ⅓ ½ ⅔ 1 for the width, ✕ to hide; hidden panels come back from "Add a panel" at the bottom. Widths only apply on wide screens; on narrow ones every panel takes a full row
- **Layouts**: press "Layouts" to open the gallery. Built-in and saved layouts are drawn as thumbnail cards (blue: watchlist, green: trading status, yellow: market panels, grey: AI tasks); click one to apply it, and the one in use is outlined. Hover to see its panel list
- **Save layout**: at the bottom of the gallery, give the current layout a name and optionally a marker, then press "Save layout" (the same name replaces the old one); the ✕ at the bottom right of a card deletes it
- The layout is **each account's own preference**, kept on this computer like pinned stocks and column choices

## US Treasury yield curve

A panel on the market page (at the bottom of the standard layout). The Treasury yields published daily by the US Treasury, one line across the maturities (1 month to 30 years):

- **Curves**: solid is the latest day, dashed a month ago, dotted a year ago, so you can see whether the whole curve moved up or down and whether the gap between short and long maturities widened. Maturities are evenly spaced (not in proportion to years) so the short end is readable
- **Hover a maturity**: the three lines' yields for it are listed below (10 years when nothing is hovered)
- **Spread**: the last 400 days of "10Y − 2Y" or "10Y − 3M"; negative is called an inversion (short rates above long) and is often watched as an economic signal
- Fetched once a day and stored on this computer; offline it shows the stored data. There is no commercially usable daily yield curve open data for Taiwan government bonds, so only the US for now. For reference only, not investment advice

## Scheduled AI tasks

A panel on the Market page (at the bottom in the standard layout). At a set time each day **the AI you chose in Settings** (Claude, OpenAI, Gemini or a model on your own computer) writes a summary, such as a pre-market brief or a closing review. **It only organises data: no buy or sell recommendations, no price predictions, no orders.**

- **New task**: a name, what the AI should cover (start from the "Pre-market brief" or "Closing review" template), the time each day (Taipei time) and whether to run on trading days only; up to 10 tasks
- **What is sent**: the TAIEX and TPEx index, the strongest and weakest sectors, the stocks that moved the index most, and each watchlist stock's close, change, price-limit hit and disposition/attention status. All after the close
- **Holdings only with your consent**: only tasks with "Allow sending my holdings to the AI" ticked also send the code, name, weight and return of each holding; **never amounts, quantities, cost or accounts**
- **When it runs**: only while the app is open; if the time passed before you opened the app, it runs once that day (a missed day is not made up the next day). "Run now" runs it immediately to try it out without cancelling that day's scheduled run; times are Taipei time whatever time zone the computer uses
- **Results**: the latest result appears under each task, and "History" shows the last 30. If the AI is not set up or the key is wrong, a result is still recorded with the reason
- Every run uses **your own AI quota**; "Pause" stops a task without deleting it

## Trading status and positioning

Below the watchlist (in the standard layout). **Click a code in the watchlist** to switch to that stock, or enter a code yourself.

- **Disposition / alerts**: an active disposition (period, which round), today's attention list (reason), or a trading halt; "Normal" when there is none. When the exchange lists cannot be fetched it says "Unavailable" rather than pretending all is normal
- **Day trading**: allowed (buy first or sell first), buy first only (sell-first suspended), or not allowed
- **Margin and short**: the latest margin and short balances (lots; in brackets the change from the day before), the 5-day and 20-day change below, and the short-to-margin ratio
- **Institutional investors**: net buying by foreign investors, trusts and dealers for the latest day and the 5-day and 20-day totals (lots), and in the last row **how many days in a row** foreign investors, trusts and the total have been buying or selling. With fewer than 20 days of data the totals use the days there are and say how many. In commercial mode there is no commercially usable institutional data for listed stocks, and it says so
- All of it is what TWSE and TPEx publish each day; in commercial mode margin and institutional data accumulate from the day the stock is added to the watchlist (or held)

## Dispositions and alerts

Below trading status (in the standard layout). Stocks under disposition and on the attention list across the market; **click a code** to see it in trading status.

- **Under disposition**: each stock's disposition period, release day (the trading day after the end) and trading days left; "2-min matching" means orders are matched about every 2 minutes, and "Repeat" means a second disposition within 30 business days. Ones that have not started yet say "From …"
- **The end date is recounted on the trading calendar**: announcements say a market closure postpones the end, so a typhoon closure announced later moves it back; it then says "Postponed by a closure (announced to …)"
- **Ending soon**: dispositions ending within 3 or 5 trading days, or all of them
- **Attention**: today's attention list (the reason in the exchange's own words); stocks already under disposition are marked. The app keeps a copy of the list each day it runs, and each stock then shows how many days in a row and how many times in the last 10 trading days it was listed (counted over the days collected; complete after 30). A stock close to disposition shows how many more listed days would trigger it and which condition: clause 1 on 3 days in a row, or clauses 1–8 on 5 days in a row (exchange rules); 6 of 10 days and 12 of 30 days are based on news reports, marked as not yet confirmed, and only counted once 10 or 30 days are collected. It is only worked out from the rules; the exchange can also order a disposition on its own
- On the right is the latest close and change (none for warrants and ETFs). It is what TWSE and TPEx publish each day; when a list cannot be fetched it says "Unavailable" rather than showing nothing

## Company announcements

Below dispositions and alerts (in the standard layout). **Material information** that listed companies file themselves, and the **investor conferences** picked from it; news articles are not reproduced.

- **Scope**: "Watchlist & holdings" shows only stocks in any of your watchlists and the Taiwan stocks you hold; "All" is the whole market. Search by code, name or subject on the right
- **Material information**: the last 14 days, each with the company, the rule clause, the subject and the filing time; **click a subject** to expand the full text
- **Investor conferences**: companies must file material information when they hold or are invited to a conference, so they are picked from it with the date, time, place and summary; upcoming ones come first, nearest first, and past ones are marked "Held" at the end. At the bottom are the conference sessions at the TWSE venue (links to the TWSE site)
- The exchanges **only give the latest batch**, so the app keeps a copy each day it runs (the NAS daily open-data run does too); the more days stored, the more complete it is, and the panel says how many. Click a code to see it in trading status

## Screener

In the "Screening" layout (or add it from "Add a panel"). Every common stock (listed and OTC, a little under two thousand) with the latest close, change, turnover, P/E, dividend yield and P/B, and the latest monthly revenue growth.

- **Conditions**: press "Conditions" and fill in a minimum and maximum for any column (blank means no limit); turnover is in hundreds of millions of NT$. The **volume ratio** is today's turnover divided by the previous 5 trading days' average; the app collects one day each day it runs, so it appears after 5 trading days. A stock with no value in a column you set (for example no P/E because of a loss) is left out
- **Strategy**: high yield, revenue growth, low P/E or strong today fills in a set of conditions you can then adjust
- You can also limit to listed or OTC, a sector, or search by code or name; choose the sort column on the right and ↓↑ for descending or ascending. The first 50 are shown, with a button for more
- **Screen in one sentence** (the box at the top): e.g. "semiconductor stocks yielding over 5% with P/E under 15", then "Ask AI"; the AI you chose under Settings → Data sources turns it into the conditions below (market, industry, field ranges, sort, or a technical condition) and a line says what it set. The screening itself runs on this computer with public data; **only the sentence is sent**, no holdings, account or amounts, using your own AI quota. The AI may misread, so the conditions can be changed; if no AI is set up it says where to do that
- **Scope**: the whole market or one watchlist (the screener has common stocks only, so ETFs and warrants in a list do not show)
- **Technical**: choose the bar period (daily, weekly, monthly), a signal (close crosses above / below a moving average, KD golden / death cross, RSI below / above a level, MACD golden / death cross, the same as backtests) and "within the last bars" (1–10), get below 100 stocks with the other conditions, then press "Apply technical". Each stock needs its daily bars, so it can take a moment; stocks without data are counted. Press again after changing the conditions or the candidates
- **My screens**: type a name and press "Save" to keep the scope, conditions, market, industry, search, sort and technical condition (same name replaces, up to 20), then pick it from "My screens"; typing a saved name shows a bin to delete it
- **Table / Charts**: Charts shows one card per stock with the last 20 trading days' closes (24 at a time, more as you press "More"); click a card to see it in trading status
- **Export CSV**: everything that matches, not only the 50 on screen
- Click a code to see it in trading status. The data is TWSE and TPEx open data; it only filters and is not a recommendation

## Market pulse and sectors

Two panels on the same page (side by side at the bottom in the standard layout). The whole market **after the latest trading day's close** (TWSE and TPEx open data; common stocks only, no ETFs or warrants); switch between "Listed" and "OTC" at the top.

- **Index**: the TAIEX (or TPEx index) close and change, next to the estimated total of contributions to compare with the official points change (usually a fraction of a point apart)
- **Biggest contributors to the index**: "Up vs down" lists the 10 stocks that pulled the index up most and the 10 that pulled it down most; "Biggest impact" lists the top 10 by absolute contribution either way, in points. Contribution = previous index × the stock's change in market value ÷ the whole market's previous market value
- **Sectors**: one cell per sector; the area is market value, turnover or contribution (the absolute contribution to the index), with the market's total contribution and turnover at the top right; the colour is the change (as dark as it gets beyond ±5%); hover to see turnover, advancers and decliners, and the contribution
- **Drill down**: click a sector to see its 10 leading members (by contribution with bars either side of a centre line, or by turnover), then "Other members" in one row (change weighted by market value, marked ≈) and the sector total; next to it each stock as a cell, and a table below (the top 30 by market value first, with a button to show all); "All sectors" goes back
- **Top movers** (a separate panel, below sectors in the standard layout): the top 30/50/100 stocks across the market by "Biggest moves (up or down)", "Biggest gains", "Biggest losses" or "Highest turnover", as "Bubbles" (size is turnover, colour is the change, with the name and change inside) or a "List" (close, change, turnover). Hover for the numbers; click one to see it in trading status
- **Sector moves** (a separate panel, below top movers in the standard layout): switch between "Stock bubbles", "Sector heat", "Flow", "Side by side" and "Sector rotation" at the top (your last choice is remembered; side by side shows sector heat and the flow, stacked on narrow screens). **Click a sector-heat bubble to highlight that sector and its stocks in the flow** (with sector heat only it switches to the flow); "Clear" or a second click removes it
  - **Sector rotation** (OTC only; on TWSE it explains why): where institutional money is flowing and whether it is speeding up. Each bubble is a sector (with watchlists you can switch to "My watchlists", one bubble per list): further right means a bigger 5-day institutional net buy, higher means the inflow is speeding up (5-day daily average minus 20-day daily average), bigger means a larger 20-day net buy or sell. Both axes use a square-root scale so big sectors do not squash the rest. The four corners: **Leading** (top right, inflow speeding up), **Rotating** (bottom right, inflow slowing), **Watching** (top left, outflow easing), **Ebbing** (bottom left, outflow speeding up). Below are the **value ranking** (bought a lot, risen little in 5 days) and **dip buying** (sectors institutions still bought on down days in the last 5); click a bubble or a ranking to see each stock's change today and its net buy today and over 5 days. Amounts are lots × latest close, an estimate; the data is saved after each close, so positions mean something after 5 days and bubble sizes after 20. Listed (TWSE) per-stock institutional flows have no commercially usable public source, so they are not drawn until we get permission
  - **Stock bubbles** (similar to Finviz's Bubbles): each bubble is a stock, in columns by sector (largest sectors on the left; sectors with fewer than 5 stocks drawn are folded into "Other sectors" on the right). Higher means a bigger gain, lower a bigger loss, bigger means a larger market cap, coloured by the change. The left-right position inside a column means nothing; it only spreads the bubbles out. Draw the top 100 or 300 by market cap, or all; hover for the code, name, sector, change, market cap and turnover; click one to fade the other sectors
  - **Sector heat**: each bubble is a sector; across is today's change, up is **trading heat** (its share of market turnover divided by its share of market cap: ×1 means turnover matches its size, ×2 twice as much), and size is market cap. Top right is up and busy, top left down and busy; hover a bubble for the change, heat, turnover and advancers/decliners. It uses public closing data only and is **not institutional money flow**
  - **Trails and replay**: once sector data has been saved after the close on two or more days, a row appears above the bubbles. Pick "Trail: last 5 days" or "last 10 days" to draw the path each sector took (the hovered or selected one is drawn bold); drag the date to go back to an earlier day, or press ▶ to play from the start one day at a time. The axes and bubble sizes then share one scale across those days, so the chart does not rescale between days. It looks back at most 20 saved trading days; days that were not saved (the computer was off or the fetch failed) are skipped
  - **Flow**: where the index move came from, by sector and stock. Up and down contributions on the left, sectors in the middle, the 25 largest contributors on the right (with points and change); thicker lines contributed more. The rest of each sector is merged into one "sector · other N" line ("other N" side by side), and sectors without a top-25 stock into "Other sectors". Hover a node or line for the numbers

---

← [Pledge loans](Pledge-loans) ｜ [Contents](Home-English) ｜ [Investment journal](Investment-journal) →
