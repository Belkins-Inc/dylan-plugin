# Capacity: can the senders carry the goal

Turn leads into messages, and messages into sender days, with Dylan's real limits
(`list_mailboxes`, `get_warmup`, `list_linkedin_accounts`; `get_behaviour` has the rules in full).

## The numbers

- **Messages needed** = leads times the steps on each channel. Every step spends capacity, not only
  the first touch; count a conditional step at the share expected to fire.
- **A mailbox** sends at most its daily limit (20 a day, the most a Dylan mailbox takes), on the
  strategy's send days only. Warm-up notes come out of the same limit: a warmed mailbox keeps 8
  notes a day going, so it carries 12 outreach emails; one still on the ladder (`get_warmup` gives
  its day) carries far less.
- **Outreach grows, it does not jump**: a mailbox writes at most a quarter more outreach than on its
  busiest day of the last fourteen, and never less than 15 (at 20 a day this binds only a mailbox
  back from a long pause).
- **The ladder**: a mailbox not yet warmed climbs for thirty sending days, counted on every day it
  sends warm-up, weekends included: three days of warm-up alone, a trickle of one to three outreach
  emails a day to the end of its second week (about 20 in all), then about a quarter more each day
  up to what its limit leaves beside warm-up (10 a day at 20, from about its 20th day; 12 once
  warmed on day 30). Plan on a new mailbox carrying a test batch in its first three weeks.
- **The receiving providers' budgets**, per sending domain and day: at most 100 outreach emails to
  Microsoft-hosted leads (50 from a domain under 60 days old) and 300 to Google-hosted ones, 700 in
  all. At 20 a day per mailbox these bind only a domain with many mailboxes. More volume means more
  mailboxes and domains, never a higher limit.
- **LinkedIn**: each account up to 15 invitations and 40 messages a day by default, on send days.
  One invitation per lead, so an account opens at most about 75 leads a week.
- **One recipient company**: a project sends at most a few emails a day to one company's domain
  (3 by default), across all its mailboxes and strategies; it binds when several people at one
  company are enrolled.
- **Dylan's own brake**: a mailbox starts each day only as many new leads as their whole
  sequences fit its daily limit (a four-email plan on 20 a day: about five new leads), and sends
  follow-ups before first emails. Enrolling more than the mailboxes carry does not break sequences;
  it starts the extra leads days or weeks later. The arithmetic still decides when the goal is met.

These rules change; `get_behaviour` (limits and pacing) is where they stand today, and wins over
the figures here.

## Worked example (Dylan's defaults)

250 leads on a four-step email plan are 1,000 messages. Four new mailboxes send about 80 in their
first two weeks on the ladder and about 160 in the six days after; from then on the four carry about
40 a day (48 once warmed), so the last step goes out around the ladder's 38th sending day.

The other way round: a goal needing 1,000 leads a month on four steps is 4,000 messages in about 21
sending days, about 190 a day. A warmed mailbox gives 12 a day, about 250 of them: the month needs
sixteen warmed mailboxes, on at least two domains so that the Microsoft-hosted leads (100 a domain)
are not what binds, and 67 LinkedIn account days if every lead gets an invitation.

## Write it down

A `decision` note on the strategy: the leads, the messages, the senders, the days, the date the last
step goes out, and the `targetActive` set from it. Where the senders fall short, the options go to
the person before anyone is enrolled.
