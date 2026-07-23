# Public stack overview

Tracker is a web-first application built around a normalized order-event model.

## Main components

- **Client:** React, TypeScript, and a progressive web app shell
- **Runtime:** Cloudflare Workers
- **Data:** Cloudflare D1 for structured records and R2 for short-lived raw message processing
- **Background work:** Cloudflare Queues and scheduled jobs
- **Account authentication:** Clerk
- **Mailbox providers:** Gmail API and Microsoft Graph through separate read-only authorization flows
- **Tracking:** Carrier and tracking-provider adapters with bounded registration and polling
- **Validation:** Shared TypeScript schemas and deterministic reconciliation rules

## Data flow

```text
Authorized inbox or provider event
              ↓
      Idempotent ingestion
              ↓
     Retailer-aware parsing
              ↓
   Normalized order events
              ↓
 Reconciled order and shipment history
              ↓
 Updates · Orders · Spending · Answers
```

The important boundary is the normalized event history. Retailers and carriers are adapters; the user-facing product does not depend on one retailer's private data shape.

## Authentication is not mailbox access

Tracker deliberately separates these concerns:

```text
Clerk login → identifies the Tracker user
Gmail OAuth → authorizes one Gmail inbox
Microsoft OAuth → authorizes one Outlook inbox
```

A user can sign in with one provider and connect different inboxes. Adding or removing an inbox does not replace the Tracker account.

## Source availability

This repository documents the product and provides a public support surface. Production source code, deployment configuration, retailer parsers, and operational runbooks are not published here.
