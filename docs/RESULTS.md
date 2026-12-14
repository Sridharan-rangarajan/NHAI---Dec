# Results (generated)

_Generated 2026-12-14 08:45 by `python eval/results.py` from `out/summary.json`, `out/findings.json` and `out/eval/*.json`. Do not edit by hand._

## Run

- Run: findings hash `aaa06a8dbfbcbfc2`; every evaluation report below records the hash of the run it evaluated, and this file is not generated if any differs
- Execution: **OK**
- Validation coverage: **PARTIAL**
  - TCS-06 not (fully) evaluated: No drawing sheet carries a chainage in both its drawing number and its title
  - IRC-02 not (fully) evaluated: 2 curve labels without legible e(%) were not evaluated
  - Total Project Cost depends on 28 formula(s) linked to workbooks not supplied - the cost total is not fully verifiable from the submission
- Schedule B reader: **semantic** (layout-independent, `dprcheck/semantic`)
- Rules: 56 (56 ran without error)
- Facts extracted: 4,461
- Findings: **105** - Critical 2, Major 33, Minor 47, Advisory 23
- By classification: confirmed 25, missing 19, potential 61
- By pack: Completeness 3, Duplicates 3, Estimate 5, Facilities 5, IRC 24, Pavement 1, Project 3, Standards 2, Structures 58, TCS 1
- Checks verified consistent (passed): 53
- Checks not evaluated (skipped): 2
  - TCS-06: No drawing sheet carries a chainage in both its drawing number and its title
  - IRC-02: 2 curve labels without legible e(%) were not evaluated

## Findings per rule

