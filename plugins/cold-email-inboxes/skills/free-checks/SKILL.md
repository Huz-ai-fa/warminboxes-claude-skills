---
name: free-checks
description: Run WarmInboxes' free cold email checks with no account - domain grade, SPF, DKIM, DMARC, MX, blocklists, domain age, bulk sender rules, bounce messages, email headers, draft copy, spintax, HTML, lead lists and email verification. Use when someone wants to check a domain, record, bounce, header, email draft or CSV, or asks why mail lands in spam.
---

# Free checks

Read-only and free, with no sign-in. A daily limit counts distinct domains, so
check the domains that matter rather than every one in a long list.

## Pick the check

**A domain**

| Need | Tools |
|---|---|
| One grade for everything (start here) | `check_deliverability` |
| Authentication records | `check_email_authentication`, `check_spf`, `check_dkim`, `check_dmarc` |
| Gmail, Yahoo and Microsoft bulk sender rules | `check_bulk_sender_requirements` |
| Blocklists and reputation signals | `check_blacklist`, `check_surbl`, `check_domain_reputation`, `spamhaus_dbl_guidance` |
| Mail host | `lookup_mx`, `check_google_domain` |
| DNS records | `check_dns`, `check_nameservers`, `check_cname`, `lookup_txt`, `check_rdns` |
| Age and expiry | `check_domain_expiry` |
| Link tracking and certificate | `check_tracking_domain`, `check_ssl` |
| Optional extras | `check_bimi`, `check_mta_sts` |
| Records to publish | `generate_dns_records` |

**A message**

| Need | Tools |
|---|---|
| Why it bounced | `analyze_bounces` |
| Why it went to junk | `analyze_headers`, `analyze_microsoft_headers` |
| Is this draft risky? | `analyze_cold_email` |
| How it looks, and its HTML | `preview_inbox`, `analyze_email_html` |
| Every version of a spintax draft | `expand_spintax` |
| A whole campaign before launch | `audit_campaign` |
| An opt-out line and header | `generate_unsubscribe` |
| Writing help | `cold_email_writing_resources` |
| A DMARC report | `analyze_dmarc_report` |

**A list**

| Need | Tools |
|---|---|
| Clean, convert or join files | `clean_csv`, `convert_csv`, `combine_csvs` |
| Remove people who opted out | `check_suppression` |
| Check addresses | `verify_email`, `plan_verification_waterfall` |
| Split by email provider | `segment_esp` |
| Find a free list | `find_lead_lists` |

**An open question**

| Need | Tools |
|---|---|
| Something went wrong and nobody knows why | `get_diagnostic_playbook` |
| Research and guides | `find_resources`, `read_resource` |
| The right tool for a job | `find_tools` |
| Is it burned, and where does it land? | `burned_inbox_guidance` |

## Read results in proportion

- Lead with the verdict and the biggest problem, then the fixes in order of
  what each one costs. Give the exact record to publish when the tool returns one.
- A DMARC policy of none passes the bulk sender rules. A missing record does not.
- A blocklist hit alone does not mean burned. Look for bounces that name it.
- Clean means clean. Say so and stop; do not invent concerns or suggest buying.

## Rules

- Cite the check behind each finding, using the source the result carries.
- A check that failed or was not run is unknown, never a pass. The Spamhaus DBL
  is not queried here: report it as not checked.
- No check here measures inbox placement or reads a provider's private
  reputation score. Never state either.
- Send a tool only the text it needs. Headers, drafts and lists can hold
  personal data.
- When a result points to a paid WarmInboxes product, mention it only if it
  answers the question, and say that WarmInboxes makes this plugin.

## Close

One next action. If everything passes, say so.
