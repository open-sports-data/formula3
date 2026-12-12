# Sources, attribution and known gaps

Compiled 12 December 2026. Nothing here is invented: a time that
is not published is listed as `TBD`; a session that did not happen
(cancelled race) has no line.

## License of this compilation

The compilation in this repository (season files, generated JSON,
results) is dedicated to the public domain under **CC0 1.0
Universal** (see `LICENSE`).

## Primary source: Wikipedia (CC BY-SA 4.0)

Race data was compiled from Wikipedia; Practice/Qualifying times
(see appendix) from official FIA/Formula Motorsport timetables and previews.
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

## Practice/Qualifying time sources (per session)

Practice/Qualifying start times are scheduled times from official
timetables/previews (facts compiled under CC0; Marc approved
12 Dec 2026, Belgium-dates model). One citation per session:

| Season | Round | GP | Session | Local | UTC | Source |
|---|---|---|---|---|---|---|
| 2010 | 1 | Spanish Grand Prix | Practice | 2010-05-07 16:50 +02:00 | 2010-05-07T14:50Z | [team/driver preview](https://www.racecar.com/News/34214/motorsport/american-racer-josef-newgarden-prepares-for-gp3-opener) |
| 2010 | 1 | Spanish Grand Prix | Qualifying | 2010-05-08 08:45 +02:00 | 2010-05-08T06:45Z | [team/driver preview](https://www.racecar.com/News/34214/motorsport/american-racer-josef-newgarden-prepares-for-gp3-opener) |
| 2010 | 2 | Turkish Grand Prix | Practice | 2010-05-28 17:00 +03:00 | 2010-05-28T14:00Z | [Pirelli press preview](https://press.pirelli.com/pirelli-continues-open-wheel-comeback-in-turkey/) |
| 2010 | 2 | Turkish Grand Prix | Qualifying | 2010-05-29 09:45 +03:00 | 2010-05-29T06:45Z | [Pirelli press preview](https://press.pirelli.com/pirelli-continues-open-wheel-comeback-in-turkey/) |
| 2010 | 3 | European Grand Prix | Practice | 2010-06-25 16:50 +02:00 | 2010-06-25T14:50Z | [F1 weekend timetable reproduced (forum)](https://www.tbk-light.com/phpBB3/viewtopic.php?f=40&t=5925&sid=27d5c888a04b7b1d1dca26b5070e3301) |
| 2010 | 3 | European Grand Prix | Qualifying | 2010-06-26 08:45 +02:00 | 2010-06-26T06:45Z | [F1 weekend timetable reproduced (forum)](https://www.tbk-light.com/phpBB3/viewtopic.php?f=40&t=5925&sid=27d5c888a04b7b1d1dca26b5070e3301) |
| 2010 | 4 | British Grand Prix | Practice | 2010-07-09 16:50 +01:00 | 2010-07-09T15:50Z | [Pirelli press preview](https://press.pirelli.com/pirellis-hard-compound-gp3-tyres-to-make-their-debut-at-the-british-grand-prix/) |
| 2010 | 4 | British Grand Prix | Qualifying | 2010-07-10 08:45 +01:00 | 2010-07-10T07:45Z | [Pirelli press preview](https://press.pirelli.com/pirellis-hard-compound-gp3-tyres-to-make-their-debut-at-the-british-grand-prix/) |
| 2010 | 5 | German Grand Prix | Practice | 2010-07-23 16:50 +02:00 | 2010-07-23T14:50Z | [F1 weekend timetable reproduced](https://www.tbk-light.com/phpBB3/viewtopic.php?f=40&t=6022&view=previous&sid=784a37307cb3c70ebf922c258b3eecde) |
| 2010 | 5 | German Grand Prix | Qualifying | 2010-07-24 08:45 +02:00 | 2010-07-24T06:45Z | [F1 weekend timetable reproduced](https://www.tbk-light.com/phpBB3/viewtopic.php?f=40&t=6022&view=previous&sid=784a37307cb3c70ebf922c258b3eecde) |
| 2010 | 6 | Hungarian Grand Prix | Practice | 2010-07-30 16:50 +02:00 | 2010-07-30T14:50Z | [Pirelli press preview](https://press.pirelli.com/pirelli-ready-for-more-gp3-thrills-in-hungary/) |
| 2010 | 6 | Hungarian Grand Prix | Qualifying | 2010-07-31 08:45 +02:00 | 2010-07-31T06:45Z | [Pirelli press preview](https://press.pirelli.com/pirelli-ready-for-more-gp3-thrills-in-hungary/) |
| 2010 | 8 | Italian Grand Prix | Practice | 2010-09-10 16:50 +02:00 | 2010-09-10T14:50Z | [Pirelli press preview](https://press.pirelli.com/pirelli-finishes-inaugural-gp3-season-at-home-with-a-flourish/) |
| 2010 | 8 | Italian Grand Prix | Qualifying | 2010-09-11 08:45 +02:00 | 2010-09-11T06:45Z | [Pirelli press preview](https://press.pirelli.com/pirelli-finishes-inaugural-gp3-season-at-home-with-a-flourish/) |
| 2011 | 1 | Turkish Grand Prix | Practice | 2011-05-06 08:45 +03:00 | 2011-05-06T05:45Z | [F1 weekend timetable reproduced](https://www.automobilsport.com/turkey-gp-istanbul-park-circuit-time-schedule-2011---90058.html) |
| 2011 | 1 | Turkish Grand Prix | Qualifying | 2011-05-07 09:45 +03:00 | 2011-05-07T06:45Z | [F1 weekend timetable reproduced](https://www.automobilsport.com/turkey-gp-istanbul-park-circuit-time-schedule-2011---90058.html) |
| 2011 | 2 | Spanish Grand Prix | Qualifying | 2011-05-21 08:45 +02:00 | 2011-05-21T06:45Z | [team race report](https://www.jenzermotorsport.ch/en/about-us/archive?view=article&id=426:gp3-series-barcelona-e-2122052011&catid=13) |
| 2011 | 4 | British Grand Prix | Practice | 2011-07-08 11:45 +01:00 | 2011-07-08T10:45Z | [press preview](https://www.thecheckeredflag.co.uk/2011/07/seven-young-brits-looking-to-impress-in-gp3-at-silverstone/) |
| 2011 | 4 | British Grand Prix | Qualifying | 2011-07-09 08:45 +01:00 | 2011-07-09T07:45Z | [press preview](https://www.thecheckeredflag.co.uk/2011/07/seven-young-brits-looking-to-impress-in-gp3-at-silverstone/) |
| 2011 | 6 | Hungarian Grand Prix | Qualifying | 2011-07-30 09:45 +02:00 | 2011-07-30T07:45Z | [team race report](https://www.jenzermotorsport.ch/en/about-us/archive?view=article&id=424:gp3-series-hungaroring-d-3031072011&catid=13) |
| 2011 | 7 | Belgian Grand Prix | Practice | 2011-08-26 08:30 +02:00 | 2011-08-26T06:30Z | [F1 weekend timetable reproduced (blog)](https://tinsusu87.blogspot.com/2011/08/f1-shell-belgian-grand-prix-2011-live.html) |
| 2011 | 7 | Belgian Grand Prix | Qualifying | 2011-08-27 09:45 +02:00 | 2011-08-27T07:45Z | [team race report](https://www.jenzermotorsport.ch/en/about-us/archive?view=article&id=412:gp3-series-spa-b-2728082011&catid=13) |
| 2011 | 8 | Italian Grand Prix | Qualifying | 2011-09-10 08:45 +02:00 | 2011-09-10T06:45Z | [team race report](https://www.jenzermotorsport.ch/en/about-us/archive?view=article&id=417:gp3-series-monza-i-1011092011&catid=13) |
| 2012 | 1 | Spanish Grand Prix | Practice | 2012-05-11 08:30 +02:00 | 2012-05-11T06:30Z | [Pirelli press preview](https://press.pirelli.com/gp3-gets-underway-and-gp2-resumes-with-pirelli-in-barcelona/) |
| 2012 | 1 | Spanish Grand Prix | Qualifying | 2012-05-12 09:45 +02:00 | 2012-05-12T07:45Z | [Pirelli press preview](https://press.pirelli.com/gp3-gets-underway-and-gp2-resumes-with-pirelli-in-barcelona/) |
| 2012 | 2 | Monaco Grand Prix | Practice | 2012-05-24 18:15 +02:00 | 2012-05-24T16:15Z | [Pirelli press preview](https://press.pirelli.com/new-tyre-rules-introduced-for-monaco-gp2-weekend/) |
| 2012 | 2 | Monaco Grand Prix | Qualifying | 2012-05-25 07:40 +02:00 | 2012-05-25T05:40Z | [Pirelli press preview](https://press.pirelli.com/new-tyre-rules-introduced-for-monaco-gp2-weekend/) |
| 2012 | 3 | European Grand Prix | Practice | 2012-06-22 08:30 +02:00 | 2012-06-22T06:30Z | [press preview](https://www.thecheckeredflag.co.uk/2012/06/preview-gp2-and-gp3-seasons-resume-in-valencia/) |
| 2012 | 3 | European Grand Prix | Qualifying | 2012-06-23 09:45 +02:00 | 2012-06-23T07:45Z | [press preview](https://www.thecheckeredflag.co.uk/2012/06/preview-gp2-and-gp3-seasons-resume-in-valencia/) |
| 2012 | 4 | British Grand Prix | Qualifying | 2012-07-07 08:45 +01:00 | 2012-07-07T07:45Z | [team race report](https://www.jenzermotorsport.ch/en/about-us/archive?view=article&id=415:l-gp3-series-silverstone-gb-0708072012&catid=13) |
| 2012 | 5 | German Grand Prix | Practice | 2012-07-20 17:50 +02:00 | 2012-07-20T15:50Z | [press preview](https://www.thecheckeredflag.co.uk/2012/07/hockenheim-2012-preview-two-horse-races-in-gp2-and-gp3/) |
| 2012 | 5 | German Grand Prix | Qualifying | 2012-07-21 09:45 +02:00 | 2012-07-21T07:45Z | [press preview](https://www.thecheckeredflag.co.uk/2012/07/hockenheim-2012-preview-two-horse-races-in-gp2-and-gp3/) |
| 2012 | 6 | Hungarian Grand Prix | Practice | 2012-07-27 08:30 +02:00 | 2012-07-27T06:30Z | [F1 weekend timetable reproduced (forum)](https://www.tbk-light.com/phpBB3/viewtopic.php?f=40&t=6049&view=next&sid=64a56b884acb856f55e0cae3822b8d39) |
| 2012 | 6 | Hungarian Grand Prix | Qualifying | 2012-07-28 09:45 +02:00 | 2012-07-28T07:45Z | [F1 weekend timetable reproduced (forum)](https://www.tbk-light.com/phpBB3/viewtopic.php?f=40&t=6049&view=next&sid=64a56b884acb856f55e0cae3822b8d39) |
| 2012 | 7 | Belgian Grand Prix | Qualifying | 2012-09-01 09:45 +02:00 | 2012-09-01T07:45Z | [press report](https://www.thecheckeredflag.co.uk/2012/08/ellinas-on-top-in-wet-gp3-practice-at-spa-francorchamps/) |
| 2012 | 8 | Italian Grand Prix | Qualifying | 2012-09-08 09:00 +02:00 | 2012-09-08T07:00Z | [TV schedule (Sky)](https://motorsportbroadcasting.com/2012/09/02/scheduling-the-italian-grand-prix/) |
| 2013 | 1 | Spanish Grand Prix | Practice | 2013-05-10 17:50 +02:00 | 2013-05-10T15:50Z | [FIA F1 media kit timetable](https://api.fia.com/sites/default/files/external_archive/node4099/Media%20Kit%202013%20ENG.pdf) |
| 2013 | 1 | Spanish Grand Prix | Qualifying | 2013-05-11 09:45 +02:00 | 2013-05-11T07:45Z | [Pirelli press preview](https://press.pirelli.com/pirelli-continues-to-supply-formula-onetm-feeder-series-in-2013/) |
| 2013 | 2 | Ricardo Tormo | Practice | 2013-06-15 09:30 +02:00 | 2013-06-15T07:30Z | [press preview](https://formulascout.com/gp3-valencia-preview-drivers-take-centre-stage-at-ricardo-tormo/8061) |
| 2013 | 2 | Ricardo Tormo | Qualifying | 2013-06-15 14:30 +02:00 | 2013-06-15T12:30Z | [press preview](https://formulascout.com/gp3-valencia-preview-drivers-take-centre-stage-at-ricardo-tormo/8061) |
| 2013 | 3 | British Grand Prix | Practice | 2013-06-28 17:50 +01:00 | 2013-06-28T16:50Z | [F1 weekend timetable (reproduced)](https://f1motogpnews.blogspot.com/2013/06/british-grand-prix-weekend-schedule.html) |
| 2013 | 3 | British Grand Prix | Qualifying | 2013-06-29 08:45 +01:00 | 2013-06-29T07:45Z | [F1 weekend timetable (reproduced)](https://f1motogpnews.blogspot.com/2013/06/british-grand-prix-weekend-schedule.html) |
| 2013 | 4 | German Grand Prix | Practice | 2013-07-05 17:50 +02:00 | 2013-07-05T15:50Z | [F1 weekend timetable (reproduced)](https://f1motogpnews.blogspot.com/2013/07/german-grand-prix-weekend-schedule.html) |
| 2013 | 4 | German Grand Prix | Qualifying | 2013-07-06 09:45 +02:00 | 2013-07-06T07:45Z | [F1 weekend timetable (reproduced)](https://f1motogpnews.blogspot.com/2013/07/german-grand-prix-weekend-schedule.html) |
| 2013 | 5 | Hungarian Grand Prix | Practice | 2013-07-26 17:50 +02:00 | 2013-07-26T15:50Z | [FIA F1 media kit timetable](https://api.fia.com/sites/default/files/external_archive/node4115/F1%202013%20kepes.pdf) |
| 2013 | 5 | Hungarian Grand Prix | Qualifying | 2013-07-27 09:45 +02:00 | 2013-07-27T07:45Z | [FIA F1 media kit timetable](https://api.fia.com/sites/default/files/external_archive/node4115/F1%202013%20kepes.pdf) |
| 2013 | 6 | Belgian Grand Prix | Practice | 2013-08-23 17:50 +02:00 | 2013-08-23T15:50Z | [team preview (syndicated)](https://www.racecar.com/News/59795/motorsport/regalia-aiming-to-take-the-lead-in-spa-gp3) |
| 2013 | 6 | Belgian Grand Prix | Qualifying | 2013-08-24 09:45 +02:00 | 2013-08-24T07:45Z | [team preview (syndicated)](https://www.racecar.com/News/59795/motorsport/regalia-aiming-to-take-the-lead-in-spa-gp3) |
| 2013 | 7 | Italian Grand Prix | Practice | 2013-09-06 17:50 +02:00 | 2013-09-06T15:50Z | [FIA F1 media kit timetable](https://api.fia.com/sites/default/files/external_archive/node4122/Media%20Kit%20GP%20Italia%202013_DEF.pdf) |
| 2013 | 7 | Italian Grand Prix | Qualifying | 2013-09-07 09:45 +02:00 | 2013-09-07T07:45Z | [team race report](https://www.jenzermotorsport.ch/en/about-us/archive?view=article&id=418:gp3-series-monza-i-0708092013&catid=13) |
| 2013 | 8 | Abu Dhabi Grand Prix | Practice | 2013-11-01 11:15 +04:00 | 2013-11-01T07:15Z | [F1 weekend timetable (reproduced)](https://f1motogpnews.blogspot.com/2013/10/abu-dhabi-grand-prix-weekend-schedule.html) |
| 2013 | 8 | Abu Dhabi Grand Prix | Qualifying | 2013-11-02 10:00 +04:00 | 2013-11-02T06:00Z | [F1 weekend timetable (reproduced)](https://f1motogpnews.blogspot.com/2013/10/abu-dhabi-grand-prix-weekend-schedule.html) |
| 2014 | 1 | Spanish Grand Prix | Practice | 2014-05-09 17:50 +02:00 | 2014-05-09T15:50Z | [series preview release (syndicated)](https://www.racecar.com/News/65115/motorsport/gp3-back-in-business-in-barcelona) |
| 2014 | 1 | Spanish Grand Prix | Qualifying | 2014-05-10 09:45 +02:00 | 2014-05-10T07:45Z | [series preview release (syndicated)](https://www.racecar.com/News/65115/motorsport/gp3-back-in-business-in-barcelona) |
| 2014 | 2 | Austrian Grand Prix | Practice | 2014-06-20 17:50 +02:00 | 2014-06-20T15:50Z | [series preview release (syndicated)](https://www.racecar.com/News/66324/motorsport/gp3-series-heads-to-austrian-red-bull-ring) |
| 2014 | 2 | Austrian Grand Prix | Qualifying | 2014-06-21 09:45 +02:00 | 2014-06-21T07:45Z | [series preview release (syndicated)](https://www.racecar.com/News/66324/motorsport/gp3-series-heads-to-austrian-red-bull-ring) |
| 2014 | 3 | British Grand Prix | Practice | 2014-07-04 17:50 +01:00 | 2014-07-04T16:50Z | [Pirelli press preview](https://press.pirelli.com/high-speeds-and-big-forces-for-gp2-and-gp3-at-silverstone/) |
| 2014 | 3 | British Grand Prix | Qualifying | 2014-07-05 08:45 +01:00 | 2014-07-05T07:45Z | [Pirelli press preview](https://press.pirelli.com/high-speeds-and-big-forces-for-gp2-and-gp3-at-silverstone/) |
| 2014 | 4 | German Grand Prix | Practice | 2014-07-18 17:50 +02:00 | 2014-07-18T15:50Z | [Pirelli press preview](https://press.pirelli.com/hockenheim-traction-braking-fast-straights-and-slow-corners/) |
| 2014 | 4 | German Grand Prix | Qualifying | 2014-07-19 09:45 +02:00 | 2014-07-19T07:45Z | [Pirelli press preview](https://press.pirelli.com/hockenheim-traction-braking-fast-straights-and-slow-corners/) |
| 2014 | 5 | Hungarian Grand Prix | Practice | 2014-07-25 17:50 +02:00 | 2014-07-25T15:50Z | [series preview release (syndicated)](https://www.racecar.com/News/67421/motorsport/gp3-series-round-5-preview-budapest-hungary) |
| 2014 | 5 | Hungarian Grand Prix | Qualifying | 2014-07-26 09:45 +02:00 | 2014-07-26T07:45Z | [FIA F1 media kit timetable](https://www.fia.com/sites/default/files/external_archive/node8031/Formula%201%20-%202014%20-%20Online%20-%20HGP.pdf) |
| 2014 | 6 | Belgian Grand Prix | Practice | 2014-08-22 17:50 +02:00 | 2014-08-22T15:50Z | [series preview release (syndicated)](https://www.racecar.com/News/68116/motorsport/gp3-spa-preview) |
| 2014 | 6 | Belgian Grand Prix | Qualifying | 2014-08-23 09:45 +02:00 | 2014-08-23T07:45Z | [series preview release (syndicated)](https://www.racecar.com/News/68116/motorsport/gp3-spa-preview) |
| 2014 | 7 | Italian Grand Prix | Practice | 2014-09-05 17:50 +02:00 | 2014-09-05T15:50Z | [series preview release (syndicated)](https://www.racecar.com/News/68521/motorsport/gp3-monza-preview) |
| 2014 | 7 | Italian Grand Prix | Qualifying | 2014-09-06 09:45 +02:00 | 2014-09-06T07:45Z | [series preview release (syndicated)](https://www.racecar.com/News/68521/motorsport/gp3-monza-preview) |
| 2014 | 8 | Russian Grand Prix | Practice | 2014-10-10 17:00 +04:00 | 2014-10-10T13:00Z | [FIA F1 media master document timetable issue 2](https://api.fia.com/sites/default/files/championship/event_report/documents/A4%207.10.14%20RUSSIAN%20MEDIA%20MASTER%20DOC%20v2.pdf) |
| 2014 | 8 | Russian Grand Prix | Qualifying | 2014-10-11 09:30 +04:00 | 2014-10-11T05:30Z | [FIA F1 media master document timetable issue 2](https://api.fia.com/sites/default/files/championship/event_report/documents/A4%207.10.14%20RUSSIAN%20MEDIA%20MASTER%20DOC%20v2.pdf) |
| 2014 | 9 | Abu Dhabi Grand Prix | Practice | 2014-11-21 10:00 +04:00 | 2014-11-21T06:00Z | [series preview release (syndicated)](https://www.racecar.com/News/70228/motorsport/gp3-heads-for-abu-dhabi-finale) |
| 2014 | 9 | Abu Dhabi Grand Prix | Qualifying | 2014-11-21 15:10 +04:00 | 2014-11-21T11:10Z | [series report release (syndicated)](https://www.racecar.com/News/70237/motorsport/gp3-lynn-takes-first-blood-at-yas-marina) |
| 2015 | 1 | Spanish Grand Prix | Practice | 2015-05-08 17:50 +02:00 | 2015-05-08T15:50Z | [Pirelli preview (syndicated)](https://www.racecar.com/News/72926/motorsport/pirelli-spanish-gp2-and-gp3-preview) |
| 2015 | 1 | Spanish Grand Prix | Qualifying | 2015-05-09 09:45 +02:00 | 2015-05-09T07:45Z | [Pirelli preview (syndicated)](https://www.racecar.com/News/72926/motorsport/pirelli-spanish-gp2-and-gp3-preview) |
| 2015 | 2 | Austrian Grand Prix | Practice | 2015-06-19 17:50 +02:00 | 2015-06-19T15:50Z | [Pirelli preview (syndicated)](https://www.racecar.com/News/74071/motorsport/pirelli-gp2-gp3-austrian-gp-preview) |
| 2015 | 2 | Austrian Grand Prix | Qualifying | 2015-06-20 09:45 +02:00 | 2015-06-20T07:45Z | [Pirelli preview (syndicated)](https://www.racecar.com/News/74071/motorsport/pirelli-gp2-gp3-austrian-gp-preview) |
| 2015 | 3 | British Grand Prix | Practice | 2015-07-03 17:50 +01:00 | 2015-07-03T16:50Z | [Pirelli press preview](https://press.pirelli.com/hard-and-medium-in-gp2-new-superhard-for-gp3-in-silverstone/) |
| 2015 | 3 | British Grand Prix | Qualifying | 2015-07-04 08:45 +01:00 | 2015-07-04T07:45Z | [Pirelli press preview](https://press.pirelli.com/hard-and-medium-in-gp2-new-superhard-for-gp3-in-silverstone/) |
| 2015 | 4 | Hungarian Grand Prix | Practice | 2015-07-24 17:50 +02:00 | 2015-07-24T15:50Z | [Pirelli press preview](https://press.pirelli.com/medium-and-soft-for-gp-in-hungary-hard-for-gp3/) |
| 2015 | 4 | Hungarian Grand Prix | Qualifying | 2015-07-25 09:45 +02:00 | 2015-07-25T07:45Z | [Pirelli press preview](https://press.pirelli.com/medium-and-soft-for-gp-in-hungary-hard-for-gp3/) |
| 2015 | 5 | Belgian Grand Prix | Practice | 2015-08-21 17:50 +02:00 | 2015-08-21T15:50Z | [Pirelli press preview](https://press.pirelli.com/hard-and-soft-for-gp2-in-belgium-medium-for-gp3/) |
| 2015 | 5 | Belgian Grand Prix | Qualifying | 2015-08-22 09:45 +02:00 | 2015-08-22T07:45Z | [Pirelli press preview](https://press.pirelli.com/hard-and-soft-for-gp2-in-belgium-medium-for-gp3/) |
| 2015 | 6 | Italian Grand Prix | Practice | 2015-09-04 17:50 +02:00 | 2015-09-04T15:50Z | [Pirelli press preview](https://press.pirelli.com/hard-and-medium-for-gp2-in-italy-medium-for-gp3/) |
| 2015 | 6 | Italian Grand Prix | Qualifying | 2015-09-05 09:45 +02:00 | 2015-09-05T07:45Z | [Pirelli press preview](https://press.pirelli.com/hard-and-medium-for-gp2-in-italy-medium-for-gp3/) |
| 2015 | 7 | Russian Grand Prix | Practice | 2015-10-09 17:00 +03:00 | 2015-10-09T14:00Z | [series preview (syndicated)](https://www.racecar.com/News/76715/motorsport/gp3-russian-preview) |
| 2015 | 7 | Russian Grand Prix | Qualifying | 2015-10-10 09:30 +03:00 | 2015-10-10T06:30Z | [FIA F1 media kit timetable](https://www.fia.com/file/34692/download?token=bSCH78Tt) |
| 2015 | 8 | Bahrain Grand Prix | Practice | 2015-11-19 09:35 +03:00 | 2015-11-19T06:35Z | [FIA WEC event timetable v13 provisional](https://api.fia.com/sites/default/files/timetablev13_bahrain.pdf) |
| 2015 | 8 | Bahrain Grand Prix | Qualifying | 2015-11-19 12:40 +03:00 | 2015-11-19T09:40Z | [FIA WEC event timetable v13 provisional](https://api.fia.com/sites/default/files/timetablev13_bahrain.pdf) |
| 2015 | 9 | Abu Dhabi Grand Prix | Qualifying | 2015-11-27 15:10 +04:00 | 2015-11-27T11:10Z | [Pirelli press preview](https://press.pirelli.com/gp2-and-gp3-series-conclude-in-abu-dhabi-medium-and-supersoft-p-zero-tyres-for-gp2-and-medium-for-gp3/) |
| 2016 | 1 | Spanish Grand Prix | Practice | 2016-05-13 17:50 +02:00 | 2016-05-13T15:50Z | [FIA F1 media kit timetable](https://www.fia.com/file/41473/download?token=Libd4sFb) |
| 2016 | 1 | Spanish Grand Prix | Qualifying | 2016-05-14 09:45 +02:00 | 2016-05-14T07:45Z | [FIA F1 media kit timetable](https://www.fia.com/file/41473/download?token=Libd4sFb) |
| 2016 | 2 | Austrian Grand Prix | Practice | 2016-07-01 17:50 +02:00 | 2016-07-01T15:50Z | [FIA F1 media kit timetable](https://www.fia.com/file/43814/download?token=9CzKacCS) |
| 2016 | 2 | Austrian Grand Prix | Qualifying | 2016-07-02 09:45 +02:00 | 2016-07-02T07:45Z | [FIA F1 media kit timetable](https://www.fia.com/file/43814/download?token=9CzKacCS) |
| 2016 | 3 | British Grand Prix | Practice | 2016-07-08 17:50 +01:00 | 2016-07-08T16:50Z | [series preview release (syndicated)](https://www.racecar.com/News/81221/motorsport/gp3-series-silverstone-preview) |
| 2016 | 3 | British Grand Prix | Qualifying | 2016-07-09 08:45 +01:00 | 2016-07-09T07:45Z | [series preview release (syndicated)](https://www.racecar.com/News/81221/motorsport/gp3-series-silverstone-preview) |
| 2016 | 4 | Hungarian Grand Prix | Practice | 2016-07-22 17:50 +02:00 | 2016-07-22T15:50Z | [series preview release (syndicated)](https://www.racecar.com/News/81613/motorsport/second-run-of-back-to-back-gp3-races-starting-off-at-budapest-this-weekend) |
| 2016 | 4 | Hungarian Grand Prix | Qualifying | 2016-07-23 09:45 +02:00 | 2016-07-23T07:45Z | [series preview release (syndicated)](https://www.racecar.com/News/81613/motorsport/second-run-of-back-to-back-gp3-races-starting-off-at-budapest-this-weekend) |
| 2016 | 5 | German Grand Prix | Practice | 2016-07-29 17:50 +02:00 | 2016-07-29T15:50Z | [Pirelli press preview](https://press.pirelli.com/gp2-with-medium-and-soft-tyres-gp3-on-softs-for-german-return/) |
| 2016 | 5 | German Grand Prix | Qualifying | 2016-07-30 09:45 +02:00 | 2016-07-30T07:45Z | [Pirelli press preview](https://press.pirelli.com/gp2-with-medium-and-soft-tyres-gp3-on-softs-for-german-return/) |
| 2016 | 6 | Belgian Grand Prix | Practice | 2016-08-26 17:50 +02:00 | 2016-08-26T15:50Z | [F1 weekend timetable reproduced (ticket agency)](https://www.gpt-worldwide.com/gpt/en/grand-prix-von-belgien-2017/2372/info/Zeitplan/1100) |
| 2016 | 6 | Belgian Grand Prix | Qualifying | 2016-08-27 09:45 +02:00 | 2016-08-27T07:45Z | [F1 weekend timetable reproduced (ticket agency)](https://www.gpt-worldwide.com/gpt/en/grand-prix-von-belgien-2017/2372/info/Zeitplan/1100) |
| 2016 | 7 | Italian Grand Prix | Practice | 2016-09-02 17:50 +02:00 | 2016-09-02T15:50Z | [FIA F1 media kit timetable](https://api.fia.com/sites/default/files/mediakitit2016.pdf) |
| 2016 | 7 | Italian Grand Prix | Qualifying | 2016-09-03 09:45 +02:00 | 2016-09-03T07:45Z | [FIA F1 media kit timetable](https://api.fia.com/sites/default/files/mediakitit2016.pdf) |
| 2016 | 8 | Malaysian Grand Prix | Practice | 2016-09-29 15:15 +08:00 | 2016-09-29T07:15Z | [circuit press release timetable](https://galaksi-media.com/sukan-sepang-f1-actions-starts-early-on-thursday/) |
| 2016 | 8 | Malaysian Grand Prix | Qualifying | 2016-09-30 16:50 +08:00 | 2016-09-30T08:50Z | [circuit press release timetable](https://galaksi-media.com/sukan-sepang-f1-actions-starts-early-on-thursday/) |
| 2016 | 9 | Abu Dhabi Grand Prix | Practice | 2016-11-25 10:00 +04:00 | 2016-11-25T06:00Z | [Pirelli press preview](https://press.pirelli.com/gp2-and-gp3-title-fights-go-to-the-wire-on-pirelli-tyres/) |
| 2016 | 9 | Abu Dhabi Grand Prix | Qualifying | 2016-11-25 15:10 +04:00 | 2016-11-25T11:10Z | [Pirelli press preview](https://press.pirelli.com/gp2-and-gp3-title-fights-go-to-the-wire-on-pirelli-tyres/) |
| 2017 | 1 | Spanish Grand Prix | Practice | 2017-05-12 16:45 +02:00 | 2017-05-12T14:45Z | [FIA F1 media kit timetable (copy)](https://docslib.org/download/1527805/red-bull-racing-1-23-619-1-21-773-1-20-981-2-s) |
| 2017 | 1 | Spanish Grand Prix | Qualifying | 2017-05-13 09:45 +02:00 | 2017-05-13T07:45Z | [FIA F1 media kit timetable (copy)](https://docslib.org/download/1527805/red-bull-racing-1-23-619-1-21-773-1-20-981-2-s) |
| 2017 | 2 | Austrian Grand Prix | Practice | 2017-07-07 17:50 +02:00 | 2017-07-07T15:50Z | [F1 weekend timetable reproduced (press)](https://scuderiafans.com/2017-austrian-grand-prix-preview-timetable/) |
| 2017 | 2 | Austrian Grand Prix | Qualifying | 2017-07-08 09:45 +02:00 | 2017-07-08T07:45Z | [F1 weekend timetable reproduced (press)](https://scuderiafans.com/2017-austrian-grand-prix-preview-timetable/) |
| 2017 | 3 | British Grand Prix | Practice | 2017-07-13 16:45 +01:00 | 2017-07-13T15:45Z | [Pirelli press preview](https://press.pirelli.com/hard-and-soft-p-zero-tyres-for-formula-2-at-silverstone-hard-compound-for-gp3/) |
| 2017 | 3 | British Grand Prix | Qualifying | 2017-07-14 16:05 +01:00 | 2017-07-14T15:05Z | [Pirelli press preview](https://press.pirelli.com/hard-and-soft-p-zero-tyres-for-formula-2-at-silverstone-hard-compound-for-gp3/) |
| 2017 | 4 | Hungarian Grand Prix | Practice | 2017-07-28 17:50 +02:00 | 2017-07-28T15:50Z | [FIA F1 media kit timetable](https://www.fia.com/file/60009/download?token=BTJk0hkZ) |
| 2017 | 4 | Hungarian Grand Prix | Qualifying | 2017-07-29 09:45 +02:00 | 2017-07-29T07:45Z | [FIA F1 media kit timetable](https://www.fia.com/file/60009/download?token=BTJk0hkZ) |
| 2017 | 5 | Belgian Grand Prix | Practice | 2017-08-25 08:30 +02:00 | 2017-08-25T06:30Z | [FIA F1 media kit timetable draft 2 (copy)](https://docslib.org/download/640471/belgian-grand-prix-2016-briefly) |
| 2017 | 5 | Belgian Grand Prix | Qualifying | 2017-08-25 17:10 +02:00 | 2017-08-25T15:10Z | [FIA F1 media kit timetable draft 2 (copy)](https://docslib.org/download/640471/belgian-grand-prix-2016-briefly) |
| 2017 | 6 | Italian Grand Prix | Practice | 2017-09-01 18:15 +02:00 | 2017-09-01T16:15Z | [FIA F1 media kit timetable](https://www.fia.com/file/60945/download?token=46SZ2OYP) |
| 2017 | 6 | Italian Grand Prix | Qualifying | 2017-09-02 09:45 +02:00 | 2017-09-02T07:45Z | [driver/team weekend schedule](https://www.rtd-media.com/jm-correa-gains-experience-in-first-career-gp3-series-event-in-spa/) |
| 2017 | 7 | Jerez Grand Prix | Practice | 2017-10-06 10:00 +02:00 | 2017-10-06T08:00Z | [circuit provisional schedule draft 3](https://cms.autosport.nl/images/stories/2017/Sport_kort/05-10-17/Schedule_Jerez_2017_draft_3.pdf) |
| 2017 | 7 | Jerez Grand Prix | Qualifying | 2017-10-06 14:00 +02:00 | 2017-10-06T12:00Z | [circuit provisional schedule draft 3](https://cms.autosport.nl/images/stories/2017/Sport_kort/05-10-17/Schedule_Jerez_2017_draft_3.pdf) |
| 2017 | 8 | Abu Dhabi Grand Prix | Practice | 2017-11-24 10:00 +04:00 | 2017-11-24T06:00Z | [F1 weekend timetable (reproduced)](https://scuderiafans.com/2017-abu-dhabi-grand-prix-weather-forecast-timetable/) |
| 2017 | 8 | Abu Dhabi Grand Prix | Qualifying | 2017-11-24 15:10 +04:00 | 2017-11-24T11:10Z | [driver weekend schedule](https://danticktum.com/gp3-abu-dhabi-live/) |
| 2018 | 1 | Spanish Grand Prix | Practice | 2018-05-11 09:30 +02:00 | 2018-05-11T07:30Z | [FIA F1 media kit timetable](https://www.fia.com/file/67918/download?token=TSMxOBcC) |
| 2018 | 1 | Spanish Grand Prix | Qualifying | 2018-05-11 17:50 +02:00 | 2018-05-11T15:50Z | [FIA F1 media kit timetable](https://www.fia.com/file/67918/download?token=TSMxOBcC) |
| 2018 | 2 | French Grand Prix | Practice | 2018-06-22 10:25 +02:00 | 2018-06-22T08:25Z | [F1 weekend timetable reproduced (forum)](https://www.tbk-light.com/phpBB3/viewtopic.php?p=1009906&sid=37cf1f162ca79fe6adaac1814b8e511b) |
| 2018 | 2 | French Grand Prix | Qualifying | 2018-06-22 18:50 +02:00 | 2018-06-22T16:50Z | [F1 weekend timetable reproduced (forum)](https://www.tbk-light.com/phpBB3/viewtopic.php?p=1009906&sid=37cf1f162ca79fe6adaac1814b8e511b) |
| 2018 | 3 | Austrian Grand Prix | Practice | 2018-06-29 09:35 +02:00 | 2018-06-29T07:35Z | [press preview schedule](https://www.thecheckeredflag.co.uk/2018/06/preview-2018-gp3-series-red-bull-ring/) |
| 2018 | 3 | Austrian Grand Prix | Qualifying | 2018-06-29 17:50 +02:00 | 2018-06-29T15:50Z | [press preview schedule](https://www.thecheckeredflag.co.uk/2018/06/preview-2018-gp3-series-red-bull-ring/) |
| 2018 | 4 | British Grand Prix | Practice | 2018-07-06 08:35 +01:00 | 2018-07-06T07:35Z | [press preview schedule](https://www.thecheckeredflag.co.uk/2018/07/preview-2018-gp3-series-silverstone/) |
| 2018 | 4 | British Grand Prix | Qualifying | 2018-07-06 17:05 +01:00 | 2018-07-06T16:05Z | [press preview schedule](https://www.thecheckeredflag.co.uk/2018/07/preview-2018-gp3-series-silverstone/) |
| 2018 | 5 | Hungarian Grand Prix | Practice | 2018-07-27 09:30 +02:00 | 2018-07-27T07:30Z | [FIA F1 media kit timetable (Hungary)](https://api.fia.com/sites/default/files/f1mediakit2018_print.pdf) |
| 2018 | 5 | Hungarian Grand Prix | Qualifying | 2018-07-28 10:45 +02:00 | 2018-07-28T08:45Z | [FIA F1 media kit timetable (Hungary)](https://api.fia.com/sites/default/files/f1mediakit2018_print.pdf) |
| 2018 | 6 | Belgian Grand Prix | Practice | 2018-08-24 09:30 +02:00 | 2018-08-24T07:30Z | [F1 weekend timetable reproduced (press)](https://scuderiafans.com/2018-belgian-grand-prix-weather-forecast-timetable/) |
| 2018 | 6 | Belgian Grand Prix | Qualifying | 2018-08-24 17:50 +02:00 | 2018-08-24T15:50Z | [F1 weekend timetable reproduced (press)](https://scuderiafans.com/2018-belgian-grand-prix-weather-forecast-timetable/) |
| 2018 | 7 | Italian Grand Prix | Practice | 2018-08-31 09:30 +02:00 | 2018-08-31T07:30Z | [FIA F1 media kit timetable](https://www.fia.com/file/72247/download?token=LFkSv3wB) |
| 2018 | 7 | Italian Grand Prix | Qualifying | 2018-08-31 17:50 +02:00 | 2018-08-31T15:50Z | [FIA F1 media kit timetable](https://www.fia.com/file/72247/download?token=LFkSv3wB) |
| 2018 | 8 | Russian Grand Prix | Practice | 2018-09-28 09:30 +03:00 | 2018-09-28T06:30Z | [press preview schedule](https://www.thecheckeredflag.co.uk/2018/09/preview-2018-gp3-series-sochi-autodrom/) |
| 2018 | 8 | Russian Grand Prix | Qualifying | 2018-09-28 17:50 +03:00 | 2018-09-28T14:50Z | [press preview schedule](https://www.thecheckeredflag.co.uk/2018/09/preview-2018-gp3-series-sochi-autodrom/) |
| 2018 | 9 | Abu Dhabi Grand Prix | Practice | 2018-11-23 10:15 +04:00 | 2018-11-23T06:15Z | [promoter timetable PDF](https://s3.eu-central-1.amazonaws.com/gpt-v2-img/img/events/0_en_2796_Timetable_Abu_Dhabi_Grand_Prix_2018.pdf) |
| 2018 | 9 | Abu Dhabi Grand Prix | Qualifying | 2018-11-23 15:00 +04:00 | 2018-11-23T11:00Z | [promoter timetable PDF](https://s3.eu-central-1.amazonaws.com/gpt-v2-img/img/events/0_en_2796_Timetable_Abu_Dhabi_Grand_Prix_2018.pdf) |
| 2019 | 1 | Spanish Grand Prix | Practice | 2019-05-10 09:15 +02:00 | 2019-05-10T07:15:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/2019-preview-round-1.6isfq9lDIod8pNAufoOUdM) |
| 2019 | 1 | Spanish Grand Prix | Qualifying | 2019-05-10 17:50 +02:00 | 2019-05-10T15:50:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/2019-preview-round-1.6isfq9lDIod8pNAufoOUdM) |
| 2019 | 2 | French Grand Prix | Practice | 2019-06-21 09:25 +02:00 | 2019-06-21T07:25:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-2.5lRelXcGeTHKawOzVE8NNm) |
| 2019 | 2 | French Grand Prix | Qualifying | 2019-06-21 17:50 +02:00 | 2019-06-21T15:50:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-2.5lRelXcGeTHKawOzVE8NNm) |
| 2019 | 3 | Austrian Grand Prix | Practice | 2019-06-28 09:35 +02:00 | 2019-06-28T07:35:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-3.7MzAQ0l8joRRdhKhPXN64g) |
| 2019 | 3 | Austrian Grand Prix | Qualifying | 2019-06-28 17:50 +02:00 | 2019-06-28T15:50:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-3.7MzAQ0l8joRRdhKhPXN64g) |
| 2019 | 4 | British Grand Prix | Practice | 2019-07-12 08:35 +01:00 | 2019-07-12T07:35:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-4.5fiWEvmSdCmeoYVoVvx5ji) |
| 2019 | 4 | British Grand Prix | Qualifying | 2019-07-12 16:50 +01:00 | 2019-07-12T15:50:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-4.5fiWEvmSdCmeoYVoVvx5ji) |
| 2019 | 5 | Hungarian Grand Prix | Practice | 2019-08-02 09:35 +02:00 | 2019-08-02T07:35:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-5-F3.1ZUNou7CQeYrhdkqfJhsnh) |
| 2019 | 5 | Hungarian Grand Prix | Qualifying | 2019-08-03 09:00 +02:00 | 2019-08-03T07:00:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-5-F3.1ZUNou7CQeYrhdkqfJhsnh) |
| 2019 | 6 | Belgian Grand Prix | Practice | 2019-08-30 09:35 +02:00 | 2019-08-30T07:35:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-6-F3.1Hfa6afx2Ek64MU4ciH0dV) |
| 2019 | 6 | Belgian Grand Prix | Qualifying | 2019-08-30 17:50 +02:00 | 2019-08-30T15:50:00Z | [fiaformula3_preview_article](https://www.fiaformula3.com/en/latest/article/preview-round-6-F3.1Hfa6afx2Ek64MU4ciH0dV) |
| 2019 | 7 | Italian Grand Prix | Practice | 2019-09-06 09:35 +02:00 | 2019-09-06T07:35:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2019_fia_formula_3_-_round_7_preview.pdf) |
| 2019 | 7 | Italian Grand Prix | Qualifying | 2019-09-06 17:50 +02:00 | 2019-09-06T15:50:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2019_fia_formula_3_-_round_7_preview.pdf) |
| 2019 | 8 | Russian Grand Prix | Practice | 2019-09-27 08:20 +03:00 | 2019-09-27T05:20:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2019_fia_formula_3_-_round_8_preview.pdf) |
| 2019 | 8 | Russian Grand Prix | Qualifying | 2019-09-27 13:00 +03:00 | 2019-09-27T10:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2019_fia_formula_3_-_round_8_preview.pdf) |
| 2020 | 1 | Austrian Grand Prix | Practice | 2020-07-03 09:35 +02:00 | 2020-07-03T07:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-spielberg-f3.71leTFnnPkytsThcm0B4cU) |
| 2020 | 1 | Austrian Grand Prix | Qualifying | 2020-07-03 14:05 +02:00 | 2020-07-03T12:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-spielberg-f3.71leTFnnPkytsThcm0B4cU) |
| 2020 | 2 | Styrian Grand Prix | Practice | 2020-07-10 09:35 +02:00 | 2020-07-10T07:35:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2020_fia_formula_3_-_round_2_preview.pdf) |
| 2020 | 2 | Styrian Grand Prix | Qualifying | 2020-07-10 14:05 +02:00 | 2020-07-10T12:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2020_fia_formula_3_-_round_2_preview.pdf) |
| 2020 | 3 | Hungarian Grand Prix | Practice | 2020-07-17 09:35 +02:00 | 2020-07-17T07:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-budapest-f3.5Pw0A5PcDiIBg4MUsybel5) |
| 2020 | 3 | Hungarian Grand Prix | Qualifying | 2020-07-17 19:05 +02:00 | 2020-07-17T17:05:00Z | [fiaformula3_reschedule_article](https://www.fiaformula3.com/en/latest/article/budapest-qualifying-rescheduled.6F4HhWfapp9fa7W85agPUW) |
| 2020 | 4 | British Grand Prix | Practice | 2020-07-31 09:35 +01:00 | 2020-07-31T08:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-silverstone.59CDpwEFIEb0HBi5LvzQLY) |
| 2020 | 4 | British Grand Prix | Qualifying | 2020-07-31 14:05 +01:00 | 2020-07-31T13:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-silverstone.59CDpwEFIEb0HBi5LvzQLY) |
| 2020 | 5 | 70th Anniversary Grand Prix | Practice | 2020-08-07 09:35 +01:00 | 2020-08-07T08:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-silverstone-round-5.4U46raFGj6HTyOuLkUQPxH) |
| 2020 | 5 | 70th Anniversary Grand Prix | Qualifying | 2020-08-07 14:05 +01:00 | 2020-08-07T13:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-silverstone-round-5.4U46raFGj6HTyOuLkUQPxH) |
| 2020 | 6 | Spanish Grand Prix | Practice | 2020-08-14 09:35 +02:00 | 2020-08-14T07:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-barcelona-f3.2vE18ZkGneSbFGT1mtAOxk) |
| 2020 | 6 | Spanish Grand Prix | Qualifying | 2020-08-14 14:05 +02:00 | 2020-08-14T12:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-barcelona-f3.2vE18ZkGneSbFGT1mtAOxk) |
| 2020 | 7 | Belgian Grand Prix | Practice | 2020-08-28 09:35 +02:00 | 2020-08-28T07:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-spa-francorchamps-f3.3ELyyU3mNPJLfXJPMpNTvj) |
| 2020 | 7 | Belgian Grand Prix | Qualifying | 2020-08-28 14:05 +02:00 | 2020-08-28T12:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-spa-francorchamps-f3.3ELyyU3mNPJLfXJPMpNTvj) |
| 2020 | 8 | Italian Grand Prix | Practice | 2020-09-04 09:35 +02:00 | 2020-09-04T07:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-monza-f3.EDPfKMymrBjjRyuHVWi5h) |
| 2020 | 8 | Italian Grand Prix | Qualifying | 2020-09-04 14:05 +02:00 | 2020-09-04T12:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-monza-f3.EDPfKMymrBjjRyuHVWi5h) |
| 2020 | 9 | Tuscan Grand Prix | Practice | 2020-09-11 09:35 +02:00 | 2020-09-11T07:35:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-mugello-f3.5ukTkZwsLMOL2lEpYd1nBQ) |
| 2020 | 9 | Tuscan Grand Prix | Qualifying | 2020-09-11 14:05 +02:00 | 2020-09-11T12:05:00Z | [fiaformula3_guide_article](https://www.fiaformula3.com/en/latest/article/your-guide-to-mugello-f3.5ukTkZwsLMOL2lEpYd1nBQ) |
| 2021 | 1 | Spanish Grand Prix | Practice | 2021-05-07 10:05 +02:00 | 2021-05-07T08:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_1_preview.pdf) |
| 2021 | 1 | Spanish Grand Prix | Qualifying | 2021-05-07 13:35 +02:00 | 2021-05-07T11:35:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_1_preview.pdf) |
| 2021 | 2 | French Grand Prix | Practice | 2021-06-18 10:05 +02:00 | 2021-06-18T08:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_2_preview.pdf) |
| 2021 | 2 | French Grand Prix | Qualifying | 2021-06-18 13:50 +02:00 | 2021-06-18T11:50:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_2_preview.pdf) |
| 2021 | 3 | Austrian Grand Prix | Practice | 2021-07-02 09:30 +02:00 | 2021-07-02T07:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_3_preview.pdf) |
| 2021 | 3 | Austrian Grand Prix | Qualifying | 2021-07-02 13:50 +02:00 | 2021-07-02T11:50:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_3_preview.pdf) |
| 2021 | 4 | Hungarian Grand Prix | Practice | 2021-07-30 10:05 +02:00 | 2021-07-30T08:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_4_preview.pdf) |
| 2021 | 4 | Hungarian Grand Prix | Qualifying | 2021-07-30 13:50 +02:00 | 2021-07-30T11:50:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_4_preview.pdf) |
| 2021 | 5 | Belgian Grand Prix | Practice | 2021-08-27 10:05 +02:00 | 2021-08-27T08:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_5_preview.pdf) |
| 2021 | 5 | Belgian Grand Prix | Qualifying | 2021-08-27 13:55 +02:00 | 2021-08-27T11:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_5_preview.pdf) |
| 2021 | 6 | Dutch Grand Prix | Practice | 2021-09-03 10:05 +02:00 | 2021-09-03T08:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_6_preview.pdf) |
| 2021 | 6 | Dutch Grand Prix | Qualifying | 2021-09-03 13:50 +02:00 | 2021-09-03T11:50:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_6_preview.pdf) |
| 2021 | 7 | Russian Grand Prix | Practice | 2021-09-24 08:55 +03:00 | 2021-09-24T05:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_7_preview.pdf) |
| 2021 | 7 | Russian Grand Prix | Qualifying | 2021-09-24 13:00 +03:00 | 2021-09-24T10:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2021_fia_formula_3_championship_-_round_7_preview.pdf) |
| 2022 | 1 | Bahrain Grand Prix | Practice | 2022-03-18 11:25 +03:00 | 2022-03-18T08:25:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_1_preview.pdf) |
| 2022 | 1 | Bahrain Grand Prix | Qualifying | 2022-03-18 16:25 +03:00 | 2022-03-18T13:25:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_1_preview.pdf) |
| 2022 | 2 | Emilia Romagna Grand Prix | Practice | 2022-04-22 09:55 +02:00 | 2022-04-22T07:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_2_preview.pdf) |
| 2022 | 2 | Emilia Romagna Grand Prix | Qualifying | 2022-04-22 15:00 +02:00 | 2022-04-22T13:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_2_preview.pdf) |
| 2022 | 3 | Spanish Grand Prix | Practice | 2022-05-20 09:30 +02:00 | 2022-05-20T07:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_3_preview.pdf) |
| 2022 | 3 | Spanish Grand Prix | Qualifying | 2022-05-20 15:30 +02:00 | 2022-05-20T13:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_3_preview.pdf) |
| 2022 | 4 | British Grand Prix | Practice | 2022-07-01 09:35 +01:00 | 2022-07-01T08:35:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_4_preview.pdf) |
| 2022 | 4 | British Grand Prix | Qualifying | 2022-07-01 15:00 +01:00 | 2022-07-01T14:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_4_preview.pdf) |
| 2022 | 5 | Austrian Grand Prix | Practice | 2022-07-08 09:55 +02:00 | 2022-07-08T07:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_5_preview.pdf) |
| 2022 | 5 | Austrian Grand Prix | Qualifying | 2022-07-08 15:00 +02:00 | 2022-07-08T13:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_5_preview.pdf) |
| 2022 | 6 | Hungarian Grand Prix | Practice | 2022-07-29 09:30 +02:00 | 2022-07-29T07:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_6_preview.pdf) |
| 2022 | 6 | Hungarian Grand Prix | Qualifying | 2022-07-29 15:30 +02:00 | 2022-07-29T13:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_6_preview.pdf) |
| 2022 | 7 | Belgian Grand Prix | Practice | 2022-08-26 10:25 +02:00 | 2022-08-26T08:25:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_7_preview.pdf) |
| 2022 | 7 | Belgian Grand Prix | Qualifying | 2022-08-26 15:30 +02:00 | 2022-08-26T13:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_7_preview.pdf) |
| 2022 | 8 | Dutch Grand Prix | Practice | 2022-09-02 08:55 +02:00 | 2022-09-02T06:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_8_preview.pdf) |
| 2022 | 8 | Dutch Grand Prix | Qualifying | 2022-09-02 14:00 +02:00 | 2022-09-02T12:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_8_preview.pdf) |
| 2022 | 9 | Italian Grand Prix | Practice | 2022-09-09 09:15 +02:00 | 2022-09-09T07:15:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_9_preview.pdf) |
| 2022 | 9 | Italian Grand Prix | Qualifying | 2022-09-09 15:30 +02:00 | 2022-09-09T13:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2022_fia_formula_3_championship_-_round_9_preview.pdf) |
| 2023 | 1 | Bahrain Grand Prix | Practice | 2023-03-03 10:55 +03:00 | 2023-03-03T07:55:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-gulf-air-bahrain-grand-prix-2023-timetable.4RXJEOwf8LUrMcrad3Kito) |
| 2023 | 1 | Bahrain Grand Prix | Qualifying | 2023-03-03 16:00 +03:00 | 2023-03-03T13:00:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-gulf-air-bahrain-grand-prix-2023-timetable.4RXJEOwf8LUrMcrad3Kito) |
| 2023 | 2 | Australian Grand Prix | Practice | 2023-03-31 08:50 +11:00 | 2023-03-30T21:50:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-rolex-australian-grand-prix-2023-timetable.6opIDXCvL4Cm6ySyIrjjFA) |
| 2023 | 2 | Australian Grand Prix | Qualifying | 2023-03-31 14:00 +11:00 | 2023-03-31T03:00:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-rolex-australian-grand-prix-2023-timetable.6opIDXCvL4Cm6ySyIrjjFA) |
| 2023 | 3 | Monaco Grand Prix | Practice | 2023-05-25 13:30 +02:00 | 2023-05-25T11:30:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_4_preview.pdf) |
| 2023 | 3 | Monaco Grand Prix | Qualifying | 2023-05-26 11:10 +02:00 | 2023-05-26T09:10:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_4_preview.pdf) |
| 2023 | 4 | Spanish Grand Prix | Practice | 2023-06-02 09:55 +02:00 | 2023-06-02T07:55:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-aws-gran-premio-de-espana-2023-timetable.3IX2h08WxIBOQNafrm2rMD) |
| 2023 | 4 | Spanish Grand Prix | Qualifying | 2023-06-02 15:00 +02:00 | 2023-06-02T13:00:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-aws-gran-premio-de-espana-2023-timetable.3IX2h08WxIBOQNafrm2rMD) |
| 2023 | 5 | Austrian Grand Prix | Practice | 2023-06-30 09:55 +02:00 | 2023-06-30T07:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_6_preview.pdf) |
| 2023 | 5 | Austrian Grand Prix | Qualifying | 2023-06-30 15:00 +02:00 | 2023-06-30T13:00:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_6_preview.pdf) |
| 2023 | 6 | British Grand Prix | Practice | 2023-07-07 08:45 +01:00 | 2023-07-07T07:45:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_7_preview.pdf) |
| 2023 | 6 | British Grand Prix | Qualifying | 2023-07-07 14:10 +01:00 | 2023-07-07T13:10:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_7_preview.pdf) |
| 2023 | 7 | Hungarian Grand Prix | Practice | 2023-07-21 09:55 +02:00 | 2023-07-21T07:55:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_8_preview.pdf) |
| 2023 | 7 | Hungarian Grand Prix | Qualifying | 2023-07-21 15:05 +02:00 | 2023-07-21T13:05:00Z | [fia_preview_pdf](https://www.fia.com/sites/default/files/2023_fia_formula_3_championship_-_round_8_preview.pdf) |
| 2023 | 8 | Belgian Grand Prix | Practice | 2023-07-28 09:55 +02:00 | 2023-07-28T07:55:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-msc-cruises-belgian-grand-prix-2023-timetable.6uekdQ5WwRAf3wGF8wrTZ0) |
| 2023 | 8 | Belgian Grand Prix | Qualifying | 2023-07-28 15:00 +02:00 | 2023-07-28T13:00:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-msc-cruises-belgian-grand-prix-2023-timetable.6uekdQ5WwRAf3wGF8wrTZ0) |
| 2023 | 9 | Italian Grand Prix | Practice | 2023-09-01 09:40 +02:00 | 2023-09-01T07:40:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-pirelli-gran-premio-ditalia-2023-timetable.3KDv0T9Nh7tRPhgy0esA2w) |
| 2023 | 9 | Italian Grand Prix | Qualifying | 2023-09-01 15:05 +02:00 | 2023-09-01T13:05:00Z | [formula1_timetable_article](https://www.formula1.com/en/latest/article/formula-1-pirelli-gran-premio-ditalia-2023-timetable.3KDv0T9Nh7tRPhgy0esA2w) |
| 2024 | 1 | Bahrain Grand Prix | Practice | 2024-02-29 10:55 +03:00 | 2024-02-29T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Sakhir%20Event%20-%20VISA%20-%20F3%20Sakhir%202024_0.pdf) |
| 2024 | 2 | Australian Grand Prix | Practice | 2024-03-22 08:50 +11:00 | 2024-03-21T21:50:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Melbourne%20Event%20-%20VISA%20-%20F3%20Melbourne%20Event%202024.pdf) |
| 2024 | 3 | Emilia Romagna Grand Prix | Practice | 2024-05-17 09:55 +02:00 | 2024-05-17T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Imola%20Event%20-%20VISA%20-%20F3%20Imola%202024.pdf) |
| 2024 | 4 | Monaco Grand Prix | Practice | 2024-05-23 13:10 +02:00 | 2024-05-23T11:10:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Monaco%20Event%20-%20Monaco%20Timetable%20V3_0.pdf) |
| 2024 | 5 | Spanish Grand Prix | Practice | 2024-06-21 09:55 +02:00 | 2024-06-21T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Barcelona%20Event%20-%20VISA%20-%20F3%20Barcelona%20Event%202024.pdf) |
| 2024 | 6 | Austrian Grand Prix | Practice | 2024-06-28 08:55 +02:00 | 2024-06-28T06:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Spielberg%20Event%20-%20VISA%20-%20F3%20Spielberg%20Event%202024.pdf) |
| 2024 | 7 | British Grand Prix | Practice | 2024-07-05 08:40 +01:00 | 2024-07-05T07:40:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Silverstone%20Event%20-%20VISA%20-%20F3%20Silverstone%202024.pdf) |
| 2024 | 8 | Hungarian Grand Prix | Practice | 2024-07-19 09:55 +02:00 | 2024-07-19T07:55:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Budapest%20Event%20-%20Budapest%20Timetable%20V2.pdf) |
| 2024 | 9 | Belgian Grand Prix | Practice | 2024-07-26 09:45 +02:00 | 2024-07-26T07:45:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Spa%20Francorchamps%20Event%20-%20Spa%20Francorchamps%20Timetable%20V3.pdf) |
| 2024 | 10 | Italian Grand Prix | Practice | 2024-08-30 09:35 +02:00 | 2024-08-30T07:35:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Monza%20Event%20-%20VISA%20-%20F3%20Monza%202024.pdf) |
| 2025 | 1 | Australian Grand Prix | Practice | 2025-03-14 08:50 +11:00 | 2025-03-13T21:50:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_melbourne_event_-_timetable_v3_-_updated_-_melbourne_2025.pdf) |
| 2025 | 2 | Bahrain Grand Prix | Practice | 2025-04-11 10:55 +03:00 | 2025-04-11T07:55:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_sakhir_event_-_timetable_v4_-_update_for_friday_night_only_0.pdf) |
| 2025 | 2 | Bahrain Grand Prix | Qualifying | 2025-04-11 16:00 +03:00 | 2025-04-11T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_sakhir_event_-_timetable_v4_-_update_for_friday_night_only_0.pdf) |
| 2025 | 3 | Emilia Romagna Grand Prix | Practice | 2025-05-16 09:55 +02:00 | 2025-05-16T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_imola_event_-_visa_-_f3_imola_event_2025.pdf) |
| 2025 | 3 | Emilia Romagna Grand Prix | Qualifying | 2025-05-16 15:05 +02:00 | 2025-05-16T13:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_imola_event_-_visa_-_f3_imola_event_2025.pdf) |
| 2025 | 4 | Monaco Grand Prix | Practice | 2025-05-22 13:10 +02:00 | 2025-05-22T11:10:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_monaco_event_-_timetable_v3_-_monaco_2025_0.pdf) |
| 2025 | 5 | Spanish Grand Prix | Practice | 2025-05-30 09:55 +02:00 | 2025-05-30T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_barcelona_event_-_visa_-_f3_barcelona_event_2025.pdf) |
| 2025 | 6 | Austrian Grand Prix | Practice | 2025-06-27 09:55 +02:00 | 2025-06-27T07:55:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_spielberg_event_-_timetable_v3_0.pdf) |
| 2025 | 7 | British Grand Prix | Practice | 2025-07-04 08:45 +01:00 | 2025-07-04T07:45:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_silverstone_event_-_timetable_v4_-_silverstone_2025.pdf) |
| 2025 | 8 | Belgian Grand Prix | Practice | 2025-07-25 14:00 +02:00 | 2025-07-25T12:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_spa_francorchamps_event_-_timetable_v5_-_spa_francorchamps_2025.pdf) |
| 2025 | 9 | Hungarian Grand Prix | Practice | 2025-08-01 09:55 +02:00 | 2025-08-01T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_budapest_event_-_visa_-_f3_budapest_2025.pdf) |
| 2025 | 10 | Italian Grand Prix | Practice | 2025-09-05 09:35 +02:00 | 2025-09-05T07:35:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_monza_event_-_timetable_v2_-_monza_2025.pdf) |
| 2026 | 2 | Monaco Grand Prix | Practice | 2026-06-04 13:25 +02:00 | 2026-06-04T11:25:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_monaco_event_-_timetable_v3_-_monaco_2026.pdf) |
| 2026 | 2 | Monaco Grand Prix | Qualifying | 2026-06-05 11:05 +02:00 | 2026-06-05T09:05:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_monaco_event_-_timetable_v3_-_monaco_2026.pdf) |
| 2026 | 3 | Barcelona-Catalunya Grand Prix | Practice | 2026-06-12 09:55 +02:00 | 2026-06-12T07:55:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_barcelona_event_-_timetable_v4_-_barcelona_2026.pdf) |
| 2026 | 3 | Barcelona-Catalunya Grand Prix | Qualifying | 2026-06-12 15:00 +02:00 | 2026-06-12T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_barcelona_event_-_timetable_v4_-_barcelona_2026.pdf) |
| 2026 | 4 | Austrian Grand Prix | Practice | 2026-06-26 09:55 +02:00 | 2026-06-26T07:55:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_spielberg_event_-_timetable_v4_-_spielberg_2026.pdf) |
| 2026 | 4 | Austrian Grand Prix | Qualifying | 2026-06-26 15:00 +02:00 | 2026-06-26T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_spielberg_event_-_timetable_v4_-_spielberg_2026.pdf) |
| 2026 | 5 | British Grand Prix | Practice | 2026-07-03 08:50 +01:00 | 2026-07-03T07:50:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_silverstone_event_-_timetable_v5_-_silverstone_2026.pdf) |
| 2026 | 5 | British Grand Prix | Qualifying | 2026-07-03 14:00 +01:00 | 2026-07-03T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_silverstone_event_-_timetable_v5_-_silverstone_2026.pdf) |
| 2026 | 6 | Belgian Grand Prix | Practice | 2026-07-17 09:55 +02:00 | 2026-07-17T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_spa_francorchamps_event_-_visa_-_f3_spa_francorchamps_2026.pdf) |
| 2026 | 6 | Belgian Grand Prix | Qualifying | 2026-07-17 15:00 +02:00 | 2026-07-17T13:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_spa_francorchamps_event_-_visa_-_f3_spa_francorchamps_2026.pdf) |
| 2026 | 7 | Hungarian Grand Prix | Practice | 2026-07-24 09:55 +02:00 | 2026-07-24T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_budapest_event_-_visa_-_f3_budapest_2026.pdf) |
| 2026 | 7 | Hungarian Grand Prix | Qualifying | 2026-07-24 15:00 +02:00 | 2026-07-24T13:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_budapest_event_-_visa_-_f3_budapest_2026.pdf) |
| 2026 | 8 | Italian Grand Prix | Practice | 2026-09-04 08:35 +02:00 | 2026-09-04T06:35:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/documents/doc_1_-_2026_monza_event_-_f3_visa_-_monza_2026.pdf) |
| 2026 | 8 | Italian Grand Prix | Qualifying | 2026-09-04 14:00 +02:00 | 2026-09-04T12:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/documents/doc_1_-_2026_monza_event_-_f3_visa_-_monza_2026.pdf) |
| 2026 | 9 | Spanish Grand Prix | Practice | 2026-09-11 09:55 +02:00 | 2026-09-11T07:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_madrid_event_-_visa_-_f3_madrid_2026.pdf) |
| 2026 | 9 | Spanish Grand Prix | Qualifying 1 | 2026-09-11 18:25 +02:00 | 2026-09-11T16:25:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_madrid_event_-_visa_-_f3_madrid_2026.pdf) |
| 2026 | 9 | Spanish Grand Prix | Qualifying 2 | 2026-09-11 18:55 +02:00 | 2026-09-11T16:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_madrid_event_-_visa_-_f3_madrid_2026.pdf) |
