# OrderPilot

![OrderPilot](./assets/logo.png)

Work in your OrderPilot store from your AI assistant. OrderPilot runs a furniture or home-goods store on Shopify:
its quotes, orders, customers, catalog, purchase orders, deliveries, Inbox, warranty claims and sales credit.

Connect your store, then ask in plain words. For example:

- Which customer orders are waiting on a late purchase order?
- Show my five newest quotes and who they're for.
- Where are the items on my newest order coming from?
- Draft a quote for a dining table for Marcus Reed, but don't send it.
- Import this price list so I can review it first.

## What's in this plugin

- **The OrderPilot connector.** It connects to OrderPilot's MCP server at
  `https://api.meetorderpilot.com/connect/mcp`. Nothing runs on your computer.
- **One skill, `orderpilot`.** It tells the assistant how to find records, which actions need your yes first, how
  imports work, and what to do when an action isn't allowed.

## Connecting

- **Claude:** add the plugin from the `bevycommerce/orderpilot-claude-plugin` marketplace (in Claude Code:
  `/plugin marketplace add bevycommerce/orderpilot-claude-plugin`, then `/plugin install orderpilot@orderpilot`),
  then connect OrderPilot from the plugin's Connectors tab. On Team and Enterprise
  plans an Owner adds the connector first. In Claude Code, run `/mcp` and sign in.
- **ChatGPT:** choose Connect when you install the plugin.

You sign in with your Shopify store, and a store administrator approves the connection in the OrderPilot admin.
The administrator chooses what the connection can do: Read only, Everyday work, Full access or their own choice.
You can see and remove the connection any time in OrderPilot under Settings › API and integrations.

OrderPilot's API is part of the Professional plan.

## Your data

- The assistant sends its requests to `https://api.meetorderpilot.com`, OrderPilot's own server, and only for the
  store you connected.
- Answers can include your store's records: customers' names, email addresses, phone numbers and addresses,
  quotes, orders, products, purchase orders, messages and files, within the access you approved. Your assistant's
  provider receives what it reads.
- Within that access, the assistant can act through OrderPilot as your staff can: email customers and vendors,
  write to Shopify (draft orders, products, fulfilments) and QuickBooks, call webhook addresses you register, and
  fetch files from addresses you give it.
- OrderPilot tells the assistant to ask you before anything that emails a customer or vendor, moves money,
  deletes, or changes settings.
- The plugin itself stores nothing and sends nothing anywhere else.

Privacy policy: https://www.meetorderpilot.com/privacy · Terms: https://www.meetorderpilot.com/terms ·
Help: https://www.meetorderpilot.com/support · Developer docs: https://www.meetorderpilot.com/developers-ai-agents
