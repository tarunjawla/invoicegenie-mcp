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

## Access and safety

- A connection can do only what your own account can do.
- It never moves money. Recording a payment only updates the invoice.
- Deleting, sending email and recording payments ask for confirmation.
- The plugin sends requests only to `api.invoicegenie.in`, with the details your app passes to a tool. It runs no code on your computer.
- Disconnect at any time in InvoiceGenie: Settings → API & Tokens.

[Privacy policy](https://www.invoicegenie.in/privacy-policy) · [Terms](https://www.invoicegenie.in/terms-and-conditions) · tarun@invoicegenie.in

## License

MIT, for the files in this repository.

## Files

| Path | For |
| --- | --- |
| `.cursor-plugin/plugin.json`, `mcp.json`, `assets/` | Cursor |
| `.claude-plugin/plugin.json` | Claude Code |
| `chatgpt/` | ChatGPT and Codex (upload the contents of this folder as a ZIP) |
| `server.json` | The official MCP Registry |
