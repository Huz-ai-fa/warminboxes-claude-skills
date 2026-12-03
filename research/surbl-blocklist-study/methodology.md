# Method: Does a SURBL listing actually hurt cold email? We tested 2,817 sending domains

WI-RESEARCH-2026-001. Cut from https://warminboxes.com/research/surbl-blocklist-study, which is the authoritative text.

## Why we ran it

Clients running campaign reviews kept asking the same question: bounces had crept up on particular domains, and was a blocklist the reason? It is a fair question and we could not answer it, because we were reading blocklist status out of bounce messages.

That turns out to be a bad instrument. Only about one listed domain in five ever produces a bounce that names the listing. You can see what a bounce does and does not tell you by pasting one into our [bounce analyzer](https://warminboxes.com/bounce-analyzer). Four in five are invisible to anyone watching bounces, which means every previous answer we had given on this subject was built on a fifth of the picture.

The question got louder in June, when [SURBL started mass-listing .info domains on Microsoft and Azure](https://warminboxes.com/blog/surbl-info-domains-microsoft-azure) and operators across the industry watched whole estates go red at once.

There is a second reason the question is awkward to answer from the outside. SURBL's listing criteria reach patterns of domain registration and usage, not only message content, so infrastructure built for cold email attracts listings at rates that would look alarming on a corporate mail server. A high listing rate is therefore expected. Whether it *matters* is a different question, and one nobody in this industry had published a number for.

So we stopped inferring and tested every domain directly.

## Method

| Population | All 2,817 domains that sent during the window. Not a sample. |
| --- | --- |
| Test | Direct DNS query per domain against multi.surbl.org, the same query our [free bulk SURBL checker](https://warminboxes.com/surbl-checker) runs, so you can reproduce this on your own domains in a browser tab. |
| Why not bounce data | Only ~1 listed domain in 5 ever produces a bounce that reveals the listing. Our [bounce analyzer](https://warminboxes.com/bounce-analyzer) classifies the ones that do. |
| Validation | 5 domains known to be listed all returned positive; 3 known-clean controls all returned clean |
| Query failures | None. Every domain returned a definite answer |
| Platforms | Two sending platforms, pooled, because the question is about domains, not tooling |

## What this study does not show

- One blocklist, not all of them. This tests SURBL. Spamhaus, UCEPROTECT and the rest behave differently and carry different weight with receivers. Check those separately with the [Spamhaus DBL checker](https://warminboxes.com/spamhaus-checker) or run a domain against all twenty at once in the [blacklist checker](https://warminboxes.com/blacklist-checker).
- One fleet, one window. 2,876,059 sends over 30 days to 29 July 2026, on cold-email infrastructure. A transactional or newsletter sender has a different risk profile and should not read these numbers as theirs.
- Observational, not randomised. Domains were not assigned to be listed. Test 1 reduces this by using each domain as its own control, but a listing is still something that happened to a domain rather than something we did to it.
- The zero is unmeasured, not clean. The third-party SMTP row reports no blocklist bounces because that channel does not surface them, so its real cost is unknown and is excluded from any conclusion about impact.
