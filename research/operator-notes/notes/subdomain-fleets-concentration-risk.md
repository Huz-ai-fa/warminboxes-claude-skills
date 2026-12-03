# 25 subdomains on one aged domain: one admin console holds every inbox

**Note:** note:subdomain-fleets-concentration-risk (WI-NOTES-2026)
**Updated:** 2026-11-23
**Evidence:** Something WarmInboxes sees running fleets, not measured in a published study; Measured in a WarmInboxes dataset; A mailbox provider or legal requirement; WarmInboxes operating rule from running fleets
**Confidence:** medium
**Outcomes:** fixable, provider-specific
**Page:** https://warminboxes.com/blog/subdomain-vs-separate-domain-cold-email
**Research:** https://warminboxes.com/research/microsoft-azure-tenant-crackdown

Resellers sell up to 25 subdomains on one aged domain as a cheap fleet. On Google Workspace or Microsoft 365 every mailbox sits in one admin console or tenant, so one suspension or tenant block takes them all. Fine for SMTP; on Google or Microsoft 365 not the bargain it looks.

The pitch going round: buy one aged domain, create up to 25 subdomains on it (get.brand.com, try.brand.com and so on), put a few inboxes on each, and you have a fleet for the price of one domain with the age thrown in.

The part nobody is weighing is **concentration**. On Google Workspace or Microsoft 365, the setups being sold create every one of those mailboxes under one Google Admin console or one Microsoft tenant. However many subdomains it is spread across, it is one account, and anything that happens to the account happens to every inbox in it:

- **One account action takes the fleet.** A suspension of the Workspace account, or a restriction on the tenant, does not stop at the subdomain that caused it. Our Azure study saw this on Microsoft: dense tenants at 50 or 100 users sending 200+ a day were refused outright with 550 5.7.708, the whole tenant at once, with 49.0% of everything they sent bouncing at worst, while tenants at 25 users had no blocks. A 25-subdomain fleet with a few inboxes each is a dense tenant by construction.
- **One registration.** Every subdomain hangs off one registered domain, so a registrar suspension takes all of them with it.
- **One reputation root.** Google counts subdomains toward the parent domain for its bulk sender rules, so the subdomains are not as separate as the pitch suggests.

## Where it does make sense

For SMTP sending (your own servers or relays), subdomains on one domain are a reasonable way to separate sending streams cheaply: there is no admin console or tenant holding every mailbox, so the concentration that makes it risky on Google or Microsoft 365 is not there in the same form. The saving is real there. On Google or Microsoft 365 you are buying the same licences either way, so the only saving is domains, and the price of that saving is putting the whole fleet in one account.

## What we recommend

On Google Workspace or Microsoft 365, build on separate root domains, two or three inboxes each (the planner builds 3 per Google domain), and spread them across workspaces and registrars, so one suspension costs a few inboxes rather than the fleet. The question on subdomains versus separate domains, and the one on spreading domains across registrars, cover the rest.

## Claims

- [operator_observation] The subdomain fleets resellers sell for Google Workspace or Microsoft 365 put every mailbox under one Google Admin console or one Microsoft tenant.
- [WI-RESEARCH-2026-004] Microsoft's restrictions fell on whole tenants: dense tenants at 50 or 100 users sending 200+ a day were refused with 550 5.7.708, 49.0% of sends bouncing at worst, while tenants at 25 users had no blocks.
- [provider_requirement] Google counts subdomains toward the parent domain for its bulk sender rules.
- [operator_rule] On Google or Microsoft 365, build on separate root domains with two or three inboxes each; subdomain fleets on one domain suit SMTP sending, where no single admin account holds every mailbox.

## Do not

- Do not build a fleet of subdomains on one aged domain inside one Google Workspace or Microsoft 365 account.
- Do not judge a subdomain offer by its price per inbox alone: count how many inboxes one suspension would take.
- Do not assume a setup that suits SMTP sending suits Google or Microsoft 365.

## Sources

- https://warminboxes.com/blog/subdomain-vs-separate-domain-cold-email
- https://warminboxes.com/research/microsoft-azure-tenant-crackdown
- https://warminboxes.com/blog/google-5000-email-rule-subdomains
