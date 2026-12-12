# Sources, attribution and known gaps

Compiled 12 December 2026. Nothing here is invented: a time that
is not published is listed as `TBD`; a session that did not happen
(cancelled race) has no line.

## License of this compilation

The compilation in this repository (season files, generated JSON,
results) is dedicated to the public domain under **CC0 1.0
Universal** (see `LICENSE`).

## Primary source: Wikipedia (CC BY-SA 4.0)

Everything was compiled from Wikipedia, and nowhere else.
Race start times 2010-2026 come from the Italian Wikipedia
season calendar tables ("Ora locale", circuit-local time,
converted to UTC; 2026 rounds 2-9 are scheduled times, the
only Wikipedia times for those rounds; one 2026 practice time
from the Japanese round article). The rest is from the English
Wikipedia: season articles (`2010 GP3 Series` … `2018 GP3 Series`,
`2019 FIA Formula 3 Championship` … `2027 …`) for calendars,
summaries, entries and standings matrices, and round articles for
full classifications, fastest laps, standings after each race and
session start times stated in prose ("held on … at HH:MM local
time (UTC±N)"), converted to UTC.

Attribution, as required by CC BY-SA 4.0: *"Formula 3 / GP3 Series
calendars, results and session times compiled from Wikipedia
(en.wikipedia.org, it.wikipedia.org, ja.wikipedia.org), licensed under CC BY-SA 4.0."*

No FIA / fiaformula3.com page, Ergast/Jolpica, or any aggregator
was used. The era compilers and cached wikitext are kept with the
Momentum sync tooling at `~/workspace/sportcal-sync/f3-build/`
(era-gp3a/gp3b/f3a/f3b, each with a REPORT.md documenting
verification, overrides and gaps) for auditability.

## Coverage per era

| Era | Rounds | Session times | Notes |
|---|---|---|---|
| GP3 2010–2014 | 41 | None (all TBD) | 2011 qualifying classifications missing 7/8 rounds (omitted). Monaco 2012 Thu–Sat; Ricardo Tormo 2013 standalone, both races Sunday. |
| GP3 2015–2018 | 35 | None (all TBD) | Monza 2017 Sprint cancelled; two sprint classifications matrix-derived (Spa 2015, Budapest 2018). |
| F3 2019–2023 | 42 | 1/174 (Budapest 2020 Q) | Times audit: every round article searched; only that one stated time exists. 2021 three-race format; Sochi 2021 Sprint 2 cancelled; Macau non-championship excluded. |
| F3 2024 | 10 | 30/40 | Practice never timed in articles. |
| F3 2025 | 10 | 24/40 | Spa Feature abandoned (no winner, pole points only); Sakhir/Imola articles state no times. |
| F3 2026 | 9 | 3/38 | Bahrain cancelled; Madrid finale: 2 qualifying + Sprint + 2 Feature races. Round articles for rounds 2–9 do not exist yet — classifications matrix-based, no qualifying classifications, times TBD; recompile when articles appear. |
| F3 2027 | 10 | None yet | Dates only; debuts Saudi Arabia, Canada, Turkey. |

Totals: 18 season files (2010–2027), 157 rounds, 320 races,
635 session lines, 58 timed. Results files 2010–2026.

## Verification

Per era (details in the era REPORT.md files): final computed
drivers'/teams' standings equal the season-article championship
tables for every driver/team (documented exceptions only where
Wikipedia contradicts itself — e.g. Le Castellet 2019 sprint swap,
2016/2017 matrix total slips); every race winner cross-checked
season summary vs round article; standings after each race
cross-checked against round-article top-5 tables; txt race dates
equal round infobox dates.

## Known gaps (do not "fix" by inventing data)

- **Session times before 2024**: not published in the sources
  used (one exception above). All TBD.
- **Practice times**: never stated in round articles (all TBD).
- **2026 rounds 2–9**: no round articles yet (see above).
- **2011 qualifying**: classifications mostly absent.
- A few fastest-lap times are `null` where the article names the
  points recipient instead of the setter (documented per era).
- Alexander Smolyar 2022 nationality is `null` (neutral flag in
  the articles; not invented).
