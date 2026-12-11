# influence-takedowns

Reads Google's quarterly influence-operation takedown bulletins (Q1 2020 to Q3 2026), splits them into entries and counts what they say. Case file 0515 at https://blackhatandco.com/case-influence-takedowns.html

Headline result: China-linked entries are 70% of the YouTube channels removed (306,172 of 435,844) and 12% of the entries (113 of 943). Russia-linked entries are 13% of the channels and 33% of the entries.

## Use

    pip install beautifulsoup4 lxml
    python tagbulletins.py fetch   --out data    # downloads each bulletin once; robots.txt checked, 3 s apart (about 3 minutes)
    python tagbulletins.py parse   --out data    # entries.csv, bulletins.csv
    python tagbulletins.py analyze --out data    # summary.json: every figure on the case page

`analyze` runs on the CSV files in `data/` alone, so you can reproduce the figures without downloading anything.

## What is here

- `tagbulletins.py`: the script. Python 3.9+.
- `PREREGISTRATION.md`: the seven questions and their rules, written before any table was computed, with the amendments made afterwards.
- `data/entries.csv`: one row per bulletin entry: counts of assets, the country Google linked, languages, short "supportive of" / "critical of" phrases, two keyword flags, the bulletin link.
- `data/bulletins.csv`: the 27 bulletins with the dates as printed on each page.
- `data/capture.json`: every request made, its status and a fingerprint of each saved page.
- `data/summary.json`: all the figures.

The bulletin text is Google's and is not included. Run `fetch` to get it. Google edits its pages, so a later download may differ from ours (taken 11 December 2026).

## Limits

One platform. Attribution is Google's statement and is not checked. Entries stand in for campaigns. The parser reads one repeated sentence form, and a change of wording changes what it finds. See the case page for the full list.

Licence: MIT (code). The data are facts extracted from public pages.
