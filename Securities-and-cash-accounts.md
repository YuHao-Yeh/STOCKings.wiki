Go to **"Manage → Accounts"**. If you use only one broker account and one settlement account, ignore it: all records are in "Default account" and
"Default account Settlement", and the screens look as before.

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers-security.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers-security.png" alt="Add a securities account; the orange box is the dividend-fee periods" width="640"></a><br><sub>Add a securities account; the orange box is the dividend-fee periods（click the image to enlarge）</sub>

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers-cash.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers-cash.png" alt="The cash accounts table: annual rate, balance, interest / fees this year (green interest, red fees)" width="640"></a><br><sub>The cash accounts table: annual rate, balance, interest / fees this year (green interest, red fees)（click the image to enlarge）</sub>

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers-transfer.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers-transfer.png" alt="Holding transfers" width="640"></a><br><sub>Holding transfers（click the image to enlarge）</sub>

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-brokers.png" alt="Securities and cash accounts" width="640"></a><br><sub>Securities and cash accounts（click the image to enlarge）</sub>

**Two kinds of account**

| | What it holds | What it matches |
|---|---|---|
| Securities account (for example "Yuanta-1234", "Cathay trust") | Stocks: holdings, cost, profit on sales | The broker's statement |
| Cash account (for example "Yuanta settlement", "Taishin savings") | Money: balance, deposits and withdrawals, transfers | The bank passbook |

The two are many-to-many: one securities account can settle through several cash accounts, and one cash account can serve several securities accounts.
For example A1 uses C1 and C2, A2 uses C2 and C3, and A3 uses only C3.

**Why record them separately**: each broker uses first-in-first-out for cost on its own. Mixed together, a sale in account A might take the cost of an earlier purchase in account B,
and realized profit would no longer match the statement; "can I sell it" would also borrow stock from other accounts. Kept apart, all of this is worked out per account.

**Creating a securities account**: name, broker, type (ordinary / trust), fee discount, the **dividend fee** pre-filled when you back-fill dividends, whether to **estimate the NHI premium**,
the **foreign withholding rate**, and the settlement cash account —
by default a "Settlement" account of the same name is created, or you can pick an existing cash account (for example one bank account serving several securities accounts).
Afterwards click ✎ to tick which cash accounts it can settle through and choose the default with the radio button.

**If the default cash account changed** (for example the settlement account moved from a bank to a CMA on 11/02): in the same place click "**Change the default from a date**" and enter the date and the account to use; the radio button is the default before the first row. Records entered later for an earlier date then get the default of that date (trades use the trade date, dividends the pay date, lending the lending date), both in the form and when no cash account is chosen. **Dividends are the exception**: the share registrar or ETF issuer decides where a dividend is paid (usually the account that was paid before, not necessarily the settlement account), so a dividend first follows the cash account of the **previous dividend of the same stock in the same securities account**, and only the first dividend uses the default of the pay date; if you received it elsewhere, change it in the form or the reminder and the next one follows the change (lending compensation, short-side compensation and tax refunds go through the broker and use the default). **Loan settlements** use the **return date**: if the loan used the default account, the fee goes to the default on the return date (the broker decides where to pay when it settles, so a fee returned on 10/31 and paid on 11/02 still goes to the old bank); you can also pick the cash account in the settlement row. Records already saved stay where they are; fix a wrong one by editing that record (for a loan, click ✎ on its row; the cash account picker is next to the return date).

