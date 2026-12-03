# Method: A study of TLDs for cold email, ranked by how often they recur on abuse lists

WI-RESEARCH-2026-005. Cut from https://warminboxes.com/blog/tld-reputation-cold-email, which is the authoritative text.

## How the report ranks TLDs

The report checks 52 TLDs against 8 independent sources that publish where abuse concentrates. A TLD’s **flag count** is how many of those sources name it, and the tier follows from the count: none, one, or two or more. A TLD that several unrelated sources keep naming is not one researcher’s opinion.

| Source | What it is | TLDs it names here |
| --- | --- | --- |
| Interisle / CIC | Interisle Consulting’s phishing and malware landscape studies, published through the Cybercrime Information Center | 24 |
| CIC 2026 quarterly | The Cybercrime Information Center’s 2026 quarterly TLD abuse data | 24 |
| Spamhaus | Its ranking of the most abused top-level domains | 22 |
| Palo Alto Networks | Palo Alto Networks’ threat research on abused TLDs | 16 |
| Cloudflare | Cloudflare’s data on the TLDs behind malicious and spam email | 13 |
| Kaspersky | Kaspersky’s spam and phishing reporting | 8 |
| NetBeacon | The NetBeacon Institute’s DNS abuse measurement | 7 |
| APWG | The Anti-Phishing Working Group’s phishing activity reporting | 3 |

The report records whether each source names a TLD, not the figure the source gives it, so it is a count of agreement, not a score.

Look up a TLD

## What our own sending measured

The report says where abuse concentrates. Our [Google sender-reputation study](https://warminboxes.com/research/google-sender-reputation) says what a TLD cost in cold email: how often Google refused mail with its permanent “very low reputation of the sending domain” verdict (550 5.7.1), as a share of every send, over 30 days to 8 October 2026.

| TLD | Sends | Google reputation refusals | Refusal rate | Against .com |
| --- | --- | --- | --- | --- |
| .com | 1,400,294 | 1,171 | 0.084% | baseline |
| .co | 528,352 | 775 | 0.147% | 1.8× |
| .org | 848,956 | 1,497 | 0.176% | 2.1× |
| .link | 197,451 | 2,619 | 1.326% | 16× |

From the [study](https://warminboxes.com/research/google-sender-reputation)’s data, which is downloadable there. .info is left out: all of its sends ran on an estate that cannot surface this refusal, so its zero means no visibility, not no refusals.

- **.com is the baseline for a reason.** It drew the refusal least often of every TLD we sent from, and it is why every prewarmed order we sell comes with one: Every prewarmed order includes a free prewarmed .COM/.CO domain, already warmed and DNS-configured.
- **.link is the warning about flag counts.** One source in the report, and 16× the .com refusal rate in our sending. Inside a single client, where the copy and the list are the same, .link refused 4,160 times as often as .com. We stopped buying it, and 68 .link domains still placed with clients are being retired on a schedule.
- **.org and .co are not free passes.** Neither is in the report’s rated list, and both refused more than .com in our sending: .co 1.8×, .org 2.1×.
- **.info has history.** Three sources in the report name it, and in June 2026 SURBL listed .info domains on Microsoft and Azure infrastructure in large numbers. [What happened](https://warminboxes.com/blog/surbl-info-domains-microsoft-azure). We stopped buying new .info too.

## What a flag does not tell you

- **It is not a reputation score.** Google and Microsoft keep their own reputation data and do not publish it. A flag says abuse researchers see abuse concentrated in a TLD; what any receiver does with that is private.
- **It is not about your domain.** A burned .com is still burned, and a well-run domain on a flagged TLD can send. The flag is the odds you start with, not the result you get.
- **It moves.** TLDs change hands, registries change prices and abusers move to wherever is cheapest this year. This is the November 2026 picture, dated as such.
- **Prices are list prices.** Namecheap first-year prices are standard (non-promotional) prices. Registrars change them often, and promotions come and go.

For a domain problem the TLD does not explain, describe it to the [WarmInboxes Free MCP](https://warminboxes.com/plugins/free-mcp), which runs the checks in order and says when a new domain is, and is not, the answer.

Download the report

Every TLD, its sources and its prices. The JSON carries the same rows as the tables on this page, with the flag count and tier worked out for you. Free to reuse under CC BY 4.0 with a link back.

[PDF report](https://warminboxes.com/research/tld-reputation-2026-11.pdf)[JSON data](https://warminboxes.com/research/tld-reputation-2026-11.json)
