# Search log — round-01

| Database | Date run (UTC) | Records | Complete | Notes |
|---|---|---|---|---|
| PubMed/MEDLINE | 2026-12-19 | 787 | yes (787/787, no unretrievable PMIDs) | Query in `queries.txt` [pubmed]; maxdate 2026/12/19; no language limit; full log `pubmed.log` |
| ClinicalTrials.gov (API v2) | 2026-12-19 | 45 | yes | Query in `queries.txt` [ctgov]; randomised allocation filter; `ctgov.log` |
| Scopus | — | — | **not yet run** | Mandatory; awaiting Elsevier API key |
| Embase | — | — | **not yet run** | Awaiting Elsevier API key |
| Cochrane CENTRAL | — | — | **not yet run** | Manual export by the PI (licence bars automated access/AI processing; import with `ai_use = restricted`) |
| WHO ICTRP | — | — | **not yet run** | Manual export |

- Merged: 832 → deduplicated (DOI/PMID/title): **831** (`dedupe.bib`, `dedupe.log`).
- Abstract enrichment: 779/831 (93.7%) with abstract (PubMed 751, OpenAlex 28); 52 unavailable → screen as *unclear*, advance to full text.
- Sensitivity check: all 14 known eligible-looking RCTs identified in scoping (PMIDs 30982761, 34387038, 33894146,
  40220053, 39265173, 40602006, 35148516, 28584678, 35865036, 42871280, 42894530, 34804757, 30984702, 27286124)
  are retrieved by the PubMed strategy.
- NCBI contact email: a generic client address was used (no personal data sent).
- Tooling fix: `pubmed_fetch.py` crashed on records whose AuthorList parses as a nested list; flattened one level.

**Status**: round-01 is *partial*. Scopus (pipeline minimum) and the other databases will be added to this round
before screening is finalised; records will be merged and deduplicated again.
