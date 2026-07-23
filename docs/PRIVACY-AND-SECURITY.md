# Privacy and security model

This page is a readable technical overview. The controlling policies are the live [Privacy Policy](https://tracker.orbglide.com/privacy) and [Terms](https://tracker.orbglide.com/terms).

## Narrow, read-only mailbox access

Mailbox authorization is requested separately from account sign-in. Tracker requests read-only access needed to recognize purchase and delivery messages. It does not request permission to send, edit, label, archive, or delete messages.

## Data minimization

- Processing focuses on likely commerce messages.
- Unrelated personal mail and sensitive categories are outside the product's purpose.
- Raw email content is short-lived and is deleted after the documented retention window.
- Normalized order records retain the facts needed to provide order history and product features.
- Users can disconnect inboxes and request account or data deletion through the live support channels.

## Provider separation

Identity-only social login applications do not receive mailbox scopes. Gmail and Outlook connections use separate provider applications and explicit consent flows.

## AI boundary

Tracker does not send raw email content or imported order records to a general-purpose model. Natural-language interpretation is constrained to turning a question into validated search filters; ordinary application services apply those filters to the user's authorized data.

## Reporting a security concern

Do not open a public issue containing a vulnerability, token, credential, private order record, or personal information. Contact [privacy@orbglide.com](mailto:privacy@orbglide.com) with a concise description and safe reproduction details.
