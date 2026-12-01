# United States (Wisconsin): law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Wisconsin law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>


The law of Wisconsin as a git history: one file per provision, with `git blame` and `git log` working line by line. It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law).

**What is in it now (a first build, not complete)**

| Folder | Act | Versions | History |
| --- | --- | ---: | --- |
| `constitution-*/` | Constitution of the State of Wisconsin: the preamble and 14 articles | 1 | 175 provisions, dated 2026-08-05, the publication date of the Annotated Wisconsin Constitution read (last amended at the April 2025 election) |
| `chapter-NNNN/` | Wisconsin Statutes: 470 of the 470 chapters in the table of contents, one folder per chapter | 1 | 18167 sections; each chapter dated by the "Published and certified under s. 35.18" date on its PDF (2026-10-01: 297, 2026-09-04: 6, 2026-08-05: 4, 2026-07-01: 7, 2026-06-19: 3, 2026-05-22: 18, 2026-05-13: 6, 2026-04-03: 12, 2026-03-01: 17, 2026-01-30: 24, 2025-12-19: 22, 2025-11-21: 15, 2025-11-01: 11, 2025-10-15: 3, 2025-09-17: 2, 2025-08-28: 1, 2025-08-13: 2, 2025-07-29: 2, 2025-07-08: 9, 2025-06-25: 4, 2025-05-30: 1, 2025-03-07: 4) |

Only the statute text, the section headings and each section's "History:" note are taken; the court annotations, editorial NOTEs and cross-references printed with the statutes are left out. The Constitution is read the same way from the Annotated Wisconsin Constitution PDF (docs.legis.wisconsin.gov/constitution/wi.pdf): its court annotations are left out, and the bracketed amendment notes printed in the text are kept.

## Dates

The source carries the current text only. Each chapter is therefore one version, "oldest version available", dated by the date printed on its PDF after "Published and certified under s. 35.18." (the edition the chapter was taken from). The newest Internet Archive capture of each chapter PDF was read, so most chapters carry the 1 October 2026 edition and some an earlier one. Later builds will add later versions on top.

## How it is checked

Every version is read back from git on the day it took effect and on the day before (`tools/check_repo.py`) and must match `corpus.json`; the results are in `REPRODUCE.md`.

## What "author" means

The author of a commit is the law that made the change, with an e-mail address that cannot exist (`<law key>@docs-legis-wisconsin-gov.invalid`). In this first build no dated history is available, so every commit is credited to the publisher as "oldest version available". The committer is always Lexifina.

## Limits

470 of the 470 chapters listed in the statutes' table of contents (capture of 30 October 2026) are included. Since 2026-11-30 it also holds the session laws (Wisconsin Acts, `session-laws/`), the Administrative Code (`administrative-code/`) and the Administrative Register (`register/`). There is no history before the dates above.
