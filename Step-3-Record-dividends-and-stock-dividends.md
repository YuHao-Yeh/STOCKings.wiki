**On this page**

1. [Filling in automatically (corporate-action reminders)](#filling-in-automatically-corporate-action-reminders)
2. [Cash dividends](#cash-dividends)
3. [Stock dividends](#stock-dividends)


Go to the **"Dividend records"** tab.

## Filling in automatically (corporate-action reminders)

**"Corporate-action reminders"** at the top of the page lists the **ex-dividend, split and capital-reduction events not yet recorded** for instruments you have held
(only those where you held shares the day before the ex-date and the ex-date has passed). Tick them and click "Add" to record them;
click "Skip" for the ones you do not want to see again.

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-dividends.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-dividends.png" alt="Corporate-action reminders at the top of the dividend records" width="640"></a><br><sub>Corporate-action reminders at the top of the dividend records（click the image to enlarge）</sub>

- **Remittance fee and withholding tax are pre-filled from the securities account's settings** (see "Several securities accounts"): TWD dividends carry a fee per payment (default 10; where a broker changed the fee, it depends on which period the pay date falls in), and a payment of 20,000 or more adds an estimated NHI supplementary premium of 2.11%;
  foreign-currency dividends use the withholding rate (default 30%). You can edit them in the table before adding. When two or more accounts hold the same instrument, each account gets its own row
- **Shares on loan are recorded separately**: if some shares were lent out the day before the ex-date, that part receives the borrower's **compensation payment** (taxed as other income) rather than a dividend. The reminder's "shares" and "estimated cash" count only the part not lent, with "N shares on loan" and "Compensation amount" written underneath; adding records **two entries**: one ordinary dividend and one compensation (fees and taxes pre-filled from the securities account's settings). If everything was lent out only the compensation entry is recorded. Stock dividends are recorded only on the ordinary dividend entry. If **only one of them was recorded by hand** (the entry form records one at a time), the reminder lists the other one still missing, marked "Compensation only" or "Dividend only", and adding records only that one. If the issuer actually paid the dividend on all shares (the depository notice or distribution notice shows every share and the broker paid no compensation), record the ordinary dividend on all shares and the compensation reminder goes away
- Imported dividends are marked **"To check"** in the dividend records: after checking against your statement, if the numbers are right click that label once; to change something click ✎, and saving removes the mark too.
  Above the dividend records you can tick "Only to check"
- **Ex-dates recorded wrongly**: if the same account already has a dividend within 20 days before or after whose date does not match, it is marked "Possibly recorded" and cannot be ticked; you choose one by one
  **Move it to this date** (changes the ex-date of yours to the correct one, recalculates the shares from the new date, keeps fees, taxes and note, and uses the source's pay date), **Add anyway** (it really is two dividends) or **Skip**.
  These are never entered automatically; even when that type is set to automatic they are still listed for you to decide. If the matched stock has already been sold it cannot be corrected, and you are told why with nothing changed
- **Another securities account already has one on the same day** (in the past several accounts' shares were often recorded as a single entry): also marked "Possibly recorded", and you can only choose Add anyway or Skip
- **Capital reductions** can only be reminded: the data has no reduction ratio or refund per share, so fill them in from the announcement (for example 10 shares become 4, refund 6 per share),
  and Add records a refund of share capital (recorded as a dividend, the whole amount being "of which tax-free", not counted as dividend income) and then reduces the share count
- **Mergers** (exchange into another company's stock) have no data source; record them by hand
- Under **"Settings → Corporate actions"** you can set cash dividends, stock dividends, splits and capital reductions separately to **No reminder / Ask me to confirm / Enter automatically**
  (capital reductions always need confirmation). Those set to automatic are recorded right after each sign-in, and a note at the bottom right tells you how many were recorded
- A split brought in this way is the same as one you add yourself under "Instruments → Stock splits": it appears there, and the pre-split shares, cost and reference price are all converted
- Taiwan data comes from FinMind (in commercial mode the TWSE and TPEx ex-rights/dividend notice tables are used instead: only ex-dates, accumulated on this computer from the day you start using it; for TPEx stocks the TPEx calculation results replace the notice on the ex-date; splits and capital reductions have no source licensed for commercial use, so record them under "Corporate events"), US data from Yahoo Finance; if you enter your own Tiingo key under "Settings → Data sources", US data comes from Tiingo instead (dividends are the actual amount paid per share at the time)

## Cash dividends

Choose the instrument → enter the amount paid per share in **"Cash dividend"** → enter the **ex-date**. The form has "Cash dividend" and "Stock dividend" fields (both per share): Taiwan companies often pay both,
and **filling both records them as one entry**, with no need to record twice; for cash only fill the first, and vice versa.
The grey number in the cash and stock dividend fields is the **dividend announced by the data source**: once you enter an ex-date it is the one closest to that date, otherwise the latest announced (including ones not yet ex). If the source has none (for example funds) it is the last dividend you recorded for this instrument; for bonds it is the per-period interest worked out from the coupon rate. It is only a hint; you fill in the real one.

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-dividend-form.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-dividend-form.png" alt="After choosing the instrument: the grey number in the cash dividend field is the announced dividend (red box)" width="640"></a><br><sub>After choosing the instrument: the grey number in the cash dividend field is the announced dividend (red box)（click the image to enlarge）</sub>

<a href="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-dividend-exdate.png"><img src="https://raw.githubusercontent.com/wiki/YuHao-Yeh/STOCKings/images/en-dividend-exdate.png" alt="Notice when the ex-date differs from the announcement" width="640"></a><br><sub>Notice when the ex-date differs from the announcement（click the image to enlarge）</sub>

> **The ex-date matters**: the system counts "how many shares you held at the close the day before the ex-date" (shares bought on the ex-date do not receive it, shares sold that day still do),
> not your current share count. So recording a dividend from two years ago is also correct. When the ex-date you enter differs from the source by some days, a notice appears under the field and one click changes it to the source's date.

**Tax withheld** and **fee** are entered separately: tax withheld is income tax deducted (such as the 30% on US stocks, which you can credit when filing), the fee is the broker's transfer fee and the **NHI supplementary premium**
(for example a fee of 10). Both are deducted from the amount received, but the fee is not treated as tax already paid. Leave both empty to use the securities account's settings (the faint numbers in the fields).

**Tax refunds**: brokers sometimes refund part of the tax withheld from US dividends later (for example ETF qualified dividends, foreign-source adjustments, sub-brokerage refunds). Tick **"Tax refund"** when recording a dividend
and enter only the **refund amount** (the tax refunded on the statement, in the original currency), the fee (if any) and the **date received**; no per-share amount or shares.

- The money goes to cash (received = refund − fee) and counts in the stock's dividends received and total return
- Withheld-tax totals in the tax summary and dividend tax in "Fees and taxes" are reduced by the refund; dividend income is unchanged
- The year follows the date received; note which year's dividends it belongs to in the note. The dividend records mark it "Tax refund" and show the tax as negative

**Composition of the dividend** (ordinary dividends of Taiwan stocks and ETFs): a cash dividend is not necessarily all dividend income. Following the dividend notice or withholding certificate, you can enter per share
**of which interest income** (for example the interest of a bond ETF) and **of which tax-free** (an ETF's equalization reserve, or cash a company pays out of the share premium in capital surplus).

- The tax-free part is not income, carries no NHI premium, and is not counted as dividends in the tax summary
- The interest income part is listed under "Interest income" in the tax summary, and the NHI premium looks separately at whether a single payment reaches 20,000
- What remains is dividend income (54C). Leaving both empty means everything is dividend income (as before)
- If you only learn them when the withholding certificate arrives, edit the dividend record to add them; the dividend files in Import / Export have these two columns too

**Amount received** (optional) is the amount actually credited on the statement. Left empty it is worked out as "per share × shares − tax withheld − fee", and for Taiwan stocks "per share × shares" follows the broker's practice of **rounding down to a whole dollar** (1,602 shares × 1.4 = 2,242.8, counted as 2,242; US stocks to the cent);
if it still differs slightly from the statement, enter the statement's number directly. An entered amount is marked with a "*" in the dividend records.

## Stock dividends

Enter in the "Stock dividend" field, per share in dollars. Taiwan stocks have a face value of 10, so:

- A stock dividend of **1** = **100 shares** per 1,000 shares
- **0.5** = **50 shares** per 1,000 shares

Stock dividends are **added to your inventory at zero cost**, so the share count rises and the average cost falls while the total cost stays the same.
Those shares can be sold later too.

If part of the stock dividend is under 1 share, fill in what the company did in the two fields below the stock dividend
(you can also add them later with ✎ in the dividend records):

- **Cash in lieu**: the company pays the fraction out in cash (usually at NT$10 par per share); it is counted in the amount received
- **Amount paid in**: the company lets small holders pay the difference for a whole share (for example NT$10 for 1 share in Wiwynn's 2026
  stock dividend); it is booked as a cash outflow and becomes the cost of those shares (no longer zero)

---

← [Step 2: Record a trade](Step-2-Record-a-trade) ｜ [Contents](Home-English) ｜ [Lending: lend out for fees and short sell](Lending-lend-out-for-fees-and-short-sell) →
