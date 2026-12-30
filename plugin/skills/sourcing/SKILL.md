---
name: sourcing
description: Finds the companies of an approved segment and the people inside them. Counts first (free), searches a page at a time from where the last search stopped, records every search with its cost, saves and judges companies, keeps only the people who fit a persona, and reads company sites and directories for the facts and signals copy needs; keeps the people straight (duplicates merged, departures marked, employers checked). Use when a segment needs companies, a strategy needs people at qualified companies, or a company cannot be judged from what is stored.
---

> In Claude Code, run every tool this skill names with the `dylan` command: `dylan call <tool> name=value`, its fields in `dylan tool <tool>`, signing in with `dylan login` (the `using-dylan` skill).

# Sourcing

Sourcing spends money, so it runs only on a segment the person approved (`segment-design`,
"Propose, then stop"). Every paid tool states its price in its description, and `quote_data` (free)
gives the most a batch can cost; quote it before a batch, and tell the person what it will cost.

## Read first

- `get_brief`: rules and exclusions, decisions, what the last session left.
- `list_segments`, `list_sources`: each source's query, where its searches stopped, what they found
  and cost.
- `list_personas`, and `get_strategy` for the strategy you are filling: its segments, its persona
  ladder in priority order, how many people per company.
- **Before any paid call, what is already held**: the project's companies and contacts, earlier
  calls (`get_provider_call`), and the shared cache (`get_cached_company`, `get_cached_person`,
  `list_cached_people`), free. Which tool answers which question, and its price: `data-sources`.

## Where the next contacts come from: cheapest first

Decide before spending, and write the reason in one sentence (a note or the hand-over):

1. **Qualified companies nobody has looked inside yet** for this strategy: no market is bought,
   only people.
2. **People off the segment**, with no company named: only when the persona's titles are
   self-qualifying (`persona-design`) and the segment is defined by industry and country alone.
   Each person's employer must still pass the segment.
3. **More companies** from the source, from where its last search stopped.
4. Nothing left: the source is exhausted. Do not widen the segment yourself: propose a looser
   definition to the person, with what was exhausted and what it produced.

## Rules for every paid call

- **Count before paging, page small before paging wide.** `count_companies` and `count_people` are
  free. Adjust the query until the count is the market you meant (millions means a filter is
  missing; zero means a value is misspelled). Then a first page of about 25, read it, then wider.
- **Tie the call to its work**: pass the segment, source, strategy or company it is for, so its cost
  lands on that work.
- **Record every search** with `record_search`, straight after the call and before anything else:
  the kind (companies or contacts), the source or strategy, what was asked, how many results, how
  many were new, how many were already held, the call ids the tool answered, and the cursor where
  the next search picks up. A search not recorded is money nobody can see, and the next session
  pays for it again.
- **Never pay twice.** The same search within a month is refused unless you ask for it again on
  purpose; a page you paid for and lost is read back free with `get_provider_call`. A profile read,
  a person matched, a company enriched or a web page read before, by anyone, is answered free from
  the cache (`cached: true`).
- **One source, one query.** A different query is a different source, or its searches mean nothing.
- Never invent a company, a person, a domain or a title. A company row without a domain is dropped.

## A. Companies for a segment

1. **The source** exists with its query (`save_source`). Put the hard rules into the query where the
   search can filter on them: excluded countries, industries, sizes.
2. **Count** with the same query; set the estimate on the source.
3. **Search** a page at a time with `search_companies`, the source in its refs and offset 0 every
   time: each page leaves out every company the source already bought, on any day, so the next
   page is always the companies nobody bought for it. The index's order moves from day to day, so
   an offset saved yesterday would pay for rows twice and skip others; another offset is refused.
4. **Record** the search (above).
5. **Save** with `save_companies`: the domain (the company's own site), name, country as two
   letters, size, industry, the company's LinkedIn page (the people search inside a company needs
   it), the time zone where the head office makes it plain, and the rest as facts with their
   source (what they do, founded, company type). `countryKept` on a row of the answer says its
   country was not saved and why (its state or its LinkedIn page says another): check it.
6. **Judge** with `judge_companies`, every verdict with its source and search (`segment-design`,
   judging). A search's industry label is loose (a garage labelled software): judge what the
   company does, from its description or its site.
7. Repeat until a page comes back empty; then the source is exhausted.

## B. People for a strategy

1. **The ladder**: the strategy's personas in priority order, with their titles and excluded
   titles. Search for the whole ladder at once.
2. **Which companies**: qualified companies in the strategy's segments
   (`list_segment_companies`, status qualified) that have a LinkedIn page and no people for this
   strategy yet. A company with no page cannot be searched inside: find its page first
   (`get_cached_company` by domain, free; then `enrich_company`) or leave it. People bought there
   before are listed free by `list_cached_people`: take those who fit before searching.
   Another way in, when the segment is defined by industry, country and size: `look_up_people`
   (free) with the ladder's titles, then `match_person` for those who fit (`data-sources`).
