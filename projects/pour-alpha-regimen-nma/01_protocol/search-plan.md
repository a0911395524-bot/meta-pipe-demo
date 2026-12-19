# Search plan

Status: databases confirmed by the PI on 2026-12-19 (PubMed, Scopus, Embase, CENTRAL + trial registries); API access for Scopus/Embase pending.

## Sources

| Source | Status | Notes |
|---|---|---|
| PubMed/MEDLINE | mandatory | `eutils.ncbi.nlm.nih.gov` allowed in the `meta-pipe-demo` cloud environment; API key optional |
| Scopus | mandatory | needs `SCOPUS_API_KEY` (institutional Elsevier access) |
| Embase | included (PI decision) | via Elsevier API or institutional Embase.com export |
| Cochrane CENTRAL | included (PI decision) | manual export |
| ClinicalTrials.gov, WHO ICTRP | included | unpublished/registry results |
| Reference lists of included RCTs and of prior SR/MA (PMIDs 36912745, 36445826, 36439520, 36611262, 37693901, 34211585) | recommended | backward citation chasing |

## Limits

- Date: database inception to search date.
- Language: none (translation of non-English full texts as needed).
- Design filter: Cochrane highly sensitive RCT filter (PubMed) and equivalents.

## Concept blocks (PubMed draft)

1. **POUR**: `"Urinary Retention"[MeSH] OR "urinary retention"[tiab] OR "voiding dysfunction"[tiab] OR "bladder retention"[tiab] OR "postoperative urinary retention"[tiab] OR POUR[tiab]`
2. **Alpha-1 blockers**: `"Adrenergic alpha-1 Receptor Antagonists"[MeSH] OR "Adrenergic alpha-Antagonists"[MeSH] OR tamsulosin[tiab] OR alfuzosin[tiab] OR silodosin[tiab] OR prazosin[tiab] OR doxazosin[tiab] OR terazosin[tiab] OR phenoxybenzamine[tiab] OR "alpha blocker*"[tiab] OR "alpha-blocker*"[tiab] OR "alpha-adrenergic antagonist*"[tiab] OR "alpha 1 antagonist*"[tiab]`
3. **RCT filter** (Cochrane HSSS, sensitivity-maximising).

`1 AND 2 AND 3`. Surgery type is **not** a search block (too many terms, high risk of missing trials); it is applied at screening.

The final strategies will be peer reviewed (PRESS checklist) and translated for each database at Stage 02.
