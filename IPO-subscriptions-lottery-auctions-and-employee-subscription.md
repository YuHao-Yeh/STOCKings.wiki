**On this page**

1. [Employee subscription](#employee-subscription)
2. [Employee stock options and restricted stock](#employee-stock-options-and-restricted-stock)
3. [Deferral](#deferral)


Go to **"Records → IPO subscriptions"**. The new stock must first be created under "Instruments" (Taiwan stocks only).

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-subscriptions.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-subscriptions.png" alt="IPO subscriptions" width="640"></a><br><sub>IPO subscriptions（click the image to enlarge）</sub>

**When subscribing**: choose the method (lottery or auction), the instrument, the price (the offer price for a lottery, your own bid for an auction), the shares and the debit date,
then click "Record subscription". The price and fees are **held** from cash, and the cash ledger gets an "IPO subscription" entry.

- **Handling fee**: not refunded whether or not you win. Usually 20 for a lottery, 400 for an auction bid, as the broker says
- **Notice fee** (lottery only): the 50 mailing fee for the allotment notice, refunded if you do not win

**After the draw**: click **"Allotted"** or **"Not allotted"** on that row (for an auction "Won" / "Lost") and fill in the refund or delivery date.

| Result | What happens |
|---|---|
| Not allotted | The price and notice fee are refunded; only the handling fee is spent |
| Allotted / won | Automatically becomes a **buy** at the offer (winning) price, with the handling fee, notice fee and winning fee counted into the cost, and the shares appear in your holdings at once |

An auction may win only part: enter the winning shares under "Allotted" and the price of the shares not won is refunded; enter the winning fee from the statement.

The buy produced by an allotment appears in the Trades list, and later sales are handled as ordinary holdings with FIFO profit.
But it belongs to this subscription — **to edit or delete it go back to the subscription page**; it cannot be edited alone in the Trades list.

Above the table you see: how many subscriptions, how many allotted (the win rate), the total fees spent, and how much is still held.

## Employee subscription

New shares reserved for employees in a company's cash capital increase or listing: choose the method **"Employee subscription"**: no lottery and no handling fee; you pay the number of shares the company gives at the **subscription price**
(the cash ledger records "Payment"); on the delivery day click **"Delivered"** on that row and it becomes a buy: what you paid is the subscription price; if you filled in the price on the sellable date, the cost is recorded at that market price, with the difference recorded as "Employee share income" (see below). It is not counted in the win rate.

The subscription price is usually below the market price, and **the difference counts as other income**: computed at the market price on the day the shares can be sold (the sellable date), (price on that day − subscription price) × shares,
which the company reports to the tax bureau (exempt from withholding). Fill in **"Sellable from"** and **"Price on that day"** (you can add them later), and the subscription record shows the estimated other income,
the **tax summary** gets an "Employee shares (other income)" card and detail in its "Other income" area, and the tax CSV lists it too — for reference only; the company's exempt-from-withholding certificate is what counts.

## Employee stock options and restricted stock

Two other kinds of employee compensation are under **"Records → Employee grants"**:

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-grants.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-grants.png" alt="Employee grants: vesting date and status of each batch" width="640"></a><br><sub>Employee grants: vesting date and status of each batch（click the image to enlarge）</sub>

- **Employee stock options**: the company gives you the right to "buy a number of shares later at a fixed price (the subscription price)", exercisable only after the waiting period and before expiry.
  When adding, enter the shares, subscription price, first exercise date and expiry date. To exercise, click **"Exercise"** on that row and enter the date, the shares (you can do it in several goes) and the market price that day:
  it becomes a buy, with the cash account debited at the subscription price. If not exercised before expiry, or when you leave the company, click **"Mark lapsed"**, and what was not exercised no longer counts
- **Restricted stock**: the company gives shares first (often free) but unlocks them in batches on a schedule (vesting). When adding, enter the total shares, the price you pay (often 0) and the vesting schedule —
  click "Split evenly into N batches, one a year" to set it up automatically, or add batch by batch and change the dates. On each batch's vesting day click **"Vest"** and enter the market price, and those shares are added to your holdings
  with the cash account debited at the price you pay (often 0). When you leave the company click **"Forfeit"**, and what would have vested after that day no longer counts

**The cost of the holding is recorded at the market price on the day it is acquired**: when you later sell, the securities gain is "sale price − market price on the day acquired" (as the Taipei tax bureau explains), so the average cost in Positions is the market price, not the subscription price. The part of the market price above what you paid is recorded as an "Employee share income" inflow in the cash ledger, while the net cash outlay is still what you paid; that income counts as principal you put in (like a deposit), and returns count only the movement after acquisition, so a difference already taxed as other income is not counted again.

Options not yet exercised and shares not yet vested cannot be sold and **count neither as holdings nor as assets**; the "Reference value" in the table is estimated at the current price (for options the in-the-money value).
The vesting date of restricted stock is the day the vesting conditions are met: the day the depository lifts the restriction mark, or the day the trust moves the shares into your account.
On the exercise or vesting day, (market price − price) × shares is **other income** (if the market price is below the price, the whole amount is exempt and counts as 0), listed in the tax summary together with employee subscription, for reference only; the company's exempt-from-withholding certificate is what counts.
The buy trades produced appear in the Trades list, but to edit or delete them go back to the Employee grants page ("Undo" that batch).

## Deferral

**Deferral** (Article 19-1 of the Industrial Innovation Act): if the company has filed with the authority, on exercise, vesting or employee subscription you can tick "Choose deferral",
so it is not counted in the year of acquisition; when you later sell, give it away or otherwise transfer it, or the book-entry shares move to an ordinary broker account, click "Deferral" on that row and record the date, method, shares and price,
and only then it is counted in that year: (transfer price or that day's market price − the price you paid) × shares; for shares held and with continued service for two years, when the transfer price is higher than the market price at acquisition the market price at acquisition is used
(Article 6 of the deferral income tax measures). The tax summary also lists this year's total acquisition market value of deferred items and the quota (before 2026 5 million per person per year, from 2027 10 million;
the quota is the total over all companies, and exceeding it only gives a warning and does not block).
For employee subscription's deferral, tick it in the subscription form; once delivered and the price on the sellable date is filled in, that row has a "Deferral" button. Amounts are for reference only; the company's exempt-from-withholding certificate is what counts.

---

← [Lending: lend out for fees and short sell](Lending-lend-out-for-fees-and-short-sell) ｜ [Contents](Home-English) ｜ [Regular investing and dividend reinvestment](Regular-investing-and-dividend-reinvestment) →