**Broker defaults, minimum commission, rebates**: pick a broker under "Broker defaults" to fill in its name, the **minimum commission** for Taiwan board lots and **how the discount is given** (Shin Kong, Cathay, Fubon, SinoPac DAWHO, CTBC, Taishin (Fugle), Pocket, Yuanta, Capital; from grenade.tw's broker comparison, 2026-09); Yuanta and SinoPac also carry a NT$1 regular-plan fee, filled in when you add a Taiwan regular plan. Online discounts often come with new-account or limited-time promotions and differ by branch, so they are not filled in; enter yours from the statement.

- **Minimum commission (board lot)**: 20 at most brokers, 1 at SinoPac DAWHO, Cathay and Pocket. Odd lots are always 1. Changing it affects later trades only
- **Discount given as**: **Netted** charges the discounted commission at the trade. **Daily rebate** and **Monthly rebate** debit the **full** commission at settlement and pay the discount back to the settlement account later (daily: on settlement day; monthly: on a set day of the next month, e.g. Fubon the 5th, CTBC the 10th, SinoPac and Fugle the 15th; Yuanta and Capital depend on the branch)
- With a daily or monthly rebate, trade cost and profit still use the discounted commission; on settlement day the cash ledger gets an extra negative "**Commission rebate**" line (full minus discounted, following the trade when it is edited or deleted), so the settlement debit matches the bank or CMA statement
- Once due, "**Pending rebates**" appears at the top of the cash ledger: the securities account, the period and how much is still owed. Adjust the amount to the statement and click "**Record**" (brokers usually total the month before rounding, so it can differ by a few dollars). A recorded rebate can be edited or deleted in the ledger
- Between settlement and the refund, total assets are lower by the commission not yet refunded (usually a few dozen dollars); it comes back with the refund

**When a broker changed the dividend fee** (for example 10 per payment until the end of June, free from July): under **"Fee changes"** click "Add period", and enter the start date and the fee after that (in this example 7/1 and 0).
When back-filling a dividend, the **pay date** (or the ex-date if no pay date is filled) decides which period applies: the start date itself uses the new one, and before the first period the "dividend fee" above applies.
Corporate-action reminders, adding dividends by hand and backtests all pre-fill from this. **Dividends already recorded are not recalculated**; to change one, click ✎ in the dividend records and edit the fee yourself.

**When recording**: with two or more securities accounts, New trade, dividends, lending and subscriptions get an extra "Securities account" dropdown, and the fee discount follows it;
when that securities account is linked to two or more cash accounts there is one more "Cash account" dropdown, defaulting to its default cash account.
A trade recorded wrongly can have its securities account or cash account changed with ✎ in the Trades list.

**Cash accounts**: deposits, withdrawals and fees are recorded in the cash account ("Records → Cash ledger", choose the cash account). At the top of the entry form first choose which kind to record: **Deposit / Withdraw / Fee / Transfer**, and below only the fields for that kind appear; finally click "Record".
To move money between cash accounts choose **"Transfer"**, enter the account out, the account in, the amount out and the wire fee, and both sides are created together (the account, date, amount and note already filled carry over); afterwards ✎ edits and 🗑 deletes that entry, both sides together. The top of the cash ledger lists each cash account's balance, and clicking one shows only that account.

**Trust accounts**: the fee a bank trust channel charges on every purchase (a fixed amount + trade amount × rate) is set on the securities account,
and when you buy in a trust account the fee is filled in automatically. Record the trust management fee under "Records → Cash ledger", choosing the trust's cash account and clicking **"Fee"** —
it counts toward returns but does not count as a withdrawal.

**The screens follow the number of accounts**: with one securities account and one cash account (most people) no account-related field appears at all, as before;
the "Accounts" page has only that one account and a "Need a second account?" button. After you add a second cash account, forms get "Which cash account", and
the cash ledger can switch accounts and transfer; only after you add a second securities account do the account switcher at the top, the account comparison, holding transfers and the account column of the tables appear. You never switch modes yourself.

**Viewing a single securities account**: click "All accounts" at the top and tick one securities account, and holdings, summary cards, asset trend, statistics by year, returns, stock detail, dividend calendar and all the records count only it. When viewing all, **"Securities accounts compared"** on the Allocation page defaults to a chart: you can switch between market value, holding cost, unrealized, realized and total return; market value and cost are drawn as donuts plus a bar of each account's share, profit as left-right bars (gains to the right, losses to the left); accounts with an amount of 0 are listed too (shown as 0, no bar); the top right switches to "Table", which lists each account's market value, cost, principal, total return and XIRR side by side, and clicking an account name switches to it.
In that view **total assets are its holdings plus the settlement accounts linked to it**, and **principal is the money deposited into those settlement accounts** (deposits − withdrawals, including transfers in from other cash accounts), the same as a broker app's account overview. If a settlement account is linked to several securities accounts, each of them counts it, and the "Cash balance" card says so.

**Ticking several securities accounts to view them combined** (for example US stocks A + US stocks B, or Taiwan stocks + sub-brokerage): tick more than one in the same menu and the button reads "US stocks A + US stocks B" or "3 accounts";
performance and returns, the asset trend, holdings and allocation weights, the look back in time, statistics by year and all the records count only the ticked accounts, the same as adding up their own numbers:
first-in-first-out is still matched within each account (cost and realized profit are each account's), cash is the settlement accounts linked to them (a shared one counted once),
and holding transfers and cash transfers between the ticked accounts are internal: the two sides cancel and do not count as principal. Ticking back down to one shows just that one; unticking everything or ticking all of them is "All accounts".
With several ticked, forms show the securities account dropdown as with "All accounts", but it lists only the ticked accounts; the US dollar report and "Securities accounts compared" are only there when viewing all.
The selection is saved in this login's preferences and opens the same way next time you sign in.

While viewing a single securities account, **records are always recorded to that account**: the entry forms for trades, dividends, regular investing, lending and subscriptions show no securities account dropdown,
and the right of the form's title bar says "Recorded to: some account" (for regular investing, convertible bond conversion and imports it is written inside the form); the cash account dropdown lists only the cash accounts linked to it (and does not appear if there is just one); tables no longer show account labels.
When editing an existing record you cannot change its securities account either — to move it to another account, first switch back to "All accounts". The cash ledger lists only the cash accounts linked to it,
and when transferring the other side may be any cash account (for example from the settlement account back to bank savings), but at least one side must be linked to it. Corporate-action reminders list only this account's;
broker statement imports and TDCC imports are also recorded to this account. When this securities account has no linked cash account, deposits and withdrawals cannot be recorded here; first link one under "Accounts".

**Splits and stock dividends**:

- A stock dividend is a dividend record, and dividends belong to an account, so each account records its own. With "Filling in automatically" one entry is recorded for each account that held shares that day
- A split is one entry per instrument per day, but you can set which accounts it applies to (Instruments → Stock splits, ticked right in the table). None ticked means all accounts;
  if some account was already recorded separately from the broker's delivery, untick it

**When upgrading**: all old records are put into "Default account" automatically, and the money into "Default account Settlement", with the numbers unchanged.

**Holding transfers (TDCC transfers)**: the same stock moved from one securities account to another (for example when changing brokers) is recorded under
**"Holding transfers"** at the bottom of the "Accounts" page: choose the instrument, the account out, the account in, the shares and the date, and enter the transfer fee if any (recorded as an expense of the account out).

- It is not a sale followed by a purchase: shares, **original cost and buy date go along**, and no profit arises. When you later sell in the new account, the cost is as originally bought
- The account out must have enough shares that day (shares on loan cannot be moved); if deleting or changing a transfer would leave later sales in the new account short of shares, it is blocked
- When viewing one (or a few ticked) securities accounts, shares transferred in count as invested at their original cost and shares moved out as taken back, so returns do not count transferred-in shares as profit; transfers between the ticked accounts cancel out
- **A buy recorded to the wrong account and later moved to another** (for example subscribing to an ETF through a bank trust and, after listing, moving it back to the securities account to sell): edit that buy in "Trades",
  change the securities account to the trust, and a **"Moved out on"** box appears beside it; enter the transfer day and choose **"Moved to"** which account
  (default the original; choose the account where the later dividends and sales were recorded). A holding transfer is created at the same time, and later dividends and sales need no change
- TDCC passbook import lists transfers between accounts and reminds you to record them here

---

← [Futures and options](Futures-and-options) ｜ [Contents](Home-English) ｜ [Foreign currency: how US stocks are counted](Foreign-currency-how-US-stocks-are-counted) →