| Rule | Title | Findings | Status |
|---|---|---|---|
| TCS-01 | TCS segment continuity (no gaps / overlaps) | 0 | ok |
| TCS-02 | TCS segment length arithmetic | 0 | ok |
| TCS-03 | TCS coverage equals project design limits | 0 | ok |
| TCS-04 | Every scheduled TCS type has a drawing | 0 | ok |
| TCS-05 | Estimate TCS sheet consistent with TCS Schedule | 1 | ok |
| TCS-06 | Drawing number chainage agrees with the drawing's title | 0 | ok |
| STR-01 | Schedule B structures vs Plan & Profile drawings | 5 | ok |
| STR-02 | Schedule B structures vs Cost Estimate | 24 | ok |
| STR-03 | Schedule A existing structures vs drawing existing-structure data | 3 | ok |
| STR-04 | Treatment of every existing structure is defined | 15 | ok |
| STR-05 | Declared structure counts vs itemised tables | 1 | ok |
| STR-06 | Internal cross-references within the Schedules | 2 | ok |
| STR-07 | Junctions below grade-separated structures coincide with a structure | 7 | ok |
| STR-08 | Plan & Profile internal consistency (call-out vs structure table) | 1 | ok |
| ALN-01 | Plan & Profile curve data vs Curve Report | 0 | ok |
| IRC-01 | Minimum horizontal radius for design speed | 0 | ok |
| IRC-02 | Superelevation and side-friction demand | 3 | ok |
| IRC-03 | Minimum transition length | 11 | ok |
| IRC-04 | Longitudinal gradient within limits | 3 | ok |
| IRC-06 | Vertical curves: sight distance and spacing of grade changes | 2 | ok |
| ALN-02 | KMZ alignment vs Curve Report coordinates | 0 | ok |
| PRJ-01 | Project length statements consistent with stated limits | 2 | ok |
| PRJ-02 | Chainages in reports lie within the project stretch | 1 | ok |
| EST-01 | Spreadsheet errors graded by impact on Total Project Cost | 3 | ok |
| EST-02 | Unlinked sheets containing out-of-scope data | 2 | ok |
| EST-03 | Abstract arithmetic: Quantity × Rate = Amount | 0 | ok |
| EST-04 | RECAP: civil cost equals the sum of sub-estimates | 0 | ok |
| CMP-01 | Appendix A-IV chainage correspondence table present | 1 | ok |
| CMP-02 | Documents referenced by Schedule B are supplied | 1 | ok |
| CMP-03 | Required input documents available | 0 | ok |
| STD-01 | The manual the contract designates matches the project's lane configuration | 1 | ok |
| STD-02 | Costed cross-section vs IRC:SP:84 and applicable circulars (with declared deviations) | 0 | ok |
| STD-03 | Clauses cited by the contract support the values stated | 1 | ok |
| STR-09 | Underpass clearances vs the contract clearance table and IRC:SP:84 cl. 2.10.2 | 0 | ok |
| IRC-05 | Horizontal curve radius vs IRC:SP:84 Table 2.6 | 5 | ok |
| PAV-01 | Design-traffic table arithmetic (IRC:37 cl. 4.6) | 0 | ok |
| PAV-02 | Adopted design traffic covers the cumulative traffic over the design life | 0 | ok |
| PAV-03 | Lane distribution factor matches the carriageway configuration (IRC:37 cl. 4.5.1) | 0 | ok |
| PAV-04 | Base-year commercial traffic and the projection agree across reports | 0 | ok |
| PAV-05 | IRC:37 performance models re-computed (allowable strains, reliability, C, MR) | 0 | ok |
| PAV-06 | Layer moduli re-computed (IRC:37 Eq. 6.1/6.2 and 7.1) | 0 | ok |
| PAV-07 | Service-road pavement vs the service-road circular listed in Schedule D | 1 | ok |
| PAV-08 | Pavement crust agrees across the design report, TCS drawings and the costed cross-section | 0 | ok |
| DUP-01 | The same physical structure is not costed twice in the estimate | 0 | ok |
| DUP-02 | Repeated line items within an abstract sheet | 0 | ok |
| DUP-03 | Circulars listed in Schedule D: repeats and same-file revisions | 3 | ok |
| DUP-04 | Schedule B does not itemise one structure twice | 0 | ok |
| PAV-09 | Stated allowable subgrade strain corresponds to a stated design traffic (any layout) | 0 | ok |
| PAV-10 | Adopted design traffic is not below the computed design traffic (any layout) | 0 | ok |
| STD-04 | Code editions: superseded edition used for design; two editions designated together | 0 | ok |
| CMP-04 | No drafting placeholders or instructions to the DPR consultant left in the schedules | 1 | ok |
| DUP-05 | A chainage range is not listed twice in one Schedule B table | 0 | ok |
| FAC-01 | Schedule C facilities vs road furniture drawings | 2 | ok |
| FAC-02 | Facility quantities in the cost estimate vs Schedule C and the drawings | 1 | ok |
| FAC-03 | Bus stop locations vs IRC:80-2022 (curves, summits, staggering) | 1 | ok |
| FAC-04 | Toll lanes in Schedule C vs NHAI Policy Circular 17.5.82 | 1 | ok |

## Coverage

| Comparison | Items A | Items B | Matched | Only A | Only B | Ambiguous |
|---|---|---|---|---|---|---|
| Schedule B ↔ Plan & Profile | 179 | 181 | 179 | 0 | 2 | 0 |
| Schedule B ↔ Cost Estimate | 179 | 183 | 179 | 0 | 4 | 0 |
| Schedule A ↔ P&P (existing) | 114 | 74 | 74 | 40 | 0 | 0 |

## Cost estimate formula trace

