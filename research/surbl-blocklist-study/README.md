# Does a SURBL listing actually hurt cold email? We tested 2,817 sending domains

**Study ID:** WI-RESEARCH-2026-001
**DOI:** https://doi.org/10.5281/zenodo.24765662
**Published:** 2026-10-07
**Fieldwork:** 30 days to 29 July 2026
**Licence:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
**Study page:** https://warminboxes.com/research/surbl-blocklist-study

A DNS sweep of every live sending domain, not a sample. 43.3% were listed, and reply rate barely moved: 1.14% to 1.16%. Includes the three mechanisms we diagnosed SURBL grouping domains on (shared keyword, redirects to one master, shared nameserver zones) and the fix for each.

## Cite as

WarmInboxes (2026). Does a SURBL listing actually hurt cold email? We tested 2,817 sending domains. WI-RESEARCH-2026-001. https://doi.org/10.5281/zenodo.24765662. https://warminboxes.com/research/surbl-blocklist-study

## What the data holds

- Domains and SURBL-listed domains per estate
- Sends and blocklist bounces per estate

## Files

| File | Format | Contents |
| --- | --- | --- |
| data/surbl-blocklist-study.json | application/json | The estate table, one object |
| data/surbl-blocklist-study.csv | text/csv | Domains, listed, sends and bounces per estate |

The same files are served at https://warminboxes.com/research/surbl-blocklist-study.json, https://warminboxes.com/research/surbl-blocklist-study.csv.

## Method

See methodology.md, cut from the study page, including what the study does not show.

Produced by WarmInboxes (https://warminboxes.com) from its own sending infrastructure. Reuse is welcome under CC BY 4.0 with attribution to WarmInboxes and the study ID.
