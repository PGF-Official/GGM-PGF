# GGM PGF

PGF 3.0 historical data and supplemental platform art for **GamersGoMakers**. This release brings independently checked hardware dates, real studio and publisher records, topics, simulated licenses, and an expanded film catalog to the simulation.

## Install

1. Make a working copy of your own Steam installation of **GamersGoMakers 1.1.7.1**.
2. Install the original **PGF Expansion 2.2** into that copy, or use an existing **PGF 3.0** installation.
3. Download this repository and copy its `data` and `platforms` folders into the working copy, accepting the replacements.
4. Start the game with a new campaign to load the updated catalogs.

Use the executable and other game files from your existing installation. This repository contains the catalog overlay and the supplemental artwork needed by its platform records. The broader local HD remaster is a separate asset set.

## Contents

- 161 platform records, including Vectrex, ColecoVision, Intellivision, Atari 800, MSX, MSX2, iOS, and Android.
- 16,588 film records in each of the seven language folders. The two data passes added 14,446 titles cross-checked against theatrical schedules or release years and production credits.
- 634 rival studios, 91 publishers, 323 topics, and 152 simulated licenses.
- Original transparent artwork for the new platform entries and a replacement for the LaserActive image required by the legacy PGF install.

The numbered language folders cover English, German, Russian, Simplified Chinese, Spanish, French, and Brazilian Portuguese. Full dates in the data files use `DD.MM.YYYY`. Movie tables use a release year and a distributor or production company. Availability windows and fees model the simulation.

## Sources

[Film addition provenance](docs/film-additions.csv) records the release references. MGT2 PGF Expansion 2.4 provided candidate titles and names. Hardware dates were checked against museum records and manufacturer announcements. Films were checked using [The Numbers](https://www.the-numbers.com/movies/release-schedule), [IMDb's public title index](https://developer.imdb.com/non-commercial-datasets/), and [Wikidata film data](https://www.wikidata.org/wiki/Wikidata:WikiProject_Movies/Properties). Distinct release markets, aliases, and unverifiable catalog entries still need case-by-case review.

GamersGoMakers is by gnifrebel Games. PGF Expansion is the source mod. The [MGT2 PGF Expansion repository](https://github.com/PGF-Official/MGT2-PGF-Expansion) remains a separate project.

## Runtime verification

Two new campaigns ran on private Windows desktops through setup, the office, and 30 days of simulation. The tests observed scheduled film releases and research unlocks. Both game processes closed after the checks.

| Test configuration | First in-game date | Last in-game date | Crash logs |
| --- | --- | --- | --- |
| Full local PGF 3.0 build | 1980-01-02 | 1980-02-01 | 0 |
| Public catalog and artwork overlay on Steam with PGF 2.2 | 1980-01-02 | 1980-02-01 | 0 |

