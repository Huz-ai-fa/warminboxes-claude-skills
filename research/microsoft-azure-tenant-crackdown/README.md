# Microsoft’s Azure tenant crackdown and the 550 5.7.237 bounce: what three fleets showed

**Study ID:** WI-RESEARCH-2026-004
**DOI:** https://doi.org/10.5281/zenodo.24765671
**Published:** 2026-11-06
**Fieldwork:** 20 October to 8 November 2026
**Licence:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
**Study page:** https://warminboxes.com/research/microsoft-azure-tenant-crackdown

From 29 October 2026, senders across sequencers began seeing a new Microsoft bounce, 550 5.7.237, and the worst hit had whole tenants refused with 550 5.7.708. Segment 1, 1,500+ customer tenants at 25 users: no blocks, no licence wipes. Segment 2, 142 dense tenants at 50 or 100 users: outbound refused from 20 October, half of all mail bouncing at worst, back under 1% by November. Segment 3, our own fleet: a step, still around 1%. Tenants younger than 10 to 14 days look like the line.

## Cite as

WarmInboxes (2026). Microsoft’s Azure tenant crackdown and the 550 5.7.237 bounce: what three fleets showed. WI-RESEARCH-2026-004. https://doi.org/10.5281/zenodo.24765671. https://warminboxes.com/research/microsoft-azure-tenant-crackdown

## What the data holds

- Agency fleet sends and bounces per day
- Agency fleet sends and bounces per workspace and per inboxes-per-domain configuration
- Segment 1, customer tenants at 25 users: tenant count, average and peak daily sends, bounce range, tenant blocks, licence wipes, and fleet totals with the formula
- Segment 2, dense customer tenants at 50 or 100 users: failed recipients and 5.7.708 rejections per day, sends and bounces in two Exchange trace windows, tenants with 5.7.708 per day to 8 November, licence status
- Segment 3, our agency fleet: sends and bounces per day, per workspace and per inboxes-per-domain configuration

## Files

| File | Format | Contents |
| --- | --- | --- |
| data/microsoft-azure-tenant-crackdown.json | application/json | Every table on the study page, counted and estimated figures labelled, one object |
| data/microsoft-azure-tenant-crackdown-days.csv | text/csv | Agency fleet sends, bounces and bounce rate per day |
| data/microsoft-azure-tenant-crackdown-configs.csv | text/csv | Agency fleet sends, bounces and bounce rate per inboxes-per-domain configuration |
| data/microsoft-azure-tenant-crackdown-segment-2-days.csv | text/csv | Segment 2: failed recipients and 5.7.708 rejections per day, 20 to 30 October, all 142 tenants |
| data/microsoft-azure-tenant-crackdown-segment-2-traces.csv | text/csv | Segment 2: sends, bounces and 5.7.708 in the two Exchange trace windows |
| data/microsoft-azure-tenant-crackdown-segment-2-watch.csv | text/csv | Segment 2: tenants with any 5.7.708 per day, 31 October to 8 November |

The same files are served at https://warminboxes.com/research/microsoft-azure-tenant-crackdown.json, https://warminboxes.com/research/microsoft-azure-tenant-crackdown-days.csv, https://warminboxes.com/research/microsoft-azure-tenant-crackdown-configs.csv, https://warminboxes.com/research/microsoft-azure-tenant-crackdown-segment-2-days.csv, https://warminboxes.com/research/microsoft-azure-tenant-crackdown-segment-2-traces.csv, https://warminboxes.com/research/microsoft-azure-tenant-crackdown-segment-2-watch.csv.

## Method

See methodology.md, cut from the study page, including what the study does not show.

Produced by WarmInboxes (https://warminboxes.com) from its own sending infrastructure. Reuse is welcome under CC BY 4.0 with attribution to WarmInboxes and the study ID.
