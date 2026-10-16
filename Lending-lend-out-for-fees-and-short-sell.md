The **"Records → Lending"** page. The two sides of two-way lending are one table here, but with opposite meanings.

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-loans.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-loans.png" alt="Lending: record at the top, records below (open, settled, continued)" width="640"></a><br><sub>Lending: record at the top, records below (open, settled, continued)（click the image to enlarge）</sub>

## Lending out (lend your holdings and charge a fee)

The shares **are still yours** — inventory, cost and dividend eligibility are unchanged; only the shares on loan cannot be sold.
The positions list marks "Lent N" under the share count.

1. Choose "Lend out", pick the instrument, enter the shares, the annual fee rate and the loan date
2. When the shares come back, click **"Return & settle"** on that row and fill in the amounts from the broker's statement

**Paid on**: the lending fee is not credited on the day shares are returned but on the **next business day** into the settlement account (for example returned 9/30, credited 10/01; weekends and holidays are skipped). Leaving "Paid on" empty at settlement automatically uses the next business day; if it differs from the bank statement, follow the statement. The cash ledger, tax summary and income by year all count it on the paid-on date — shares returned on 12/31 and credited in January count in the next year (the withholding certificate and NHI premium also look at the payment date). Under the return date in the lending records a small "Paid 10/01" appears.

**Shares not yet returned but the broker has already settled a period's fee** (the statement shows an offset date and a lending fee, but the "balance units" still has some left, common at month end):
click **"Settle period"** on that row and fill in the settlement date and that period's amount. That entry is closed on that day,
and a new loan with the same shares, the same rate and starting that day is added automatically — the fee goes into cash and the yearly statistics on the paid-on date (default the next business day),
and the shares still count as lent out.

Beside the return date in the lending records is shown which kind it is: **Returned** (really returned), **Period settled · continued** (the fee settled on this day, the shares not returned, and the next entry carries on from the same day), **Continued** (continues the previous period, still on loan).
If only some were returned that day, when you settle the period change **"Shares continuing"** to the remaining shares, and the previous entry is marked **Partly returned · N continued**; the shares that came back can be lent again or sold.

**What if you deleted the wrong one**: when you delete a lending record that has a continuing record before or after it, the confirmation window first explains how the other one's marking will change and that the income of that period will be removed from cash and the statistics.
After deleting, **"Undo"** appears at the top of the Lending page; click it once and the record is rebuilt with the original dates, shares and amounts, and the markings are reconnected as they were.
That button works only this once; after you change page or refresh it is gone, and then you can only re-enter the original contents or find the record in an exported backup.
If only an amount or date was wrong, just use "Edit"; there is no need to delete.

> **Why are fees not calculated for you from the rate?**
>
> The broker's actual settlement and "shares × price × rate × days" often differ — the days counted, the share the broker takes
> and odd-lot handling can all differ. A calculated number would only be one that does not match the statement.
> The rate is only a note; **the statement is what counts**.

Enter the **pre-tax** lending fee, the broker's share and the tax withheld as three separate amounts. The net amount you receive goes into the cash ledger.

> **What if a dividend goes ex while the shares are on loan?**
>
> What you receive is **compensation**, not a dividend. The amount is worked out the same way but it is other income for tax.
> When you record it under "Records → Dividend records", tick **"Received while the shares were on loan"** and
> enter the shares on loan from the statement under "Shares on loan" (left empty it uses the shares currently on loan), and the yearly statistics list it separately.
> If on the ex-date you also kept some shares besides the lent ones, the kept part is an ordinary dividend and must be recorded as another entry.

> **What about a dividend going ex during a short position?** (borrowed-share short sale or short sale not yet covered)
>
> The other way round: you must **pay** the dividend **to the lender** (compensation dividend owed). When recording the dividend tick **"Dividend owed on short"**: the shares are the short positions not yet covered the day before the ex-date,
> only the cash part is recorded, the money paid out (per share × shares + fee) is deducted from the cash account, and it is not dividend income nor counted in the tax summary.
> Corporate-action reminders also list it (type "Dividend owed on short", which you can turn off in Settings), and it is recorded only after you confirm.

## Borrowing and short selling

A short sale is **two things**, recorded separately:

| Where | What |
| --- | --- |
| The **Lending** page | How many shares you borrowed from the broker and the fee |
| The **Trades** page | The borrowed shares actually sold, and bought back later |

In the trade form choose **Trade type** "Lending":

- **Sell** = borrowed-share short sale (creates a short position), no holding needed
- **Cover** = buy back to return the shares (closes the short position)

> **Holding 1,000 shares and being short 1,000 shares does not become zero.**
>
> They are two coexisting positions, each settled for profit separately. The positions list shows both the shares held and the short position.
> If they were netted out, the profit of both sides would disappear.

Selling high and buying back low is a profit. Covering more than the short position is blocked.

---

← [Step 3: Record dividends and stock dividends](Step-3-Record-dividends-and-stock-dividends) ｜ [Contents](Home-English) ｜ [IPO subscriptions: lottery, auctions and employee subscription](IPO-subscriptions-lottery-auctions-and-employee-subscription) →
