# InvoiceGenie for AI apps

Use [InvoiceGenie](https://www.invoicegenie.in) from Claude, ChatGPT, Codex, Cursor, Grok and any other app that supports the Model Context Protocol. Create and send invoices, record payments you've received, and follow clients, projects, tasks, time and expenses.

This repository holds only the plugin files. The server is hosted at:

```
https://api.invoicegenie.in/mcp
```

## Set up

You need an InvoiceGenie account ([create one free](https://www.invoicegenie.in/signup)). There is no key to copy: the app opens InvoiceGenie, you sign in and press **Allow access**.

- **Cursor:** install this plugin, then press Connect next to InvoiceGenie in the MCP settings.
- **Claude:** Settings → Connectors → add a custom connector → paste the address.
- **Claude Code:** `claude mcp add --transport http invoicegenie https://api.invoicegenie.in/mcp`, then type `/mcp` to sign in.
- **Codex:** `codex mcp add invoicegenie --url https://api.invoicegenie.in/mcp`, then `codex mcp login invoicegenie`.
- **Grok:** [grok.com/connectors](https://grok.com/connectors) → New Connector → Custom → paste the address.
- **Anything else:** add a remote MCP server over HTTP with the address above.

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

- A connection can do only what your own account can do.
- The plugin sends requests only to `api.invoicegenie.in`, with the details your app passes to a tool. It runs no code on your computer.
- Disconnect at any time in InvoiceGenie: Settings → API & Tokens.

[Privacy policy](https://www.invoicegenie.in/privacy-policy) · [Terms](https://www.invoicegenie.in/terms-and-conditions) · [Contact](https://www.invoicegenie.in/contact)

## License

MIT, for the files in this repository.

## Files

| Path | For |
| --- | --- |
| `.cursor-plugin/plugin.json`, `mcp.json`, `assets/` | Cursor |
| `claude-code/` | Claude Code |
| `chatgpt/` | ChatGPT and Codex (upload the contents of this folder as a ZIP) |
| `server.json` | The official MCP Registry |
