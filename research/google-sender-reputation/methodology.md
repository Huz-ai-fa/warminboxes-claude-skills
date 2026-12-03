# Method: A study of top-level domains by sends

WI-RESEARCH-2026-003. Cut from https://warminboxes.com/research/google-sender-reputation, which is the authoritative text.

## Why we ran it

Several campaigns hit volume ceilings in the same fortnight, with domains going quiet and bounce rates climbing. The question put to us was whether the infrastructure was at fault.

The verdict behind it is one of the few in email with no appeal. Google returns `550 5.7.1 … very low reputation of the sending domain`, it is permanent, and it attaches to the *domain*. Warming does not clear it. Moving the mailbox to another tenant does not clear it. There is no form to fill in and no counterparty to argue with, so prevention is the only lever there is, and the only questions worth asking are what it costs and what predicts it.

An earlier look at this had eliminated seven candidate causes and left copy and audience standing. It was five weeks old and predated a round of retirements aimed at this exact verdict, so it needed redoing rather than citing.

## Method

| Population | Every send we made in the window: 3,415,449 across 34 client workspaces with 5,000 sends or more. Not a sample. |
| --- | --- |
| Signal | The bounce text itself, matched the same way our daily retirement scan matches it, so the study and the automation cannot disagree about what counts. |
| Window | 30 days to 8 October 2026 |
| Rate floor | A domain needs 50 sends before it carries a rate. The verdict can only fire when the recipient is on Gmail or Workspace, so a domain with three sends and one refusal has measured who it wrote to, not its own reputation. |
| Denominator | Sends, not bounces. Against bounces, a quiet domain whose few bounces happen to be Google-issued reads as catastrophic and a loud one reads as fine. The [bounce analyzer](https://warminboxes.com/bounce-analyzer) splits a real mailbox the same way. |
| Not measured | Placement. 98% of sends produce neither a bounce nor a reply, and inbox, spam folder and silent discard are indistinguishable inside that. This study measures refusals, which are loud, and says nothing about the quiet majority. |

## What this study does not show

- The infrastructure table is not a controlled comparison. The TLD result is held inside single clients. The estate result is not held inside anything: our Azure estates carry more of the bad TLDs than our Google ones do, so some unknown part of that 31× is the TLD finding wearing a different hat. Do not read it as “Azure inboxes are 31 times worse”.
- One receiver, not all of them. This is Google’s verdict on a domain. Microsoft, Yahoo and the gateways decide differently and on different signals. The [placement log](https://warminboxes.com/research/inbox-placement-log) measures the Microsoft side.
- A quarter of our sending is invisible to it. 979,576 sends a month run on estates that cannot report this verdict. Every rate here is computed over what we can see.
- Observational, not randomised. No domain was assigned a TLD to see what would happen. The within-client tables are the strongest control available in live sending, and they are not an experiment.
- The totals do not reconcile to the last digit. The estate rows were pulled minutes apart from the fleet count and carry 110 sends and 1 refusal more than it; the TLD rows cover five TLDs and leave a tail of 11,400 sends on others out. Neither moves a conclusion, and both are better printed than reconciled away.
