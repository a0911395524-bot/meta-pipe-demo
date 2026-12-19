# PROSPERO 登錄草稿 / PROSPERO registration draft

Project: `pour-alpha-regimen-nma` · Draft 2026-12-19 · 由 PI 以本人帳號登入 PROSPERO（https://www.crd.york.ac.uk/prospero/）後逐欄貼上送出。

> 使用說明：PROSPERO 必須以英文填寫。下方每欄的英文內容可直接貼上；`【待填】` 為只有您能提供的資訊（團隊、單位、經費、利益衝突）。送出前請確認：檢索尚未開始篩選（PROSPERO 要求在資料萃取前登錄）。

---

## 1. Review title
Alpha-1 blocker regimens for preventing postoperative urinary retention after orthopaedic and pelvic surgery: a systematic review and network meta-analysis of randomised controlled trials

## 2. Original language title
骨科與骨盆手術後尿滯留之 α1 阻斷劑預防給藥方案比較：隨機對照試驗之系統性回顧與網狀統合分析

## 3. Anticipated or actual start date
【待填：送出登錄的日期】

## 4. Anticipated completion date
【待填：建議 12 個月後】

## 5. Stage of review at time of submission
Preliminary searches: started (scoping only). Piloting of study selection, formal screening, data extraction, risk of bias assessment and data analysis: not started.

## 6. Named contact / 7. Contact email / 8. Address / 9. Organisational affiliation
【待填：PI 姓名、Email、National Chung Hsing University, College of Medicine, Institute of Clinical Nursing（請確認正式英文名稱）】

## 10. Review team members and their organisational affiliations
【待填：至少兩位獨立審查者（篩選與資料萃取）、統計人員】

## 11. Funding sources/sponsors
【待填：例如 NSTC 計畫編號，或 None】

## 12. Conflicts of interest
【待填：None known】

## 13. Collaborators
【待填，可空白】

## 14. Review question
Among adults undergoing orthopaedic or pelvic surgery, which perioperative alpha-1 adrenergic antagonist regimen (defined by timing of first dose, duration and dose) is most effective in preventing postoperative urinary retention (POUR) compared with placebo or no prophylaxis and with each other, and what are their comparative harms, particularly hypotension?

## 15. Searches
PubMed/MEDLINE, Embase, Scopus and the Cochrane Central Register of Controlled Trials (CENTRAL) will be searched from inception to the search date, with no language restriction. ClinicalTrials.gov and the WHO International Clinical Trials Registry Platform will be searched for unpublished and ongoing trials. Reference lists of included trials and of previous systematic reviews will be screened. The search combines terms for urinary retention with terms for alpha-1 adrenergic antagonists (MeSH/Emtree and free text: tamsulosin, alfuzosin, silodosin, prazosin, doxazosin, terazosin, phenoxybenzamine, alpha-blocker) and a validated RCT filter; surgery type is applied at screening, not in the search. Searches will be re-run before the final analysis.

## 16. URL to search strategy
【登錄後補上：專案 repo 中 02_search 檢索式的連結，或上傳 PDF】

## 17. Condition or domain being studied
Postoperative urinary retention (POUR): the inability to void adequately after surgery despite a full bladder, requiring urinary catheterisation, a common complication after orthopaedic (arthroplasty, spine, hip fracture) and pelvic (gynaecologic, urogynaecologic, anorectal) surgery.

## 18. Participants/population
Inclusion: adults (≥18 years) of either sex undergoing orthopaedic surgery (hip or knee arthroplasty, spine surgery, hip-fracture or other lower-limb surgery) or pelvic surgery (gynaecologic surgery including hysterectomy; urogynaecologic/pelvic-floor surgery including prolapse repair and mid-urethral sling; anorectal surgery including haemorrhoidectomy).
Exclusion: urological surgery; inguinal or other abdominal-wall hernia repair; obstetric populations (caesarean or vaginal delivery); patients treated for already established urinary retention.

## 19. Intervention(s), exposure(s)
Prophylactic alpha-1 adrenergic antagonists (tamsulosin, alfuzosin, silodosin, prazosin, doxazosin, terazosin, phenoxybenzamine) given perioperatively. Network nodes are regimens: (1) preoperative single dose; (2) preoperative-start course (first dose ≥1 day before surgery, or a preoperative dose continued postoperatively); (3) postoperative-start course. Non-tamsulosin agents will be classified by the same timing rule and kept as separate nodes if supported by ≥2 trials, otherwise merged with the tamsulosin node of the same timing (decided before analysis). Dose will be examined in a sensitivity analysis.

