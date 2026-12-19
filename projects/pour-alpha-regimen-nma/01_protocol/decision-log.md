# Decision log — pour-alpha-regimen-nma

## 2026-12-19 · Topic and scope (PI decisions)

- **Topic as proposed**: "骨科與骨盆手術後尿滯留（POUR）之藥物預防比較：網狀統合分析".
- **Population**: orthopaedic + pelvic surgery, with surgery type as a pre-specified effect modifier (PI choice).
  Pelvic = gynaecologic, urogynaecologic/pelvic-floor, anorectal. **Excluded**: urological surgery, inguinal hernia
  (separate literature, four existing SR/MA), obstetric/postpartum.
- **Design**: RCTs only (PI choice). RoB 2.
- **Drug classes**: alpha-1 blockers only (PI choice).
- **Network nodes**: regimens (timing × duration) rather than drugs (PI choice, 2026-12-19). Reason: a drug-level
  alpha-blocker network in orthopaedic/pelvic surgery would be almost only tamsulosin vs placebo, which is already
  covered by ≥5 pairwise SR/MA (2022–2023). No review has compared regimens.

## 2026-12-19 · Competitor scan (Stage 00)

Registries (PROSPERO, INPLASY, OSF) and PubMed SR/MA checked; positive controls OK. Output in `competitor-scan/`.

- Scan 1 (multi-class, broad terms): UNKNOWN (PROSPERO truncated) → narrowed.
- Scan 2 (multi-class): HOLD_OR_REJECT, flagged CRD420251242659 (sugammadex vs neostigmine) and other single-class reviews.
- Scan 3 (alpha-1 blocker regimen NMA, this protocol): **PENDING_REVIEW** — no unadjudicated records; open manual
  gates: `connected_rct_network`, `transitivity`, `substantive_novelty`.

Adjudicated as **different** (provisional, from PROSPERO title/status — the public record shows no PICO detail —
and PubMed abstracts; **confirmed by the PI 2026-12-19**):
CRD420261542145, CRD420251242659, CRD42024566663, CRD42024513552, CRD42023409388, CRD42022340724, CRD42022325494,
CRD42022311809, CRD42021295187, CRD420261361145 (discontinued), CRD42017053774 (stale), PMID 41013221.

Closest prior work and how this review differs:

| Prior work | What it did | Gap this review fills |
|---|---|---|
| Sirisreetreerux 2021, Ther Adv Urol (PMID 34211585) | NMA of 12 drug and non-drug interventions, all surgery, search to Jan 2020 | Alpha-blockers pooled as one node; no regimen comparison; ≥6 RCTs published since |
| CRD42023409388 / PMID 37693901 (Front Pharmacol 2023) | Alpha-blockers vs control, orthopaedic only; null | Class level, orthopaedic only; no timing/duration analysis |
| PMID 36611262 (BJS Open 2023) | α1-antagonists in orthopaedic surgery, 5 RCTs | Same |
| PMIDs 36912745, 36445826, 36439520 (2022–23) | Tamsulosin vs control, all surgery, pairwise | No regimen comparison; mixed surgeries incl. hernia |

**Manual gates — proposed status**
- `substantive_novelty`: **true** (regimen comparison not done before) — confirmed by the PI 2026-12-19.
- `connected_rct_network`, `transitivity`: **cannot be assessed before screening**; to be set at Stage 03b.

## Open items before the Stage 02 search

1. ~~MIDs~~ (confirmed 2026-12-19)
2. ~~Competitor adjudications / novelty~~ (confirmed 2026-12-19)
3. ~~Databases~~ (confirmed 2026-12-19); Scopus/Embase API access still pending.
4. PROSPERO registration before the search (`registration.status: pending`).
5. Whether to include trial-registry results (ClinicalTrials.gov/ICTRP) without a publication.

## 2026-12-19 · PI confirmations (adopted recommended values)

- Competitor adjudications: all 12 records **different**; `substantive_novelty: true`.
  Anticipated reviewer objection (overlap with CRD42023409388 and 2022–23 tamsulosin MAs) to be answered in the
  Introduction and PROSPERO record: this review asks *how* to give alpha-1 blockers (timing, duration, dose) and
  adds pelvic surgery with surgery type as an effect modifier, not *whether* they work.
- MIDs: benefit RR 0.75; harm RR 1.25; length of stay MD 0.5 day.
- Databases: PubMed, Scopus, Embase, Cochrane CENTRAL, plus ClinicalTrials.gov and WHO ICTRP.

Remaining open items: Scopus/Embase API access; PROSPERO registration (draft to be prepared); trial-registry-only
results policy (default: include if arm-level POUR data are posted, sensitivity analysis excluding them).
