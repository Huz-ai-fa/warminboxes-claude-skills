# Cold Email Inboxes

**Cold email needs warm inboxes.** WarmInboxes is your go-to platform to build
and manage Google, Microsoft and Azure inboxes for cold email, with advanced
deliverability monitoring and free checks.

Ask Claude to work out the inboxes and domains you need, follow your orders from
build to sequencer, check a campaign before launch, and see which mailboxes are
healthy or at risk.

Made by WarmInboxes, which sells cold email inboxes. The free checks work with
any provider's domains and need no account. You place orders yourself in the
WarmInboxes app; Claude cannot buy anything.

## What you can do

| Skill | What it does | Sign-in |
|---|---|---|
| `free-checks` | Check a domain, bounce, header, draft or lead list | None |
| `plan-inboxes` | Work out how many inboxes and domains you need, and the cost | None |
| `manage-inboxes` | Follow and change your own WarmInboxes orders | WarmInboxes account |
| `connect-sequencer` | Move finished inboxes into your sequencer and confirm they connected | WarmInboxes account |
| `launch-check` | Go or no-go on a campaign: mailboxes, domains, list and copy | Optional |
| `recover-domain` | Decide whether to fix, rest or replace a domain | Optional |
| `monitor-deliverability` | See which mailboxes are healthy, at risk or burned, and what to do | Deliverability Monitor account (free) |

## Try asking

1. "Check acme.com and tell me if it is ready for cold email."
2. "I want to send 1,000 cold emails a day. How many inboxes do I need?"
3. "Why are these emails bouncing?" and paste the bounce messages.
4. "How far along is my latest order, and which nameservers do I still need to set?"
5. "My replies dropped this week. Is it my mailboxes, my list or everyone?"
6. "Is this campaign ready to launch?" with your lead list and first email.
7. "Is acme-mail.com burned, or can I save it?"

## What it connects to

The plugin runs nothing on your computer. It connects Claude to three servers,
all run by our team:

- **WarmInboxes Free MCP** (`https://warminboxes.com/mcp`): domain, message and
  list checks, planning and pricing. Read-only, no account.
- **WarmInboxes account** (`https://api.warminboxes.com/mcp/manage`): your own
  orders, inboxes, domains and billing history. You sign in through your
  browser and approve what Claude may read and change.
- **Deliverability Monitor** (`https://app.deliverabilitymonitor.com/mcp`): your
  fleet's live health from the sequencers you connected. Read-only. You sign in
  through your browser.

Use one, two or all three. The ones you do not sign in to stay unused.

## What Claude can and cannot do

- **It cannot buy anything.** No tool in this plugin places an order or charges
  a card. A plan ends in a link to the WarmInboxes app, where you review the
  price and order it yourself.
- **It can change your WarmInboxes account** once you sign in: folders, names,
  forwarding, sequencer and monitor settings, exports to your sequencer, and
  change or cancellation requests to our team. The skills tell Claude to show
  you the change and wait for your yes before anything that replaces, exports,
  deletes or cancels.
- **It never shows passwords, sign-in codes or sequencer logins.**
- **It sends no email** and pauses no mailbox.
- **It cannot promise inbox placement.** A check that did not run is reported as
  unknown.

## Our own offers in results

Some results promote paid products from our team:

- Sizing and pricing results include how to order from WarmInboxes, a link to
  your saved plan, and its price-match offer. They also describe a separate
  WarmInboxes connection that uses an API key and can place orders. It is not
  part of this plugin, and nothing here sets it up.
- Deliverability Monitor results for at-risk or burned mailboxes can link to
  WarmInboxes' paid replacements, and some mention Autopilot, a paid
  Deliverability Monitor add-on.
- Other results link to our guides and free tools.

The skills tell Claude to give free fixes first, to suggest replacing inboxes
only when the data supports it, and to say the service is ours.

## Data and privacy

Each server receives only what Claude passes to its tools.

- **Free checks:** the domain, text or list you ask about is processed to answer
  you. The server keeps anonymous usage events, and a saved copy of any plan it
  sizes so that its link works.
- **WarmInboxes account:** works only on the account you signed in to. You can
  disconnect it in Claude at any time.
- **Deliverability Monitor:** reads only your own workspace, which includes your
  mailbox addresses. You can disconnect it in its settings.

Privacy policies: https://warminboxes.com/privacy and
https://app.deliverabilitymonitor.com/privacy

## Responsible sending

Follow the email laws where your recipients are, say who you are, and honour
every opt-out. This plugin is not for phishing, scams or impersonation.

## Help

Email support@warminboxes.com or read https://docs.warminboxes.com. Released
under the MIT terms.
