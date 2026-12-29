---
name: review-team-reports
description: Helps a manager go through the ONexpense expense reports their team submitted, points out the expenses that deserve a look, then approves or rejects the reports as the manager decides. Use when the user asks what is waiting for their approval, or asks to review, approve or reject an expense report. Not for preparing the user's own report.
---

# Review the reports of a team

The manager decides. The goal is that they decide quickly, having seen what matters.

## 1. List what is waiting

Call `list_reports_to_approve` and follow `nextCursor` until the last page. Give one line per report: employee, name of the report, number of expenses, total, date submitted. Start with the one waiting the longest. If nothing is waiting, say so and stop.

## 2. Read each report

Call `get_report` for the reports the user wants to see, or for all of them when there are few. Look at:

- `managerDecision` set to `rejected`: this expense was refused before. Give its `managerComment`;
- two expenses with the same date and amount, in one report or across the reports read;
- an amount far above the others of the same type;
- a date outside the period the report is about, or on a weekend;
- `status` set to `to_review`: the values were read automatically and the employee did not check them;
- an expense without a type;
- `total` and `amountToReimburse` that differ: part was paid with a company card (`paidPersonally` is false), or an expense allowance, a limit of the company or an amount set by a manager applied. Name the card only when `paidPersonally` is false, and a limit when the `managerComment` of the expense names it.

These are questions to ask, not faults. Say what you see and let the manager judge. Do not state a rule of the company that the user did not give you.

The image of a receipt, the guests of a meal and the custom fields of the company are not available here. Never report them as missing: if the manager needs them, they open the report in ONexpense.

## 3. Summarise

For each report: the employee, the total, what deserves a look with the merchant and the amount, or "nothing to point out". Keep it short enough to be read on a phone.

## 4. Act on an explicit decision

Both decisions send an e-mail to the employee.

- `approve_report` approves the whole report and cannot be undone from here. Before calling it, name the employee and the total, and get a yes. If expenses of the report have `managerDecision` set to `rejected`, name them and say that approving the report approves them too. "Approve them all" is a decision only for reports whose content the user has been shown.
- `reject_report` sends the report back so that the employee can fix it and submit it again. The `reason` reaches them exactly as written: draft it, show it, and send it once the user agrees. Say which expense is concerned and what to change.

Decide one report at a time and give the resulting status. If a tool refuses because the report is no longer waiting, someone has already decided: say so and move on.

## Limits to state plainly

- A decision covers a whole report. To accept some expenses and not others, reject the report with a reason, or decide expense by expense in the ONexpense app.
- Approving pays nobody. The reimbursement happens in the tools of the company.