## 20. Comparator(s)/control
Placebo or no prophylaxis (usual care), which form the reference node; and any other alpha-1 blocker regimen (head-to-head comparisons).

## 21. Types of study to be included
Randomised controlled trials (parallel-group, including multi-arm). Quasi-randomised, non-randomised and cross-over studies are excluded. Trial-registry results with arm-level data will be included; conference abstracts without extractable data will be excluded after contacting authors.

## 22. Context
Hospital inpatient and day-surgery settings, any country.

## 23. Main outcome(s)
Incidence of postoperative urinary retention as defined by each trial (clinical inability to void requiring catheterisation, or bladder-scan volume above the trial's threshold) during the index hospitalisation.
Measures of effect: risk ratio (RR) with 95% confidence/credible intervals, and absolute risk difference per 1,000 patients using the pooled placebo-arm risk. Minimal important difference: RR 0.75 (GRADE default threshold).

## 24. Additional outcome(s)
Catheterisation for retention (intermittent or indwelling); indwelling catheter re-insertion; urinary tract infection; post-void residual volume; time to first spontaneous void; length of hospital stay (MID 0.5 day). Harms: hypotension/orthostatic hypotension (MID RR 1.25), dizziness or syncope, falls, any adverse event, discontinuation due to adverse events.

## 25. Data extraction (selection and coding)
Two reviewers will independently screen titles/abstracts and full texts, with disagreements resolved by discussion or a third reviewer; agreement will be reported as Cohen's kappa. A large language model may be used as one of the two screeners, with all inclusions and a random sample of exclusions verified by a human reviewer; AI use will be disclosed following RAISE guidance. Two reviewers will independently extract trial characteristics, regimen details (agent, dose, timing, duration), population and surgical characteristics, anaesthesia type, POUR definition and arm-level outcome data using a piloted form.

## 26. Risk of bias (quality) assessment
Cochrane Risk of Bias 2 (RoB 2) tool, per outcome, by two independent reviewers. Risk of bias due to missing evidence in the network will be assessed with ROB-MEN.

## 27. Strategy for data synthesis
A frequentist random-effects network meta-analysis (R package netmeta) will be performed for each outcome with at least a connected network, with a Bayesian random-effects model (gemtc) as a sensitivity analysis. Placebo/no prophylaxis is the reference. Transitivity will be assessed by comparing the distribution of pre-specified effect modifiers across comparisons; inconsistency will be assessed globally (design-by-treatment interaction) and locally (node-splitting). Heterogeneity will be summarised by τ². Results will be interpreted with minimally contextualised conclusions against the MIDs, and certainty of evidence assessed with CINeMA. If the network is not connected or transitivity is implausible, pairwise random-effects meta-analyses (REML with Hartung-Knapp adjustment) will be performed with regimen as a subgroup/meta-regression covariate. Small-study effects will be explored with comparison-adjusted funnel plots when ≥10 trials are available.

## 28. Analysis of subgroups or subsets
Pre-specified effect modifiers: surgery type (orthopaedic vs pelvic; and arthroplasty, spine, hip fracture, gynaecologic/urogynaecologic, anorectal), proportion of male participants, mean age, spinal/neuraxial vs general anaesthesia, intrathecal opioid use, POUR definition (clinical vs bladder-scan threshold), exclusion of patients with BPH/LUTS, routine catheter strategy, and placebo-arm baseline risk. Sensitivity analyses: excluding high risk-of-bias trials, splitting placebo from no-treatment arms, dose-split network, and excluding registry-only results.

## 29. Type and method of review
Intervention; systematic review; network meta-analysis.

## 30. Language
English.

## 31. Country
Taiwan.

## 32–40. Other fields
Dissemination plans: peer-reviewed publication; data and analysis code will be shared in a public repository.
Keywords: postoperative urinary retention; alpha-adrenergic antagonists; tamsulosin; arthroplasty; spine surgery; pelvic surgery; network meta-analysis.
