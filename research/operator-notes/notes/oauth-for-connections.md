# Connect mailboxes over OAuth, and plan for reconnects

**Note:** note:oauth-for-connections (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** medium
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/oauth-vs-app-password-sequencer

Connect inboxes to the sequencer over OAuth where it is offered. In our fleets OAuth-connected mailboxes place better; its cost is reconnects that need a person and a phone.

- **OAuth** sends through the provider's API with a revocable token, is the route Google and Microsoft are moving everyone to, and in our own sending places better than app passwords. Google and Microsoft do not publish how the connection method feeds their filters, so state it as our observation.
- **App passwords** connect a fleet in one CSV import and need no sign-in until a password changes, but require 2-Step Verification on every mailbox and ride on password access both providers are retiring.
- **Microsoft 365 and Azure:** use OAuth. If a tool can only use SMTP with a password, SMTP AUTH must be enabled on the tenant and the mailbox, or it fails looking exactly like a wrong password.

Neither survives a password change: a rotation schedule for passwords is also a reconnect schedule.

The cost of OAuth is reconnects when a token is revoked, often with a phone or SMS check. On our inboxes, automated reconnections handle those.

## Do not

- Do not read a disconnected mailbox as a burned one.
- Do not use app passwords where OAuth is available.

## Sources

- https://warminboxes.com/blog/oauth-vs-app-password-sequencer
- https://warminboxes.com/features/automated-reconnections
