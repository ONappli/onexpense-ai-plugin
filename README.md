# ONexpense

ONexpense manages the expenses that employees pay for their company. This plugin connects your AI assistant to your ONexpense account, so that you can prepare your expense report, or go through the ones of your team, in a conversation.

You need an ONexpense account. Without a licence, it only shows the last 3 months, and changes may be refused. The first time, your assistant opens an ONexpense page where you sign in and allow the connection. The assistant never sees your password.

## What you can ask

- "Which of my receipts are not in an expense report yet?"
- "Prepare my expense report for November and show it to me before sending it."
- "Change the type of my hotel receipt in Lyon."
- "Go through the expense reports waiting for my approval."
- "Send this report back to Camille: the restaurant receipt is there twice."

## What is inside

- The connection to the ONexpense server, `https://app.onexpense.com/mcp`. The plugin runs no program on your computer.
- The skill `monthly-expense-report`: gathers the receipts of a period, has you check what looks wrong, creates the report and submits it once you agree.
- The skill `review-team-reports`: for a manager, reads each report waiting for a decision, points out what deserves a look, then approves or rejects what you decide.

## What the assistant can do

It acts with your own rights. It reads your receipts and reports, and the reports of the people you manage. It can correct an expense, create a report, add or remove expenses, submit a report, and approve or reject the reports sent to you. Submitting, approving and rejecting send an e-mail to the colleague concerned.

It does not:

- add a receipt: take the photo in the ONexpense mobile app, or upload the file on the web;
- create or change a mileage expense;
- delete anything;
- move money: approving a report pays nobody.

## Your data

Your requests go from your assistant to the ONexpense server, and the answers go back to your assistant, whose own terms then apply to them. ONexpense records which tool was called, by which account, from which assistant and its version, a transformed identifier that links the calls of one conversation, how long the call took and whether it failed, with the error message. It does not record the content of your expenses for this purpose. See the [privacy policy](https://www.onexpense.com/en/privacy-policy/).

To end a connection, disconnect ONexpense in your assistant. Changing your ONexpense password also ends it, within the hour.

## Help

[Documentation](https://www.onexpense.com/en/developers/), [contact](https://www.onexpense.com/en/contact/), support@onexpense.com

## License

MIT, see [LICENSE](LICENSE). The ONexpense name and logo remain the property of ONappli.
