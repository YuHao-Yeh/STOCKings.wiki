**This program keeps its books in TWD.** US stocks trade in US dollars, so every number that has to be totalled with Taiwan stocks is converted.

Which exchange rate is used depends on two cases:

| | Which rate |
| --- | --- |
| **What has already happened** (trades, dividends, lending settlements) | **The rate at the time**, and it is stored |
| **What has not happened yet** (market value, unrealized profit, calculations) | **The live rate** |

The cost of US shares bought last year does not change because the rate moves this year — you exchanged at that price then.
But "what they are worth if sold now" must of course use today's rate.

**A new US trade has an extra exchange-rate field**, pre-filled with the live rate. You can change it to the rate the broker actually gave
(the statement is more accurate). When no rate can be found and none is entered, it is blocked and never quietly treated as 1:1.

How the screen distinguishes them:

- **Each row** uses its own currency. US rows are marked `USD`, with the approximate TWD value shown under the net amount
- **Totals and summaries** are always in TWD, and say so

## USD settlement accounts and currency exchange

Sub-brokerage usually has a USD settlement account: money from selling US stocks stays in dollars and is not converted straight back to TWD. When adding a cash account under "Manage → Accounts"
**choose the currency USD**, then link it to the securities account.

- **US stocks go through the USD settlement account**: trades and dividends go in and out in dollars directly, and the ledger records dollars (the small print below is the TWD amount at the time). Taiwan stocks cannot use a USD account
- **Currency exchange**: in "Records → Cash ledger" click "Transfer" and choose accounts of different currencies for the out and in sides; an extra **"Amount in"** appears,
  where you enter the amount actually received, and the rate is worked out from the two sides. The wire fee uses the account-out's currency. An exchange is not principal
- **Depositing and withdrawing dollars**: enter the amount in dollars, and you can enter that day's rate (left empty it uses the live rate). Principal is counted in the converted TWD
- **Total assets**: dollar cash is "dollar balance × today's rate", and the asset trend uses each day's rate. So movements in the dollar are reflected in total assets and returns, and are not principal
- A cash account that has ledger entries cannot change currency

**Viewing by currency**: the "Allocation" page (when viewing all) with both TWD and USD adds a "By currency" table: the TWD part (Taiwan stocks + TWD cash) and the USD part (US stocks + USD cash)
each calculate holdings value, cash, total assets, net deposits, total return and XIRR in their own currency, without conversion. An exchange or buying US stocks with a TWD account counts as money in and out between the two.
The USD part's return does not include exchange-rate movement; for the effect of the exchange rate look at the TWD summary cards.

**View in dollars**: on the line below "Amounts in TWD" above the summary cards there is a **Show in: TWD / USD** switch; the selected one is highlighted (it appears only when viewing all with US stocks or USD cash). In USD, the rate is shown beside it as "today 1 USD = 32.410 TWD" (how many TWD one dollar buys). Switched to USD, summary cards and the asset trend are all in dollars:
what has already happened (deposits, withdrawals, dividends, realized profit, the purchase cost of Taiwan stocks) uses that day's rate, market value and cash use today's rate, and US stocks and USD cash use their own currency directly.
So when Taiwan stocks gain but the TWD weakens, viewed in dollars it may be a loss — the difference from the TWD view is the exchange-rate movement.

**Price return and currency return**: a US stock's TWD profit is split into two parts that add up to the TWD profit. Price return is worked out at the rate when bought; currency return is the part from exchange-rate movement.
The **"FX P&L"** column of the positions table (shown only when you have foreign-currency instruments) is the part for what you still hold, and hovering shows how much each part is; **"Currency effect"** on the Allocation page also lists the exchange gains and losses of what has been sold
and of USD cash (average-cost method) and the total. For a US stock sold, the TWD realized profit is "TWD received − TWD paid when bought".

---

← [Securities and cash accounts](Securities-and-cash-accounts) ｜ [Contents](Home-English) ｜ [Reading reports](Reading-reports) →
