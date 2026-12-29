---
name: monthly-expense-report
description: Prepares the user's own ONexpense expense report for a month, a trip or a project, from the receipts already in their account, and submits it once they agree. Use when the user asks to prepare, complete or send their expense report, or asks which of their receipts are not in a report yet. Not for approving the reports of other people.
---

# Prepare an expense report

The goal is a report the user has checked, holding all their receipts of the period and nothing else.

## 1. Find the receipts

1. Call `get_my_profile` for the currency, the approver and the limits of the account. If `limitedHistory` is true, the account has no licence: only the expenses and reports created in the last 3 months are visible, and changing or submitting may be refused. Say so, and never present a list as complete.
2. If the user only asks which receipts are not in a report yet and names no period, call `list_expenses` without dates until the last page, give the list and the total in the currency of the account, and stop there. Otherwise settle the period or the trip. If the user said "this month" or named a month, use it. Ask only when nothing tells. If no company has an approver, a report can be prepared but not submitted: say so now. An administrator of the company must set one; if `companies` is empty, the user must first join or create a company in ONexpense.
3. Call `list_expenses` with `dateFrom` and `dateTo`. By default it returns the expenses that are in no report. Follow `nextCursor` until the last page.
4. Call it again without dates, with `status` set to `analyzing`, then `analysis_failed`: those receipts carry the day they were uploaded, not their own date, so the first search can miss them.
5. If the period is over, call it once more with `dateFrom` set to the day after it and no `dateTo`. A receipt whose date could not be read carries the day it was read. Show the `to_review` receipts found this way apart, and ask which ones belong to the period.
6. Call `list_reports` with `status` set to `draft`, then `rejected`. A report already started for the same period is completed, not duplicated. Read it with `get_report`: show the receipts it already holds with the new ones. If it was rejected, give its `managerComment` and the one of each expense whose `managerDecision` is `rejected`, so that the user fixes them before sending it again.

## 2. Show what was found

Give a short table: date, merchant, type, amount, status. Then the total in the currency of the account, using `totalInAccountCurrency` for the receipts in another currency.

Point out, without correcting anything yet:

- `to_review`: read automatically, never checked by the user. Ask them to confirm the date, merchant, amount and type.
- `analyzing`: cannot be put in a report yet. Suggest coming back in a few minutes.
- `analysis_failed`: the fields must be entered before it can be put in a report.
- two receipts with the same date and amount, a missing type, a date far from the others.

## 3. Correct

Call `update_expense` only with values the user gave or confirmed, and send only the fields that change. Send `totalAmount` only when the amount itself is corrected: it recalculates the VAT, and is refused without `vatLines` when the receipt has several rates. To record a receipt the user confirmed as it is, send its merchant alone: saving marks it as verified. Take the type code from `list_expense_types`. Never guess an amount, a VAT rate or a merchant: ask, or leave the expense out of the report and say so.

Mileage expenses can be put in a report but not changed here. They are edited in the ONexpense app.

## 4. Create the report

1. Call `create_report` with a plain name, such as "November 2026", and the ids of the expenses. To complete an existing report, call `add_expenses_to_report`.
2. If the result has a `notice`, tell the user. Some companies impose the name of their reports.
3. Show the name, the number of expenses, `total` and `amountToReimburse`. When the two differ, look at the expenses whose `amountToReimburse` is lower than their total. Name a company card only when `paidPersonally` is false. Name a limit of the company only when the `managerComment` of the expense names it: that field can also hold what the manager wrote when refusing the expense, which does not explain the amount. In the other cases, say that you cannot tell: it can be an expense allowance or an amount set by the manager.

## 5. Submit, only with an explicit yes

Submitting sends an e-mail to the manager and locks the report until they decide. If the user belongs to several companies, first ask which one the report is for: the approver depends on it. Then say who will receive it and ask. A request to "prepare" a report is not an agreement to send it.

After a yes, call `submit_report`, with the `companyId` chosen when there are several. Then report the status, the `notice` and the `amountToReimburse` returned. The limits of the company are applied at that moment: if the amount is lower than before, say so and name the expenses concerned, with the reason in their `managerComment`.

## Limits to state plainly

- A receipt that is not in ONexpense cannot be added from the conversation, even as an attached photo. It is added in the mobile app or on the web, then it appears in `list_expenses`.
- Nothing can be deleted from here. An expense can only be taken out of a report.
- When a tool refuses, give its reason to the user rather than trying again with other values.
