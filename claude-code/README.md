# InvoiceGenie for Claude

Use [InvoiceGenie](https://www.invoicegenie.in) from Claude and Claude Code. Create and send invoices, record payments you've received, and follow clients, projects, tasks, time and expenses.

## Set up

You need an InvoiceGenie account ([create one free](https://www.invoicegenie.in/signup)). There is no key to copy.

1. Install this plugin.
2. In Claude Code, type `/mcp` and choose InvoiceGenie to sign in.
3. InvoiceGenie opens in your browser. Sign in and press **Allow access**.

The full guide is at [invoicegenie.in/connect](https://www.invoicegenie.in/connect).

## Try asking

- Which invoices are overdue?
- Create an invoice for Acme for 12 hours of design at ₹2,500 an hour, due in 15 days.
- What's left to do on the website project, and what's late?

## What the tools can do in your name

- **Read:** your invoices, clients, projects, tasks, plans, time, expenses, income and app releases.
- **Add and change:** all of those, including assigning tasks to project members and switching project automation on or off. With automatic reminders on, InvoiceGenie emails payment reminders by itself.
- **Send:** email an invoice or a payment reminder to your client. This asks for confirmation.
- **Publish:** show a work report to your client in their portal. This asks for confirmation.
- **Delete:** invoices, clients, projects, tasks, milestones, plans, time entries, expenses, income, releases and links. This asks for confirmation, except for removing one item from a checklist.
- **Record payments:** mark an invoice as paid or part paid. This asks for confirmation and only updates the invoice.
- **Never:** move money, start a payment, or show your password.

## Access and data

- The plugin adds one remote MCP server, `https://api.invoicegenie.in/mcp`. It runs no code on your computer.
- It sends requests only to that server, with the details Claude passes to a tool.
- A connection can do only what your own account can do.
- Disconnect at any time in InvoiceGenie: Settings → API & Tokens.

[Privacy policy](https://www.invoicegenie.in/privacy-policy) · [Terms](https://www.invoicegenie.in/terms-and-conditions) · [Contact](https://www.invoicegenie.in/contact)
