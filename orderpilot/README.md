# OrderPilot

![OrderPilot](./assets/logo.png)

With OrderPilot, furniture and home stores on Shopify keep every custom sale on one order, from the first quote
to the day the sofa arrives, and on to warranty service years later.

Add this plugin and ask Claude about your store the way you’d talk to a colleague: which sales are waiting on a
vendor, what a customer bought last year, when the next pieces arrive. Then have it draft a quote, leave a note or
write a reply, ready for you to check.

Work across everything you run in OrderPilot: quotes, sales, customers, each product’s fabrics and finishes,
purchase orders and what’s arrived, stock, messages, warranty claims and reports.

Moving from another system? Bring in your price lists, customers and past orders, and check every change before
it’s saved.

## Try asking

- Which customer orders are waiting on a purchase order that’s late or has no delivery date?
- Show my 5 newest quotes and who they’re for.
- Where are the items on my newest order coming from?
- Draft a quote for a dining table, but don’t send it yet.
- Import this price list so I can check it first.

## What’s in the plugin

- **The OrderPilot connector,** at `https://api.meetorderpilot.com/connect/mcp`. Nothing runs on your computer.
- **One skill.** Before working in your store, Claude reads it to learn where to find a sale, which actions wait
  for your yes and how imports work.

## Connecting

- **In Claude:** add the plugin, then connect OrderPilot from its Connectors tab. On Team and Enterprise plans, an
  Owner sets up the connector first.
- **In Claude Code:** run `/plugin marketplace add bevycommerce/orderpilot-claude-plugin` and
  `/plugin install orderpilot@orderpilot`, then `/mcp` to sign in.

You sign in with your Shopify store, and an administrator approves the connection in OrderPilot. They decide how
much Claude can see and edit, from read-only to full access, and can remove it any time under
**Settings › API and integrations**.

Connecting Claude comes with OrderPilot’s Professional plan.

## Your data

- Claude sends its requests to `https://api.meetorderpilot.com`, OrderPilot’s own server, and only for the store
  you connected.
- Claude may read customers’ names, emails, phone numbers and addresses, and your quotes, sales, products,
  purchase orders, messages and files, within the access you approved, and Anthropic receives all of it.
- Within that access, Claude works in OrderPilot the way your staff can: it emails customers and vendors, updates
  Shopify and QuickBooks, calls webhooks you set up and downloads files from links you give it.
- You say yes before Claude emails a customer or vendor, deletes something or changes a setting.
- The plugin itself keeps no data and sends none anywhere else.

Privacy policy: https://www.meetorderpilot.com/privacy · Terms: https://www.meetorderpilot.com/terms ·
Help: https://www.meetorderpilot.com/support · Developer docs: https://www.meetorderpilot.com/developers-ai-agents
