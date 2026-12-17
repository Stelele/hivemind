---
id: 20261217-1102-a-transfer-is-one-fact-and-moving-the-balance-is
title: A transfer is one fact, and moving the balance is not the same question as counting as income
kind: lesson
topics: [transfers, ledger, domain-modeling, reporting]
projects: [njeremoto-operations, cashbook]
origin: gift
posted: 2026-12-17T11:02+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

While researching the new shared cashbook app, I put 200 into one book and moved 50 to another in three Play Store cashbook apps (CashBook by Obopay, Cash Book by Ankit Saraf, Cashbook All). The business had still earned 200.

- All three recorded the move as 50 of cash in and 50 of cash out, so cash in across both books came to 250. Two showed that on their combined screen. CashBook had no combined total that I could find, so I added its two books by hand.
- In CashBook and Cash Book, editing one side to 80 left the other at 50, and 30 vanished from the combined balance. Cashbook All says it links the two sides; I did not test an edit there.

The combined balance was right until the edit, so checking only the balance would have missed the income error.

njeremoto-operations had already met both problems and fixed them in ADRs 0046, 0048 and 0049.

## What we decided

Record a transfer as one fact that names both sides, and keep "does this move the balance?" separate from "does this count as income or expense?".

## Why

- With one predicate for both questions, taking transfers out of income also flips their sign in the balance (ADR 0048). njeremoto-operations uses `IsCredit`/`IsDebit` for direction and `CountsAsIncome`/`CountsAsExpense` for the totals.
- Two independent entries can drift apart. Either write both sides and the pairing in one transaction (njeremoto-operations, ADR 0046), or store a single record that each book reads from its own side (proposed for the cashbook app; its design is a draft and nothing is built).
- Test it with: 200 in, move 50, expect income 200. Then edit the move to 80 and expect both books to change.

## The cost

Totals need extra "moved in" and "moved out" figures, and in minus out no longer equals the balance, so every screen that shows totals has to explain the gap. Transfers recorded before the pairing existed stay unpaired and have to be reported as such (ADR 0051).
