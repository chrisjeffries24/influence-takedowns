# Pre-registration, written 11 Dec 2026 before any analysis table was computed

Source: Google's quarterly TAG / Influence Operations bulletins, Q1 2020 to Q3 2026 (27 bulletins, 943 entries, fetched once with robots.txt checked).
Not used: Meta's Adversarial Threat Reports. Meta's robots.txt prohibits automated collection without written permission, so we did not collect them.

What was already seen before this file was written: the per-quarter YouTube channel totals (used only to check that the parser reconciles with an independent count of every "N YouTube channels" phrase on each page).

## Questions and the rule for each

Q1. How big is a typical takedown, and how skewed is the list?
    Rule: median and mean channels per entry that names YouTube channels; share of all channels in the 10 largest entries.

Q2. Which attributed countries account for the channels?
    Rule: group by the first country named after "linked to". Report entries and channels per country; China + Russia combined share.
    Entries with no country named are a separate "not stated" group, never guessed.

Q3. Is the bulletin getting more or less specific over time?
    Rule: share of entries with no attributed country, per calendar year. 2026 is Q1 to Q3 only and is marked partial.

Q4. Is the volume rising?
    Rule: entries and channels per calendar year, then the same with the single largest China entry removed from each quarter, so one batch cannot carry the trend.

Q5. How persistent are the big actors?
    Rule: number of the 27 quarters in which at least one entry names China, Russia, Iran. Entries are called "ongoing" only if the page says "ongoing investigation".

Q6. Whom do the campaigns praise and attack?
    Rule: fixed keyword buckets on the "critical of" text: Ukraine; United States; the West/NATO/EU/Europe/France; a domestic government or politicians (text contains "government" or "politicians" or "opposition" and the country named is not Russia or China). A bucket is a count of entries, an entry may be in several buckets.

Q7. How long after the quarter ends does Google publish, and how much is edited later?
    Rule: days from quarter end to the first-published date on the page; days from published to "last updated" where that is later.

## What this cannot show (written in advance)
- These are what Google chose to disclose, not how much influence activity exists. A rise can be better detection, not more activity.
- Channel counts measure accounts removed, not reach or effect. The bulletins say nothing about views, except in a few entries we did not use.
- Attribution is Google's statement. We cannot check it, and we do not restate it as fact.
- Entries do not name channels, so nothing here identifies a private person.

## Amendments made after seeing results (dated 11 Dec 2026)
- Q6: the fourth keyword bucket was written as "a domestic government". A keyword cannot tell domestic from foreign, so it is reported as "a government or politicians (attributed country not Russia or China)". The keyword lists themselves are unchanged. In the first run the "United States" pattern matched the pronoun "us" because it was case-insensitive; patterns are now case-sensitive, and the numbers on the page are from the corrected run.
- Q7: the planned "days from quarter end to publication" figure was replaced by a count of date problems, because 9 of 27 pages show a publication date before the quarter ended.
- Exploratory, not pre-registered: the share of channels in entries that use the word "spam", added after reading entries.
- The CSV in the download holds two keyword flags (spam_wording, mentions_engagement) instead of the bulletin sentences, which are Google's text.
- The advance note under "What this cannot show" that a few entries mention views was wrong: on reading the two keyword hits, none of the 943 entries reports views or reach.
