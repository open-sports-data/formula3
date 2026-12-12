# Formula 3 — open data

Grand Prix calendars, results and session times for the FIA Formula
3 Championship and its predecessor, the GP3 Series, **2010 to the
present**, in plain text and JSON. Public domain (**CC0 1.0
Universal**): use it as you please, with no restrictions
whatsoever — including commercial use.

This repository is part of [Open Sports Data](https://github.com/open-sports-data),
an open home for sports calendars. It powers the
[Momentum](https://sportcal.github.io/) sports-calendar app, which
adds the value on top: the day and the time in your calendar, team
calendars, history and subscriptions. The data is the raw material;
the product is what is built on it.

GP3 and Formula 3 are **one competition** (the FIA Formula 3
Championship replaced GP3 for 2019; same ladder rung, same history),
so all 18 seasons live in this single repository, with per-season
round numbering.

## Contents

- `seasons/<year>.txt` — one plain-text file per season, the source
  of truth. Human-readable, one round block per Grand Prix.
- `json/<year>.json` — the same data as JSON, generated daily by a
  GitHub Action from the text files. **Do not edit the JSON by hand.**
- `results/<year>.json` — full session classifications, fastest
  laps and championship standings after every race (2010–2026).
- `tools/txt2json.py` — the converter (Python, standard library only).
- `SOURCES.md` — where every fact comes from, per era, and the known
  gaps. `LICENSE` — the CC0 dedication.

## The text format

```text
Round 1 | Bahrain Grand Prix | Bahrain International Circuit | Sakhir | Sprint: yes | Country: BH | Official: Bahrain Grand Prix
2027-03-12 TBD | Practice
2027-03-12 TBD | Qualifying
2027-03-13 TBD | Sprint
2027-03-14 TBD | Feature Race
```

- One `Round` header per Grand Prix, then one line per session.
  The header carries the country of the Grand Prix (ISO alpha-2)
  and the official event name (the plain Grand Prix name; no
  sponsor is ever invented).
- The circuit is the **official name of the circuit at the time
  the race takes place**; the city is the venue's town.
- Sessions: Practice, Qualifying, Sprint, Feature Race (2021: two
  sprints; Madrid 2026: two qualifying sessions and two feature
  races). The Feature Race carries the result
  (`Winner: … | Team: …`).
- Weekend shape by era:
  - **GP3 2010–2018:** Practice Friday, Qualifying + Feature Race
    (Race 1) Saturday, Sprint (Race 2) Sunday.
  - **F3 2019–2020:** Practice + Qualifying Friday, Feature
    Saturday, Sprint Sunday.
  - **F3 2021:** Sprint 1 + Sprint 2 Saturday, Feature Sunday
    (Sochi Sprint 2 cancelled).
  - **F3 2022–:** Sprint Saturday, Feature Sunday (Monaco:
    Practice Thursday, Qualifying Friday).
- All times are **UTC**. A session whose time is not published
  is listed as `TBD` — a time is never invented or approximated.
- A cancelled race has no line (Monza 2017 Sprint, Sochi 2021
  Sprint 2); Spa 2025's abandoned Feature race is listed timed
  without a winner.

## Coverage

| Era | Rounds | Races | Session times |
|---|---|---|---|
| GP3 2010–2018 | 76 | 151 | None published (all TBD) |
| F3 2019–2023 | 42 | 90 | 1 (Budapest 2020 qualifying, rescheduled) |
| F3 2024–2026 | 29 | 59 | Where stated in round articles (57); Practice always TBD |
| F3 2027 | 10 | 20 scheduled | Dates only — times TBD |

Totals: **157 rounds, 320 races, 635 sessions (58 timed)**.
See `SOURCES.md` for per-era coverage and known gaps.

## Sources and license

The data in this repository is dedicated to the public domain
(CC0 1.0). Race dates, circuits, results and session times were
compiled from Wikipedia season and round articles (**CC BY-SA
4.0**, attributed in `SOURCES.md`). No other source was used.

## Contributing

- To fix or add data, edit the `seasons/<year>.txt` file and open a
  pull request. Every fact needs a public source (Wikipedia
  article): state it in the pull request.
- Never edit the `json/` files: they are regenerated daily.
- Never invent a time. If a session time is not published, list
  the session as `TBD`.
