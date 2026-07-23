# Tracker by Orbglide

Your online order history, organized.

_Status reviewed July 23, 2026._

[Open Tracker](https://tracker.orbglide.com) · [Create an account](https://app.tracker.orbglide.com/sign-up) · [Sign in](https://app.tracker.orbglide.com/sign-in) · [Get support](https://tracker.orbglide.com/support)

Tracker securely connects to supported inboxes, recognizes purchase and delivery emails, and turns them into one searchable order history. It is designed for people who buy across multiple retailers or email addresses and want a reliable answer to questions such as:

- What did I buy from Target last week?
- Which orders have not arrived?
- How much did I spend this month?
- Where is a specific product or shipment?

## Current availability

| Capability                             | Status                                       |
| -------------------------------------- | -------------------------------------------- |
| Tracker accounts                       | Public                                       |
| Email-code sign-up and sign-in         | Available                                    |
| Google, Microsoft, and Discord sign-in | Available                                    |
| Gmail inbox connection                 | Limited while Google reviews the Gmail scope |
| Outlook inbox connection               | Final testing                                |
| Mobile app and push notifications      | Planned                                      |
| Agent access through MCP               | Planned                                      |

Signing in with Google or Microsoft identifies your Tracker account. It does **not** connect or read the corresponding mailbox. Inbox access is a separate, explicit authorization.

Tracker's live [Privacy Policy](https://tracker.orbglide.com/privacy), [Terms](https://tracker.orbglide.com/terms), and [Support](https://tracker.orbglide.com/support) pages are the controlling public documents.

## What this repository is

This is the public documentation, feedback, and support repository for Tracker by Orbglide. The production application source and infrastructure remain private.

- Read the [frequently asked questions](docs/FAQ.md).
- See the [public stack overview](docs/STACK.md).
- Understand the [privacy and security model](docs/PRIVACY-AND-SECURITY.md).
- Follow the [public roadmap](docs/ROADMAP.md).
- Ask a question in [GitHub Discussions](https://github.com/waffflebby/tracker-by-orbglide/discussions).
- Report a reproducible problem with a [GitHub issue](https://github.com/waffflebby/tracker-by-orbglide/issues).

Please do not post order numbers, tracking numbers, email addresses, screenshots containing personal information, OAuth codes, or account credentials in a public issue.

## Product principles

1. One person can have several shopping inboxes and identities.
2. Orders are event histories, not disposable notification cards.
3. Account authentication and mailbox authorization are separate.
4. Provider access should be read-only and narrowly scoped.
5. Automated answers should be grounded in the user's own verified order records.

Tracker is an independent product and is not affiliated with or endorsed by the retailers and carriers it recognizes.
