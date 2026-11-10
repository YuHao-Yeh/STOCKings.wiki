"Records → Regular investing". **Semi-automatic**: on the debit day (or the dividend pay date) a "pending" entry appears with the date, estimated price, shares and fee pre-filled;
after you change it to the actual numbers from the statement and click **"Confirm"**, it becomes a normal buy. It is not fully automatic because the trade price, odd-lot shares, fixed fee
and failed debits are all known only after the broker has executed, so automatically created records would each differ a little from the statement.

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-plans-form.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-plans-form.png" alt="Regular investing plans" width="640"></a><br><sub>Regular investing plans（click the image to enlarge）</sub>

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-plans.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-plans.png" alt="Pending: confirm or skip according to the statement" width="640"></a><br><sub>Pending: confirm or skip according to the statement（click the image to enlarge）</sub>

**Add plan**: choose the instrument, enter the amount per period (in US dollars for US stocks) and **whether it includes the fee**: Taiwan brokers such as Yuanta charge the fee on top (the default), so each debit is the amount plus the fee and the full amount buys shares; "Includes fees" keeps shares and fee within the amount (plans created before 2026-11 are "includes"; record a change to switch).
The debit days open as round buttons 1–31: pick several, or use "All / Odd days / Even days" (on a weekend or holiday a debit moves to the next trading day,
and the 31st in a short month is the month end); click "Done" or anywhere outside to close it, then fill in the start date. Regular plans often charge a fixed fee (in 2026 Yuanta, SinoPac, First Securities and others mostly offer NT$1 per debit), entered under "Fixed fee per period"; for Taiwan stocks it is filled in from the securities account's broker (1 for Yuanta and SinoPac), and you can change or clear it; left empty it follows the securities account's discount (odd lots at least NT$1).
The fee box of a pending entry shows that period's fixed fee. "Plan purchases" below the plan list shows each recorded purchase (date, stock, trade price, shares, fee, amount, newest first);
to change one period's fee or price, edit that trade under Trades. Delete a period's buy under Trades and that period comes back as a pending entry.
If the start date is in the past, earlier debits are filled in as pending.

