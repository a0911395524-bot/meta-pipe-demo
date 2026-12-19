# Eligibility criteria

Project: `pour-alpha-regimen-nma` · Version 0.1 (draft, 2026-12-19) · Status: awaiting PI approval

## Inclusion

| Domain | Criterion |
|---|---|
| Design | Randomised controlled trials (parallel group, two or more arms), including multi-arm trials. Any language; full-text articles or trial-registry results with extractable data. |
| Population | Adults (≥18 y) undergoing **orthopaedic** surgery (hip/knee arthroplasty, spine surgery, hip-fracture or other lower-limb surgery) or **pelvic** surgery (gynaecologic incl. hysterectomy; urogynaecologic/pelvic-floor incl. prolapse repair and mid-urethral sling; anorectal incl. haemorrhoidectomy, fistula, pilonidal). Either sex. |
| Intervention | Prophylactic alpha-1 adrenergic antagonist given perioperatively to *prevent* POUR: tamsulosin, alfuzosin, silodosin, prazosin, doxazosin, terazosin, phenoxybenzamine. |
| Comparator | Placebo, no prophylaxis/usual care, or another alpha-1 blocker regimen. |
| Outcome | Reports POUR incidence (or catheterisation for retention) by arm. |

## Exclusion

- Quasi-randomised, non-randomised and cross-over designs.
- Urological surgery (prostate, bladder, urethra, kidney), inguinal or other abdominal-wall hernia repair, obstetric (caesarean, vaginal delivery/postpartum) populations.
- Trials treating *established* retention (trial without catheter after retention has occurred).
- Co-interventions that differ between arms beyond the alpha-1 blocker (e.g. alpha-blocker + bethanechol vs placebo) — kept only if the co-intervention is given to all arms.
- Patients on alpha-1 blockers before surgery for BPH/LUTS (kept if they form a separate, extractable subgroup or are excluded by the trial).
- Conference abstracts or registry records without arm-level outcome data after contacting authors.

## Node definitions (network nodes = regimens)

Classified from the trial's dosing schedule relative to the incision (day 0).

| Node | Code | Definition |
|---|---|---|
| Placebo / no prophylaxis | `PBO` | Reference node. Placebo and no-treatment arms pooled; split in sensitivity analysis. |
| Preoperative single dose | `PRE1` | One dose given on the day of surgery before incision (or the night before), no postoperative doses. |
| Preoperative-start course | `PREC` | First dose ≥1 day before surgery **or** a preoperative dose continued postoperatively (≥2 doses in total). |
| Postoperative-start course | `POST` | First dose after surgery (usually POD 0–1), any number of doses. |
| Other alpha-1 blocker | `OTH-<timing>` | Non-tamsulosin agent, classified by the same timing rule; merged into the tamsulosin node of the same timing if ≤1 trial (decided at Stage 03b, before seeing results). |

Dose (e.g. tamsulosin 0.2 vs 0.4 mg) is not a primary node; a dose-split network is a sensitivity analysis if ≥2 trials per dose level exist.

## Pre-specified effect modifiers (transitivity checks)

Surgery type (orthopaedic vs pelvic; sub-types), proportion male, mean age, spinal/neuraxial vs general anaesthesia, intrathecal opioid, POUR definition (clinical vs bladder-scan threshold), exclusion of BPH/LUTS, routine catheter strategy, placebo-arm baseline risk.