3. **Search inside each company** with `search_people`, naming the company, about three times the
   strategy's people-per-company cap. Record each as a contacts search with the strategy and the
   company.
4. **Keep only people who fit**: still at the company; the title fits a persona — the persona's
   title is the role itself, not a word in front of another role ("Principal Accountant",
   "Marketing Director Assistant", "Principal Trumpet"), not inside what a role is over ("Assistant
   to the CEO"), and not behind Vice, Assistant, Associate, Deputy, Regional, Junior or Former
   ("Vice President"); a director alone ("Directeur", "Direktør") is the head of the company, not
   a director of a function ("Directeur Marketing"); word order does not matter ("Manager of
   Supplier Diversity" is a "Supplier Diversity Manager");
   one role of several joined by "and" or a comma is enough (the first rung that fits is their
   persona); no excluded title; within the cap, highest rung first. People who do not fit are not saved: the search's counts keep the record.
5. **Save** with `save_contacts`: the LinkedIn address in its plain form
   (`https://www.linkedin.com/in/<name>`, no query, no trailing slash), first and last name, title,
   the company's domain, country and time zone where plain, and facts (time in role, the rung the
   title matched). No email yet. Nobody stands yet.
6. **Look at each person yourself, then stand them** ("Look at each person yourself before they
   stand", below). Only the people you looked at and who passed stand for the strategy with
   `stand_contacts`: candidates, with their persona. Those who failed are marked rejected, with
   what you saw as the reason.
7. **Addresses** next: the `email-finding` guide. A person with a LinkedIn profile and no address
   can still go on a LinkedIn-only plan.
8. A saved person who turns out wrong for the strategy is marked rejected with the reason, and never
   looked at again.

## Look at each person yourself before they stand

A search's row or a match is a claim, not a lead. The rows behind `search_people`, `look_up_people`
and `match_person` can be months old, name a namesake, carry a title the person left, or sit at a
company the filter let through. **By default, nobody stands as a candidate, and nobody is enrolled,
until you have looked at them yourself**: in a session with the person and in a scheduled run
alike. A scheduled run may not read profiles, so it stands nobody: it leaves them for a session
and says how many wait. Only the person saying so in this session ("enrol them without checking, I have looked")
lifts it, for that batch, and `end_session` says so. A filter, a count, a title match or Dylan's own
check before the first step is not your look: that check comes days later, after the copy is
written and the lead is counted as in hand.

For each person you mean to stand (the batch you will enrol, not every row a page bought):

1. **Read their profile as LinkedIn shows it now**: `enrich_profile` with their LinkedIn address and
   the contact in its `refs` (1¢, free when anyone read it in the last 30 days;
   `get_cached_person` first). Dylan's check before the first step reads the same profile. A search
   row never stands in for it, and a `match_person` record carries no fresh profile either: read it
   the same way. A person with no LinkedIn profile cannot be looked at this way: say so, and stand
   them only on the person's word or on another page that shows them there today (the company's
   own team page, read with `read_page`).
2. **Check, on that profile**:
   - **The employer**: a current position at this company — its LinkedIn page or its site, not a
     name that only looks alike; no newer full-time job elsewhere in the headline.
   - **The role**: the title today, not the search's, fits a rung of the strategy's ladder
     (`get_strategy`, `list_personas`), at the level the persona means; read the headline and the
     position's own words, not only the title.
   - **The territory**: where they sit and what the title covers is inside the strategy's region
     (`persona-design`, "Judge the role's territory").
   - **The person**: a real profile (a name, a photo or a history, not a placeholder or a
     recruiter's shell), and not someone the project already holds under another profile
     (`list_contacts` by last name, `list_duplicate_contacts`).
3. **Check the company once per company**, not per person: what it does fits the segment, from its
   description or its site rather than the search's industry label, and its size on the profile's
   employer or `enrich_company`, not the search's band (a size filter leaks).
4. **Decide and record**: passed → `stand_contacts` candidate, with what you checked written on the
   contact's facts through `save_contacts` (its LinkedIn address, and
   `{"checked": {"value": "current at <company> as <title>", "source": "profile read", "note":
   "<date>"}}`); failed → rejected with what the profile showed as the reason ("LinkedIn shows them
   at Acme since 2026-03", "Project Engineer, not COO"); left the company → `mark_departed` with
   what the profile showed.

When you hand over (`end_session`, a summary, a message to the person), say how many you looked at,
how many passed, and why the others were dropped. Never say a list is ready, fine or good to send
without that.

## C. Keeping people straight

- **Before paying for people at a company**, `check_dnc` (free) with its domain: a company on
  do-not-contact is never written to, so never sourced.
- **One person saved twice** (two addresses, or a profile and no profile, at one company):
  `list_duplicate_contacts` lists them, those with a live lead first. Show the person each group
  and merge on their yes with `merge_contacts`: the contact that stays is the one with the
  profile, the checked address or the lead further along. When both have a live lead the merge
  stops one: run it with `dryRun` first, and name the lead to stop (the refusal suggests the one
  that has sent less). Save every person with their LinkedIn address so it does not happen again.
- **Two people of one name** at one company (two profiles, two valid addresses): on the person's
  word, `mark_namesakes` with how you know. The pair leaves `list_duplicate_contacts`, and
  `enroll_leads` starts each beside the other. Never merge them: a merge deletes one.
- **Someone who left the company** (their profile shows another employer, a reply said so):
  `mark_departed` with how you know. No strategy enrols them again; a live lead of theirs is named,
  not stopped (`stop_lead` it if it should end). Where they went is a new contact at the new
  company, saved with `save_contacts` and judged there like anyone else.
- **Whether they still work there**, before a strategy writes to someone found long ago:
  `check_employer` reads their profile now (a yes first; it costs a profile read). current goes on;
  departed is marked for you; unconfirmed holds their leads, and its note says why. current is what
  their profile says, not proof: whoever left and never updated it reads current too, so for someone
  who matters read the company's own team page as well. When the person
  knows better (the company's team page lists them), `check_employer` with `confirm` and how they
  know lets the held leads go; `unconfirm` takes a confirmation back, and with `clearLinkedin` takes
  off a profile that is a namesake's. When the profile is under another person's name
  (`wrongProfile`), no LinkedIn step goes to it and `confirm` alone is refused: ask the person whose
  it is, then `samePerson` (theirs, under a short name or another surname), `linkedinUrl` (their own,
  in its place) or `confirm` with `clearLinkedin` (it comes off, emails alone go).

## D. Facts and signals from the web

When a company cannot be judged from what is stored, or copy needs a real signal, read its own
site. Your own web search is free: use it to find the page that holds the answer, then read that
page. `read_page` reads one page as text for a small price, free when anyone read it in the last
two weeks; `map_site` lists a site's pages when your search does not find the one you need. Size,
locations, branches and the group a company belongs to come cheaper from `enrich_company` than
from its pages. How to choose pages, and how to read a directory:
[references/web-research.md](references/web-research.md).

## E. Companies from Trustpilot reviews

A company's own customers describing a problem is the strongest reason to write to it, and the
review text is copy material nobody else has. The source is of kind `trustpilot`; what is bought is
reviews, and companies come out of them. Ordering, checking and collecting, and what it costs:
`data-sources`.

1. **The source** (`save_source`, kind `trustpilot`), its query the filter without the limit, its
   instructions what makes a qualified company and which signal to keep.
2. **Order** a small first wave (`order_reviews`, 50 to 100 reviews), from the second wave
   excluding the Trustpilot ids already held (the companies' "trustpilot_id" facts). Respect an
   exclusion on rating. Leave the order id in a `todo` note.
3. **Check, then collect** once (`check_reviews_order`, `collect_reviews`).
4. **Record the search** with both call ids, the reviews and the companies new and held, and how
   many reviews each company took ("wave 2: 100 reviews, 97 companies").
5. **Save** each company: its domain, name, `source` trustpilot, and facts: "trustpilot_id",
   "trustpilot_url", "trustpilot_category". The Trustpilot country is where it registered, not
   always its head office: set the country only when the site plainly says it.
6. **Judge** with the signal on the verdict: the rating as a number, the review count, the
   category, the top complaint in the customers' words with how many of the reviews read say it,
   one short quote. The complaint must connect to what the client sells; under about five recent
   reviews is thin evidence — say so. Never invent a complaint or a quote.
7. **Enrich** the kept ones: their LinkedIn page and size (`enrich_company`), so people can be
   found inside.

## Before you stop

- Every search recorded; every source whose state changed described in its instructions.
- An `insight` note for what the next session needs (a filter that did not narrow, a sub-industry
  that produced only agencies, a better title list).
- `end_session`: companies found, qualified and disqualified per source, people added per strategy
  (how many you looked at, how many passed, why the rest were dropped), what was spent, what is left
  in each source, what to do next.

## Common mistakes

- Searching before the person approved the segment.
- Company filters given where the search reads them as the person's own location, or the other way
  round: read the tool's schema for which field is the company's.
- Paging wide before reading the first small page.
- Country written as a name ("United Kingdom") where two letters (GB) are needed.
- Qualifying from the search's industry label alone.
- Saving former employees, or people whose title only shares a word with the persona.
- Standing people as candidates, or telling the person the leads are fine, from search rows and a
  title match without having read each one's profile.
- A search not recorded, so its cursor never moves and the next session pays for the same page.
- Paying for a company, a person or a page the cache already holds.
- Counting reviews as companies, or a Trustpilot country as the head office.
- Merging two contacts on a hunch: only the person can say they are one person.
- Marking someone departed without saying how you know.
