# Hisaab

**An FPO's own books, made readable.**

Hisaab is an open-source tool for Farmer Producer Organisations (FPOs) in India. It sits on top of the bookkeeping software an FPO already uses, checks the books against the bank statement, and turns the result into reports the FPO can act on and share on its own terms.

**Live demo:** https://tuhinsiddharth.github.io/hisaab/

> Status: working prototype. It opens with sample data for a fictional FPO.

## What it does today

- **Reconciles books with the bank.** Matches bookkeeping entries to bank statement lines and lists what does not tally on either side.
- **Shows the business clearly.** Profit by crop, buyers who pay late, a 90-day cash outlook, and monthly surplus.
- **Works out a safe borrowing limit.** A crop-buying loan limit based on the FPO's own profit, with every step of the calculation shown.
- **Three views.** FPO manager (full detail), members (a plain summary of how the FPO is doing), and lender (a one-page credit summary the FPO chooses to share).
- **Three languages.** English, Hindi and Bengali.

## What is planned

- **A small AI model the FPO or its federation runs itself**, to classify messy records and to answer questions in the user's language, such as "Can we afford 20 tonnes of fertiliser next week?" The calculations produce the numbers; the model only explains them. This is not built yet.
- Excel and Tally imports, PDF bank statements, and a downloadable reconciliation report.
- Price history from public market data, and member-level statements with consent.

## File formats

| Upload | Format | Status |
| --- | --- | --- |
| Bookkeeping export | CSV (Hisaab template) | Works |
| Bank statement | CSV, as exported by the bank | Works |
| Bank statement | MT940 (SWIFT) | Works |
| Bank statement | CAMT.053 (ISO 20022 XML) | Works |
| Bookkeeping export | Excel, Tally XML | Planned |
| Bank statement | PDF | Planned |

The bookkeeping CSV has one row per entry, with these columns:

```
date,type,crop,party,qty_kg,amount,due_date,paid_date
```

`type` is one of: `procurement`, `sale`, `wastage`, `expense`, `loan_repayment`, `loan_received`, `grant`.

## Your data stays with you

Hisaab runs entirely in the browser. Files are read on the device that opens them and are never uploaded to any server. Nothing is kept after the tab is closed unless "Remember on this device" is switched on.

## Run it

Open `index.html` in any modern browser. There is nothing to install and no server is needed.

## How the safe borrowing limit is worked out

1. Profit from crops over the last 12 months, less fixed costs and loan instalments already paid.
2. Cut by 30% to allow for a bad season. This is the cushion.
3. Half of the cushion is put at risk.
4. Each rupee borrowed can cost interest for the loan period plus the loss if prices fall 15%.
5. The limit is the loan that the cushion can carry, capped at 75% of the busiest three months' buying.

All of these assumptions can be changed in the Loan tab. Hisaab gives information, not lending advice; a lender makes its own assessment.

## Licence

Mozilla Public License 2.0. See `LICENSE`.

## Author

Dr. Tuhin Siddharth. This is an independent, non-commercial project.
