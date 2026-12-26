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

## What it does and what it sends

- The plugin adds one remote MCP server, `https://api.invoicegenie.in/mcp`. It runs no code on your computer.
- It sends requests only to that server, with the details Claude passes to a tool.
- A connection can do only what your own account can do.
- It never moves money. Recording a payment only updates the invoice.
- Deleting, sending email and recording payments ask for confirmation.
- Disconnect at any time in InvoiceGenie: Settings → API & Tokens.

[Privacy policy](https://www.invoicegenie.in/privacy-policy) · [Terms](https://www.invoicegenie.in/terms-and-conditions) · tarun@invoicegenie.in
