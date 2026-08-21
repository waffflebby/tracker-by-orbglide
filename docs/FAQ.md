# Frequently asked questions

_Reviewed August 21, 2026._

## Do I need to connect an inbox to create an account?

No. Anyone can create a Tracker account. Inbox connections are separate and optional.

## Does “Sign in with Google” give Tracker access to Gmail?

No. Google sign-in only identifies your Tracker account. Connecting Gmail is a separate authorization with a separate consent screen.

The same separation applies to Microsoft sign-in and Outlook inbox access.

## Why can only some people connect Gmail right now?

Tracker's Gmail integration uses a restricted read-only scope. Google must complete its review before the connection can be offered publicly. Existing approved test users can continue testing while that review is in progress.

## Can Tracker modify my email?

No. Tracker does not request permission to send, edit, label, archive, or delete Gmail or Outlook messages.

## Does Tracker send my inbox or order history to an AI model?

No. Raw messages, imported orders, connected inbox addresses, and stored inbox labels are not sent to the model. If Tracker cannot interpret a question locally, Cloudflare Workers AI receives the question you typed, current date, timezone, and the allowed search schema. Tracker applies the validated result to your data itself.

## Does Tracker share tracking numbers?

For eligible active shipments, Tracker may send the carrier and tracking number to Shippo to retrieve carrier events. It does not send the full purchase email, order contents, or payment details to Shippo.

## What does Tracker look for?

Tracker looks for likely commerce messages: confirmations, receipts, shipment updates, delivery notices, cancellations, refunds, and returns. It is designed to ignore unrelated personal mail and sensitive categories.

## Why is an order or update missing?

Common causes include an unsupported retailer template, a message sent to an inbox that has not been connected, a retailer update that exists only inside another product's private enrichment layer, or an email that does not contain enough stable order data. Report repeatable cases without posting personal order information publicly.

## Why is a product image missing?

Tracker only restores an image when it can identify the product confidently from verified product data. It intentionally refuses to guess.

## Does Tracker track old shipments forever?

No. Carrier tracking is bounded to useful, recent shipment windows. Historical purchases remain useful as order history without repeatedly spending tracking resources on long-completed packages.

## Is there a mobile app?

The responsive web app is the current client. A mobile release and push notifications are on the roadmap.

## Will agents be able to use my order history?

Private, user-authorized MCP access is planned. The goal is to let compatible agents answer structured questions without exposing credentials or granting broad database access.

## Where should I get help?

Use [GitHub Discussions](https://github.com/waffflebby/tracker-by-orbglide/discussions) for general questions. Use the [private support page](https://tracker.orbglide.com/support) for anything containing account or order information.

## Can agents or AI tools access my orders?

Yes, if you authorize them. Tracker exposes a read-only remote MCP endpoint and a personal REST API. Preferred path: paste `https://app.tracker.orbglide.com/mcp` into Claude, Cursor, or Grok, sign in to Tracker, and approve scopes. Advanced path: create an `orb_` API key in Settings → Developers. Agents never receive Gmail credentials and do not get raw email by default. Docs: [Developers](https://tracker.orbglide.com/developers).