- Cached error cells: **1,321**; on a path to the Total Project Cost: 0; undetermined: 0; in live (feeding) sheets: 20; in disconnected sheets: 1301
- Internal dependency graph of the total (references within this workbook): **complete** - 100,847 precedent cells, 84,619 formulas parsed, 1 formula(s) with unresolved references (0 in the total's precedents)
- Full dependencies of the total (including other workbooks): **NOT complete** - 28 of the total's precedent formulas link to workbooks not supplied (114 such formulas in the whole workbook). The statement "0 error cells reach the total" covers this workbook's internal formulas only; the cost total is not fully verifiable from the submission.

## Existing-to-design chainage map

- Control points: 85 read, 74 used, 11 agreeing duplicates merged, 0 conflicts, 0 non-monotonic points rejected
- Discontinuities (not interpolated): 140600-141080 m (ratio 0.698)
- Gaps over 3 km (unmapped): 133260-140600 m

## Synthetic testing results (seeded defects)

_These figures come from defects deliberately planted into copies of the real documents. They measure whether the tool detects known, injected inconsistencies of the kinds tested; they are **not** a measure of real-world precision or recall on unseen DPRs._

- Synthetic recall: 22/22 planted defects applied, **22 detected** (22/22); each defect credited only through a finding no other defect claimed
- New findings in the mutated run: 38, attributable to a planted defect: 38 (38/38); false alarms: 0
- Baseline findings replaced by the mutation (same issue, new value): 3
- Synthetic negative controls: 6/6 applied; new findings 0, baseline findings lost 0 -> **PASS**

| ID | Planted defect | Detected | Credited findings |
|---|---|---|---|
| M01 | Schedule B: new box culvert moved 30 m (133+490 → 133+520) | yes | 2 |
| M02 | Schedule B: minor bridge 155+103 span 2×7.0 → 2×9.0 | yes | 2 |
| M03 | Schedule B: pipe culvert 156+100 row removed | yes | 3 |
| M04 | Schedule B: new minor bridge moved 40 m (134+210 → 134+250) | yes | 2 |
| M05 | TCS Schedule: segment 1 stated length 570 → 590 m | yes | 2 |
| M06 | TCS Schedule: segment 3 end 119+200 → 119+230 (overlap with segment 4) | yes | 2 |
| M07 | Schedule A: declared box culvert count 21 → 23 | yes | 1 |
| M08 | Schedule A: project length 56.355 → 56.535 km | yes | 1 |
| M09 | Cost Estimate: minor bridge 131+038 span 1×7 → 1×9 | yes | 1 |
| M10 | Cost Estimate: pipe culvert 126+780 costed at 126+805 (25 m) | yes | 1 |
| M11 | Schedule B footpath table: skew of major bridge 135+540 55° → 35° | yes | 1 |
| M12 | Schedule B: box culvert 122+200 span 1×3.0 → 1×4.0 | yes | 2 |
| M13 | Cost Estimate: major bridge chainage 160+655 → 160+690 | yes | 1 |
| M14 | Cost Estimate (Lane Configuration): TCS-5 DBM costed 50 → 40 mm | yes | 1 |
| M15 | Cost Estimate: box culvert 158+740 re-entered at 158+675, 15 m from the identical 158+660 (a structure costed twice) | yes | 3 |
| M16 | Pavement report: lane distribution factor 0.75 → 0.60 (table not recomputed) | yes | 3 |
| M17 | Pavement report: main-carriageway design traffic 75 → 60 msa (below the projected 67.3 msa) | yes | 2 |
| M18 | Schedule B: VUP 130+250 vertical clearance 5.5 → 5.0 m | yes | 1 |
| M19 | Curve Report (VCR): crest at 117+089.59 shortened 332.7 → 150 m (K unchanged) | yes | 2 |
| M20 | Schedule C: bus shelter 124+460 moved to the other side (RHS → LHS) | yes | 1 |
| M21 | Cost Estimate (Abs-Bus Bay): bus bays with shelter costed 7 → 9 (amount not recomputed) | yes | 3 |
| M22 | Curve Report (HCR): circular length of curve 287 (HIP 161+894.52) 394.277 → 374.277 m | yes | 1 |

| ID | Negative control (must produce no finding) |
|---|---|
| N01 | Schedule B: box culvert chainage +1 m (inside the 2 m rounding tolerance) |
| N02 | Schedule B: wording change in narrative text (no rule depends on it) |
| N03 | Cost Estimate: culvert chainage +1 m (inside tolerance) |
| N04 | Cost Estimate: rate changed in a sheet not linked to the total and not checked by any rule |
| N05 | Cost Estimate: crust changed in the superseded 'Old TCS' sheet, which no total depends on |
| N06 | Schedule C: bus shelter chainage +10 m (inside the 30 m tolerance against the drawing) |

## Real findings on the sample DPR - preliminary verification (reported separately)

_Developer labels were assigned while building the tool and are not independent: they are preliminary verification, not a precision measurement, and no real-world precision figure is claimed from them. Independent precision requires officer decisions (review console) or a separate labeller._

- developer (not independent): 29 of 105 findings checked against the source documents; 29 confirmed, 0 not confirmed (no precision figure claimed)
- developer, AI-assisted (not independent): 74 of 105 findings checked against the source documents; 74 confirmed, 0 not confirmed (no precision figure claimed)
- Checked by severity: Critical 2/2, Major 33/33, Minor 46/47, Advisory 22/23

## Fitted vs layout-independent reader on the sample DPR

_The full engine run twice with every rule unchanged: Schedule B read by the original fitted reader, then by the semantic layer (`python eval/reader_compare.py`). Findings compared by rule and title (same issue, same values)._

- Fitted reader: 105 findings; semantic reader: 105; **identical: 105**; only fitted: 0; only semantic: 0
- Checks verified consistent: fitted 52, semantic 53

## Generalisation to other consultants (semantic layer)

_Public NHAI/NHIDCL technical schedules of other projects, read by the original (consultant-fitted) extractor and by the semantic layer. No human labels: the self-check reconciles itemised structures with each document's own summary table._

| Document | Pages | Schedules found | Baseline structures | Semantic structures | Self-check (families) |
|---|---|---|---|---|---|
| X1_nhai_two_lane_A_to_D.pdf | 45 | A, B, C, D | 21 | 4 | 1/2 |
| X2_nhai_A_to_D_H.pdf | 76 | A, B, C, D, H | 18 | 7 | 0/2 |
| X3_nhai_kantakapalle_HAM.pdf | 106 | A, B, C, D | 3 | 58 | no summary table |
| X4_nhai_bce_pkg2.pdf | 145 | A, B, C, D | 0 | 133 | no summary table |
| X5_nhidcl_karimganj.pdf | 76 | A, B, D | 0 | 57 | 2/4 |
| X6_nhidcl_2025.pdf | 186 | A, B, C, D, E, F, G, H | 19 | 48 | no summary table |
| X7_nhidcl_modified.pdf | 95 | A, B, D | 3 | 150 | 2/3 |
| X8_nhidcl_epc.pdf | 134 | A, B, C, D, F, G, H | 228 | 191 | no summary table |

- Total: baseline **292**, semantic layer **648** structures
- How columns were understood: lexicon+values 505, rejected 99, unresolved 32, values 16
- Sample Schedule B vs verified reference: 180/180 reference structures found (recall 1.0); precision 1.0 (0 structures read by the semantic layer only)
- Audit round 1 (random 10 per document per extractor, each checked against its source row; labeller: developer (not independent)): baseline 21/46 correct; semantic 64/71 correct. The semantic-layer errors found were fixed by general rules (type codes only in type columns, heading function over construction form, IRC:SP:13 culvert span limit), then measured on a fresh sample:
- Audit round 2 (fresh seeded sample, same criterion): baseline 17/46 correct; semantic 65/67 correct. Raw counts above include each extractor's false readings; the audits estimate them.
- Where the baseline reads more structures than the semantic layer, the audit shows the extra readings are mostly false: X1 (baseline 21, semantic 4: audited correct baseline 0/10, semantic 4/4); X2 (baseline 18, semantic 7: audited correct baseline 2/10, semantic 6/7); X8 (baseline 228, semantic 191: audited correct baseline 2/10, semantic 10/10). The semantic layer's lower count is reported as is; what it cannot read is left unread, never guessed.
- Model: none (0 calls)

## Unseen DPRs (other projects, full engine)

_`python eval/test_dprs.py`: public main reports and schedules of other NHIDCL projects; drawings and estimates are not published. Findings are hand-checked in docs/TEST_DPRS.md._

| Project | Documents | Facts | Findings (C/Ma/Mi/A) | Passed | Not evaluated | Execution |
|---|---|---|---|---|---|---|
| T1_Bilasipura_Chapar_PKG1 | DPR, PAV, SCH_A, SCH_B, SCH_C, SCH_D, TRAFFIC | 521 | 6 (0/1/4/1) | 3 | 34 | OK |
| T2_Badarpur_Churaibari_PKG6 | DPR, PAV, SCH_A, SCH_B, SCH_D, TRAFFIC | 118 | 12 (0/2/7/3) | 8 | 31 | OK |
| T3_Senapati_Imphal_PKG4-5 | DPR, PAV, TRAFFIC | 2928 | 5 (0/4/0/1) | 0 | 37 | OK |
| T4_Dimapur_Bypass | DPR, PAV, TRAFFIC | 45 | 1 (0/0/0/1) | 1 | 38 | OK |

## Wording stress test (headers the system has never seen)

_Real tables from the external schedules and the sample; every column whose meaning both its header and its values confirmed gets a paraphrased header that the lexicon does not recognise (checked in code). Values and captions are unchanged. `wrong` is a different field (the dangerous case); `lost` is left unlabelled (reported as not read, never guessed). 'chainage' and 'chainage_from' count as the same role. Every model label must also pass the code checks (allowed field, one column per field, plausible range, values)._

- 60 tables, 193 columns (seed `wording-v1`)

| Reader | Recovered | Wrong | Lost | Calls |
|---|---|---|---|---|
| No model (values only) | **122/193** | 1 | 70 | - |
| ollama `qwen2.5:3b-instruct` | **147/193** | 7 | 39 | 54 calls, 0 unanswered, answers replayed from the first run's cache |
| gemini `gemini-3.8-flash` | **180/193** | 1 | 12 | 54 calls, 0 unanswered |
| gemini `gemini-4-hydrogen` | **180/193** | 1 | 12 | 54 calls, 0 unanswered |
| openrouter `nvidia/nemotron-3-ultra-550b-a55b:free` | **178/193** | 2 | 13 | 54 calls, 5 unanswered |
| nim `nvidia/nemotron-3-ultra-550b-a55b` | **184/193** | 1 | 8 | 54 calls, 0 unanswered |

On the 55 tables that every model answered (the others hit a free-tier quota):

| Reader | Recovered | Wrong | Lost |
|---|---|---|---|
| No model | 114/177 | 0 | 63 |
| ollama `qwen2.5:3b-instruct` | 135/177 | 6 | 36 |
| gemini `gemini-3.8-flash` | 167/177 | 0 | 10 |
| gemini `gemini-4-hydrogen` | 167/177 | 0 | 10 |
| openrouter `nvidia/nemotron-3-ultra-550b-a55b:free` | 170/177 | 1 | 6 |
| nim `nvidia/nemotron-3-ultra-550b-a55b` | 171/177 | 0 | 6 |

| Field | No model | qwen2.5 (ollama) | gemini-3.8-flash (gemini) | gemini-4-hydrogen (gemini) | nemotron-3-ultra-550b-a55b (openrouter) | nemotron-3-ultra-550b-a55b (nim) |
|---|---|---|---|---|---|---|
| chainage | 41/50 | 41/50 | 49/50 | 48/50 | 48/50 | 49/50 |
| chainage_from | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| chainage_to | 8/9, 1 wrong | 8/9, 1 wrong | 8/9, 1 wrong | 8/9, 1 wrong | 8/9, 1 wrong | 8/9, 1 wrong |
| count | 0/7 | 1/7 | 5/7 | 5/7 | 4/7 | 5/7 |
| length | 0/12 | 3/12 | 12/12 | 12/12 | 12/12 | 12/12 |
| skew | 0/6 | 3/6 | 6/6 | 6/6 | 5/6 | 6/6 |
| span_arrangement | 40/40 | 40/40 | 40/40 | 40/40 | 40/40 | 40/40 |
| structure_type | 18/25 | 22/25 | 23/25 | 23/25 | 24/25 | 24/25 |
| tcs_type | 9/10 | 9/10 | 10/10 | 10/10 | 10/10 | 10/10 |
| vertical_clearance | 0/9 | 6/9, 2 wrong | 9/9 | 9/9 | 8/9 | 9/9 |
| width | 0/19 | 8/19, 4 wrong | 12/19 | 13/19 | 13/19, 1 wrong | 15/19 |
