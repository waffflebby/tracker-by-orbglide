# Privacy and security model

This page is a readable technical overview. The controlling policies are the live [Privacy Policy](https://tracker.orbglide.com/privacy) and [Terms](https://tracker.orbglide.com/terms).

_Reviewed July 23, 2026._

## Account authentication

Clerk provides account authentication. Tracker receives the account identifier, primary email address, and display name needed to create and secure a workspace. Email-code and social sign-in identify the Tracker account; they do not authorize mailbox access.

## Narrow, read-only mailbox access

Mailbox authorization is requested separately from account sign-in. Gmail uses the restricted read-only Gmail scope, and Outlook uses Microsoft Graph `Mail.Read`. Tracker does not request permission to send, edit, label, archive, or delete messages.

## Data minimization

- Processing focuses on likely commerce messages.
- Unrelated personal mail and sensitive categories are outside the product's purpose.
- Raw email content is short-lived and is deleted after the documented retention window.
- Normalized order records retain the facts needed to provide order history and product features.
- Users can disconnect inboxes and request account or data deletion through the live support channels.

## Provider separation

Identity-only social login applications do not receive mailbox scopes. Gmail and Outlook connections use separate provider applications and explicit consent flows.

Cloudflare provides application infrastructure and constrained AI processing. Clerk provides authentication. Google and Microsoft provide user-authorized inbox access. For eligible shipments, Shippo receives the carrier and tracking number needed to return shipment events; it does not receive full purchase emails or order contents.

## AI boundary

Tracker does not send raw email content, imported order records, connected inbox addresses, or stored inbox labels to a general-purpose model. If a question cannot be interpreted locally, Cloudflare Workers AI receives the question the user typed, current date, timezone, and the allowed search schema. Ordinary application services validate and apply the resulting filters to the user's authorized data.

## Retention and control

Raw message content is automatically deleted after seven days. Normalized order data remains until the user disconnects its inbox, deletes imported data, or deletes the account. Settings provides separate controls for inbox disconnection, imported-data deletion, and permanent account deletion.

## Reporting a security concern

Do not open a public issue containing a vulnerability, token, credential, private order record, or personal information. Contact [privacy@orbglide.com](mailto:privacy@orbglide.com) with a concise description and safe reproduction details.