**Pending**: the estimated price is that day's close and the shares are what this money buys (following the plan's fee setting). Fill in the trade price, shares and fee from the statement,
and what you leave empty uses the pre-filled values. If the debit did not happen click **"Skip"**. Entries not handled three days after the debit day are marked "Debit may have failed".
In two cases the broker does not buy (Yuanta's regular-investment contract), and the pending entry warns you first; skip it if your statement has none:
the instrument is **under disposition** on the debit day (clause 2: no buy that day), or the linked cash account **was short the day before** for all plans due that day
(clause 3: they are all cancelled; plans capped in NT$ for foreign instruments are not checked).
A confirmed buy takes the money out of the cash account on the **debit day** (not T+2 after the trade): the broker debits a fixed amount on that day and refunds the unused part the same day, so the statement shows the debit and the refund on one date, and the difference is the trade amount plus fee. The cash ledger records it the same way, as two lines: a morning "plan debit" (amount plus fee, e.g. 15,000 + 1 = 15,001) and an afternoon "plan refund" (the unused money), matching the CMA statement line by line. Plan buys confirmed before this version are split into two lines the next time you open Regular investing; holdings, cost and returns do not change.
**A Yuanta example** (Taiwan regular plan, five periods checked for June–October 2026): the debit is "amount per period + 1" (e.g. 30,001); the trade value is "shares × trade price" with the decimals dropped, plus a fee of 1, and the rest is refunded the same day. So enter 1 as the fixed fee per period. **Yuanta decides the number of shares itself**, often a few fewer than the trade price allows (in August the trade price was 106.64, so 30,000 would buy 281 shares, but it bought 276); the pre-filled shares are only an estimate, so correct them from the trade confirmation.
**Yuanta sub-brokerage (US regular plans)** works differently: each period sets a cap in NT$ (e.g. 6,000); after the trade only the NT$ actually settled is debited, with no debit-then-refund, on the day after the trade. For example one period traded US$177.00 with a fee of US$0.18 (0.1%), settled US$177.18 and debited NT$5,763 (Yuanta's FX rate about 32.53). When adding the plan, set "Amount currency" to **NT$ (cap per period)** and the amount to 6,000: pending entries convert it at the day's rate to estimate units; when confirming, enter the trade price, units and fee from the details plus the **NT$ debited** (that line in the statement), and the FX rate becomes "NT$ ÷ settled amount", so the cash account is debited exactly that.

**Trades already imported match automatically**: if you already imported that buy from a broker file or the TDCC passbook, a buy of the same instrument and account within five days of the debit day
and with an amount differing by less than ten percent is marked straight as that period and no longer appears under pending.

**A plan can be changed, with a history**: click the clock button on the plan's row to open its **change history**
(each set of settings with the date it took effect; the first is the start). To change the amount per period, debit days or fixed fee, fill in the new values
and an **effective date** and click **Record change**: debits from that day on use the new settings, earlier ones keep the old. The date may be in the future
(e.g. "10,000 from next month"); until then the table shows the current amount with "10,000 from …" below it. A change recorded by mistake can be deleted,
and that period goes back to the previous settings. Pending entries already shown and confirmed buys are not changed (fix a pending entry when confirming it).
The security and the brokerage account cannot be changed: end the plan and add a new one.
While paused no pending entries appear and none are filled in after resuming;
ending means no more debits from today on. Deleting a plan does not delete buys already recorded.

**Dividend reinvestment**: when recording a dividend tick **"Reinvest"** (under Instruments you can set it as this instrument's default, and dividends brought in by corporate-action reminders follow that setting too).
A pre-filled buy appears under pending and enters your records only after you confirm it against the statement. It follows the brokers' dividend reinvestment (Yuanta, Cathay, KGI, SinoPac, E.SUN, Fubon):

- **Amount**: for Taiwan stocks "shares at the ex-date × dividend per share", **not** deducting the fee or NHI premium, and not counting pledged shares (shares on loan do not receive an ordinary dividend anyway) — Cathay's and KGI's official explanations both calculate it this way. **Yuanta** counts pledged shares (collateral for non-purpose loans) and margin collateral shares, so when the securities account's broker is "元大" (Yuanta), pledged shares are included. So when the NHI premium was deducted from the dividend, the pre-filled buy is a little more than the dividend actually received, and the difference comes from the settlement account. For US stocks it is the amount actually credited (tax withheld already deducted).
- **The buy date is 2 trading days after the pay date** (Taiwan stocks, ETFs; this is the timing of the brokers' dividend reinvestment), and it does not appear before then. US stocks use the next business day after the credit (Fubon's US regular investing); other products use the pay date.
- **Reinvestment ratio**: edit that instrument under "Manage → Instruments"; after ticking "Reinvest" you can choose 100%, 75%, 50% or 25%, using only that share of the amount above, rounded to whole dollars for TWD. Cathay and KGI allow only the full amount, so choose 100% with those two.
- **Dividend from A into B**: "Reinvest into" in the same place lets this instrument's dividend buy another instrument (same currency, bonds excluded). It defaults to the same instrument; when you confirm the buy you can still change it.
- **The fee comes out of the amount**: the amount above is the broker's trial investment amount, with the fee not added on top; when estimating shares, "shares × price + fee" does not exceed this amount (the minimum fee for odd lots is 1, and Cathay's dividend reinvestment is also 1 per entry). The actual trade price, shares and fee are confirmed against the statement.
- **Minimum 100**: the brokers' dividend reinvestment minimum is 100. Below that it is still pre-filled, and the note warns that the broker may not execute it, so check the statement.
- **Products brokers do not take**: warrants, ETNs, and leveraged or inverse ETFs cannot be the source or target of dividend reinvestment (Yuanta). If set, the buy is still pre-filled and the note warns you.

Sources: Yuanta's is the official operating manual; Cathay, KGI and Fubon (US regular investing) are official explanation pages; SinoPac and E.SUN are press releases and partner articles; **details differ by broker, so follow the broker's notices**; nothing was found for Hua Nan Yongchang.
**Where the money is debited**: the dividend is paid to the account you registered with the share registrar (not necessarily the settlement account); reinvestment is held and debited by the broker from the **settlement account** (for Yuanta, Yuanta Bank or the CMA). So the dividend is recorded to the cash account you actually received it in, and the pre-filled buy is debited from the securities account's **default cash account (the settlement account)**; when the two differ the note says "Debited from the settlement account". If the settlement account has too little money the broker cannot hold the funds and this round is not executed; just click "Skip".

Yuanta's official manual gives these times: the hold is pay date + 1 trading day, the investment (order) is pay date + 2 trading days, and the order price is the flat reference price + 0 to 10%.

In the Trades list these two kinds of buys are marked "Regular investing" and "Dividend reinvest". Principal looks only at deposits and withdrawals: the dividend enters cash first and the cash then buys, so principal does not change,
and reinvestment is not counted as newly invested principal.

---

← [IPO subscriptions: lottery, auctions and employee subscription](IPO-subscriptions-lottery-auctions-and-employee-subscription) ｜ [Contents](Home-English) ｜ [Pledge loans](Pledge-loans) →
