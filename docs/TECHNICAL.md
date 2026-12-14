# DPR Sentinel — Technical Documentation

1. Architecture  2. Fact model and provenance  3. Chainage handling  4. Validation logic (rule catalogue)
5. Severity and classification policy  6. Evidence and review workflow  7. Accuracy assessment
8. Performance  9. Limitations  10. Extending the system

---

## 1. Architecture

```
            ┌────────────── data/raw (14 documents, local) ──────────────┐
            │  PDF schedules · TCS · drawings · reports · XLSX · KMZ   │
            └──────────────┬──────────────────────────────┬──────────────┘
                 PyMuPDF tables/blocks/words       openpyxl values + formulas
                           │                              │
                ┌──────────▼──────────────────────────────▼──────────┐
                │  Extractors (30)  → Facts {raw, norm, source, method, confidence}
                │  JSON cache keyed on SHA-256 of file content        │
                └──────────┬─────────────────────────────────────────┘
                           │  + ChainageMap (existing→design, from drawings)
                           │  + FormulaGraph (84k-formula cell dependency graph)
                ┌──────────▼──────────┐
                │ Rule engine (55)    │  each rule: id, pack, logic text, clause, code
                │ ok() / skip() / Finding
                └──────────┬──────────┘
          findings.json · summary.json · facts.json
                ┌──────────▼───────────────────────────────┐
                │ Web console · Excel register · PDF        │ ← officer decisions (reviews.json)
                └───────────────────────────────────────────┘
```

**Design principles** (adopted after an independent audit of the first proposal):
1. **Deterministic findings.** No LLM produces a finding, a value or a code requirement. The semantic layer may ask a model (by default NVIDIA NIM when `NVIDIA_API_KEY` is set; without a key no model is called and all processing is local; also local Ollama, OpenRouter, Gemini) to label a table column that the lexicon and values could not identify; the label is used only if the column's values confirm it ([SEMANTIC.md](SEMANTIC.md)).
2. **Keep raw and normalised values side by side.** Every fact keeps the exact source text with its normalised value, the method and a confidence.
3. **Cite both sides of every comparison.** A finding without evidence from both documents is not emitted.
4. **Say what was not checked.** Rules record their passes (`ok`) and the checks they could not evaluate (`skip`), and both are shown to the officer.
5. **Prefer fewer checks that are validated** to broad, unreliable coverage.

## 2. Fact model and provenance

`dprcheck/models.py` (pydantic):

| Model | Fields |
|---|---|
| `Source` | `doc_id, page, bbox, sheet, cell, raw_text, section` |
| `Fact` | `id` (content hash), `kind`, `raw`, `norm`, `source`, `method` (table_parser / text_parser / drawing_table / excel_cell / formula_graph), `confidence` |
| `Evidence` | `role` (A side / B side / context), `label`, `value`, `source`, `fact_id` |
| `Finding` | `rule_id, pack, title, classification, severity, confidence, description, evidence[], requirement, suggested_action, chainage_m, status` |

Finding IDs are stable hashes of the rule, title and evidence, so an officer's decision stays attached to its finding across re-runs.

**Extractors** (`dprcheck/extract/`):

| Extractor | Source | Method | Facts |
|---|---|---|---|
| `schedule_b` | Schedule B tables (culverts, bridges, VUP/LVUP/PUP, flyover, junctions, footpath list, §7.7 counts) | Table rows classified by section heading and caption text, not page numbers | 222 |
| `schedule_a` | Schedule A existing structures and §10 counts | Table parser | 120 |
| `plan_profile` | 83 rotated drawing sheets: structure call-outs, structure-detail tables (existing + proposed rows), curve labels | Word/line geometry on the vector text layer | 534 |
| `tcs_schedule` / `tcs_drawings` | TCS schedule (126 segments), TCS drawings | Table parser / title search | 126 / 13 |
| `hcr` / `vcr` | Curve report workbook | Cell parser | 100 / 132 |
| `est_structures` | Culvert, Bridge and Grade Separator sheets (culverts, bridges, VUP/LVUP/PUP, flyovers, FOBs) | Cell parser, header located by labels | 183 |
| `est_tcs`, `est_abstract`, `est_recap` | Cost estimate sheets | Cell parser | 53 / 145 / 49 |
| `est_errors`, `est_links` | All 74 sheets, including cells under merged ranges | Formula dependency graph | 1,321 / 1 |
| `est_sheet_profile` | Every sheet not linked to the total: chainage-column values and scope keywords | Cell parser | 35 |
| `project_lengths`, `project_limits`, `report_chainages` | Schedules and reports | Regex with line context | 10 / 8 / 722 |
| `rf_facilities` | Road furniture drawings (58 sheets): bus shelter, bus bay and truck lay-bye labels with the chainage and side written on them; where a label carries no chainage it is estimated by projection onto the sheet's 100 m chainage ticks and marked as estimated | Word geometry on the vector text layer | 32 |
| `sch_c_facilities` | Schedule C: truck lay-bye and bus shelter tables (chainage, side) and the stated number of bus bays | Text rows under the section headings | 24 |
| `kmz` | Alignment KMZ (line work in WGS84) and the Curve Report's element coordinates (UTM): distance of each element start point from the KMZ alignment | WGS84→UTM (Krüger series, no GIS library); spatial grid index (each segment in every 200 m cell its bounding box covers; tested against brute force) | 344 |

## 3. Chainage handling

- **Parsing.** `116+910`, `118/745`, `Km 118.745` and metre integers (in Excel) are all normalised to metres. The raw string is kept.
- **Two systems.** Schedule A and the reports often use **existing** chainage; Schedule B, the drawings, the TCS schedule and the estimate use **design** chainage. Every fact is tagged with its system, and the two are never compared directly.
- **Document-derived mapping.** The Plan & Profile structure-detail tables print the *existing* and *proposed* chainage of the same structure. From these the engine builds a monotonic piecewise-linear `ChainageMap`. Nothing is discarded silently:
  - Control points at the same existing chainage are merged if their design chainages agree within 2 m. If they conflict, all of them are excluded, recorded, and reported (STR-08).
  - The largest monotonic subset is kept, computed as a longest increasing subsequence. One bad point therefore cannot cascade into dropping the good points after it. Rejected points are recorded and reported as Advisory.
  - An interval whose design/existing ratio falls outside 0.75–1.33 is a **discontinuity** (realignment or bypass) and is never interpolated across.
  - Where the nearest control points are more than 3 km apart, the location is reported as **unmapped**.
  - **On this DPR:**
    - 83 control points were read and 72 used. The 11 dropped points are duplicates that agree with points already kept; there are 0 conflicts and 0 non-monotonic points.
    - There is one discontinuity at existing 140+600–141+080 (ratio 0.70) and one gap over 3 km at existing 133+260–140+600, which is the realigned section.
    - The offset varies from 2,065 m to 2,315 m, so a constant offset would have been wrong by up to 250 m.
- Schedule A Appendix A-IV, which should contain this correspondence table, is empty. That is itself reported (CMP-01).

## 4. Validation logic — rule catalogue

Tolerances: chainage differences ≤ 2 m are treated as rounding. Matching windows are ±40 m for culverts and underpasses, ±60 m for bridges and FOBs, ±100 m for ROBs, and ±150 m for grade separators. Matching is **globally optimal one-to-one** within type family: the Hungarian algorithm (`scipy.optimize.linear_sum_assignment`) maximises the number of matched pairs and then minimises the total chainage difference.

A pair is **ambiguous** when either side has another in-window candidate within 5 m of the chosen distance and the pair is not an exact match. Ambiguous pairs are never reported as confirmed: their confidence is multiplied by 0.7 and the alternative candidates are listed as evidence. On this DPR, 0 pairs are ambiguous.

Absence findings ("not found in …") state their **search coverage**: how many entries of which families were searched, and from which pages or sheets.

### TCS pack
| Rule | Logic | Result on sample |
|---|---|---|
| TCS-01 | Consecutive segments abut: To(n) = From(n+1) | Passed (126 segments) |
| TCS-02 | Stated length = To − From | Passed |
| TCS-03 | First From / last To = design limits 116+670 / 172+900; Σ length = 56,230 m | Passed |
| TCS-04 | Every scheduled TCS type has a drawing | Passed |
| TCS-05 | Estimate's internal TCS sheet agrees with the TCS schedule (graded by whether it feeds the total) | 1 Minor (the sheet describes 4→6-lane and an elevated corridor; it is unlinked) |

### Structures pack
| Rule | Logic | Findings |
|---|---|---|
| STR-01 | Schedule B ↔ Plan & Profile: presence, chainage, type, span arrangement, bridge action | 5 |
| STR-02 | Schedule B ↔ Cost Estimate (Culvert, Bridge and Grade Separator sheets): presence, chainage, spans and action, for **every** Schedule B family. A family itemised in Schedule B but absent from the estimate is reported as a whole (Critical if more than 2 items). Families that Schedule B only declares as a count (here, FOBs) are reconciled by count | 24 |
| STR-03 | Schedule A existing structure ↔ existing row of the P&P structure table | 3 |
| STR-04 | Every existing structure has a defined treatment (P&P structure table, or a Schedule B row stated on the existing chainage; mapped through `ChainageMap`) | 15 |
| STR-05 | Declared counts (Schedule A §10, Schedule B §7.7) = itemised rows | 1 |
| STR-06 | Internal cross-references (footpath list vs bridge table; existing-chainage references vs Schedule A) | 2 |
| STR-07 | Junctions "below grade-separated structures" coincide with a VUP/LVUP/PUP/flyover | 7 |
| STR-08 | P&P call-out chainage = structure-table chainage. Also reports conflicting or out-of-order existing/proposed pairs found while building the chainage map | 1 |

### Alignment and IRC pack
Formulas are in `rules/alignment.py` and the requirements register; IRC:73-1980 (§9.3–9.5) and IRC:SP:23-1993 were read from the code texts. The clause references are shown with each finding for the officer to confirm.

| Rule | Logic |
|---|---|
| ALN-01 | P&P curve label (R, V, Lc, Ls) = Horizontal Curve Report entry. Lc is compared within half a unit of the precision the drawing prints ("Lc = 394" vs 394.277 m agrees). **Passed for all curves.** |
| IRC-01 | R ≥ V² / 127(e + f), with e = 0.07 and f = 0.15. **Passed.** |
| IRC-02 | (a) Side-friction demand f = V²/127R − e ≤ 0.15. Critical if > 0.16, else Major. (b) Normal camber shown where V²/225R > 2.5%: Major. (c) Provided e below V²/225R: a single aggregated Advisory to confirm the adopted e_max. Labels with no legible e are skipped and listed. |
| IRC-03 | Ls ≥ max(0.0215V³/(C·R), 2.7V²/R), with C = 80/(75+V) bounded to 0.5–0.8. A shortfall ≤ 5% is Advisory/potential. |
| IRC-04 | Grade ≤ 3.3% limiting gradient. Grades above the 2.5% ruling gradient are Advisory. |
| IRC-06 | Every vertical curve re-computed: K × A = stated length; a crest long enough for intermediate sight distance (Schedule D asks for it; SP:84 cl. 2.9.5) and a valley for headlight stopping sight distance, at the speed that applies at its chainage (the Schedule D reduced speed inside the listed stretches, the highway's design speed elsewhere); grade changes ≥ 150 m apart and curves not overlapping (cl. 2.9.6.1). Length formulas of IRC:SP:23-1993 §5.7 and §6.3.3, read (crest NS²/4.4 stopping, NS²/9.6 intermediate; valley NS²/(1.5 + 0.035S)), and its Table 7 minimum lengths; the formulas reproduce the "Minimum K" columns of the consultant's own report. **1 Minor potential:** 10 curves outside the reduced-speed stretches are designed for 80 km/h, 3 crests short of stopping sight distance at 100 km/h; Schedule D's declared deviation (vertical profile for at least 80 km/h) covers them but conflicts with its own Annexure-II stretch list. All 130 curves meet their own stated speed and the Table 7 minimum; no grade changes within 150 m. **1 Advisory** (§7.1(ix), listing only): 15 minimum-K vertical curves have their apex on a horizontal curve below 400 m radius. |
| ALN-02 | Every Curve Report element start point (343, UTM) lies on the KMZ alignment line work within 0.5 m. **Passed: largest offset 0.10 mm.** A KMZ from another revision, or shifted, is reported. |

*Why IRC-02 is built this way:* the DPR does not state its adopted e_max, and IRC:SP:84 practice may cap it at 5%. Flagging every curve below the formula value would produce a wall of false Majors. The safety-relevant quantity, side-friction demand, is checked strictly. The policy question is raised once, as an Advisory.

### Project, Estimate and Completeness packs
| Rule | Logic |
|---|---|
| PRJ-01 | Every stated length = end − start of the system it refers to (design 56.230 km, existing 56.355 km). The system is resolved from the sentence context. |
| PRJ-02 | Report chainages that claim to be the project stretch must lie inside its limits. Mentions of other-scope sections (adjoining state, jurisdiction) are excluded. |
| EST-01 | Every cached error is traced through the cell-level dependency graph to `'RECAP (HAM)'!C45`, the Total Project Cost. Errors on a path to it are Critical, and none is ever dropped: any beyond 40 are reported as a Critical aggregate. The other grades are given only if the **internal** trace (references within the workbook) is complete: an error inside a live sheet but not on the path is Minor, and one in a disconnected sheet is Advisory. If the trace is incomplete, "not on a path" is not proven, so those errors are reported as **undetermined** (Major), never as safe. Internal completeness is kept separate from **full dependency completeness**: if any of the total's precedents link to workbooks not in the submission, a Major finding states that the total cannot be fully verified, and the pass statement says so. |
| EST-02 | A sheet not linked to the total is called "another scope" only on evidence from its own content. Strong evidence is either ≥ 50% of the values in its *chainage* columns lying outside the Schedules' limits (± 1 km), or a lane configuration that contradicts the project (6-lane, elevated). Mentions of structure types that Schedule B declares as nil (ROB, SVUP…) are supporting indications only. Every other unlinked sheet is listed as "not linked, content not assessed" (Advisory). |
| EST-03 | Quantity × Rate = Amount on every abstract line (tolerance 0.5% or Rs 1). **Passed.** |
| EST-04 | RECAP Total Civil Cost = Σ sub-estimates, with unique labels. **Passed.** |
| CMP-01..03 | Appendix A-IV present; the GADs referenced by Schedule B are supplied; all registered inputs are present. |

### Facilities pack (Schedule C)
| Rule | Logic | Sample DPR |
|---|---|---|
| FAC-01 | Every bus shelter and truck lay-bye Schedule C locates is on the road furniture drawings at the same chainage (30 m; 150 m where the drawing position is estimated) and on the same side; drawn facilities missing from Schedule C; stated bus-bay number vs the drawings. Repeats on overlapping sheets are counted once | 23 of 23 locations found. 1 Minor: bus shelter 127+740 is LHS in Schedule C, RHS on the drawing. 1 Minor potential: Schedule C states 7 bus bays, the drawings label 6 |
| FAC-03 | Bus shelter locations vs IRC:80-2022 §4.2 (not on horizontal curves or summit tops, as far as possible) and §5.10 (opposite stops staggered); listed for shelters on curves below the 400 m desirable radius, on minimum-K crests, or opposite each other at one chainage | 1 Advisory: 8 shelters, e.g. 140+220 LHS on an R 230 m curve; 130+300 LHS and RHS at the same chainage on a minimum-K crest |
| FAC-04 | Toll lanes Schedule C requires vs NHAI circular 17.5.82 (≥ 6 / 8 / 12 for a 2- / 4- / 6-lane highway); Major if no Schedule D deviation, Minor if one is declared; potential where MLFF is stated | 1 Major potential: Schedule C §2.1 requires 4 toll lanes (2+2) and cites the circular (minimum 8); MLFF stated, no deviation in Schedule D |
| FAC-02 | Bus bays, bus shelters and truck lay-byes costed in the estimate abstracts vs Schedule C and the drawings (a "bus bay with shelter" line counts for both) | 1 Minor potential: 27 shelters costed (7 with bays + 20), 21 in Schedule C and on the drawings |

### Standards, Pavement and Duplicates packs (code compliance)
These rules test the documents against the codes, circulars and contract rather than against each other. Every value they test is an entry of the requirements register (`dprcheck/requirements/register.yaml`). The entry's verification status caps the severity a finding can claim, and precedence runs code < circular listed in Schedule D < declared contract deviation. Full catalogue, sources and caveats: [REQUIREMENTS.md](REQUIREMENTS.md).

| Rule | Logic | Sample DPR |
|---|---|---|
| STD-01 | The designated manual matches the lane configuration | 1 Major: SP:73 (two-lane) designated for a four-lane project |
| STD-02 | Costed cross-section vs SP:84 / listed circulars, with declared deviations | Passed (circular 186381 read from its official text: 1.5 m + 1.0 m open country, 2.5 m built-up); median and service-road shortfalls recorded as declared deviations |
| STD-03 | Clauses cited by Schedule B support the stated values | 1 Minor: 1.5 m paved shoulder attributed to SP:84 cl. 2.6 |
| STR-09 | Underpass clearances vs contract table and SP:84 cl. 2.10.2 | Passed (19) |
| IRC-05 | Radius vs SP:84 Table 2.6, with Schedule D reduced-speed stretches | R 230 m < 250 m: 1 Major potential (e = 5% on drawing fails the 80 km/h formula), 3 Minor potential (inside an 80 km/h stretch and meet the formula); 1 Advisory |
| PAV-01..08 | IRC:37 design re-computed from its printed inputs: traffic arithmetic, design-life traffic, LDF, base-year counts, allowable strains, moduli, service-road circular, crust consistency | 1 Major (service-road layers vs circular 254799 para 3(B)(ii)(b)); 7 passed |
| DUP-01..04 | Duplicate candidates corroborated against a second source; structure register | 3 Advisory (circular repeats / revisions); register of 184 structures |
| PAV-09, PAV-10, STD-04, CMP-04, DUP-05 | Format-independent checks added after the unseen-DPR test ([TEST_DPRS.md](TEST_DPRS.md)): stated allowable strain vs stated traffic; adopted vs computed traffic in any table; superseded or doubled code editions; template placeholders; repeated chainage ranges | 1 Advisory (CMP-04); 3 passed |

## 5. Severity and classification policy

| Severity | Meaning | Examples |
|---|---|---|
| **Critical** | Safety- or scope-affecting, or a cost-total error | Side friction > 0.16; a design input taken from outside the project stretch; an error reaching the Total Project Cost |
| **Major** | Will propagate to construction, cost or approval if not resolved | Span or chainage mismatch > 10 m between schedule, drawing and estimate; a structure missing from a document; TCS gap |
| **Minor** | Inconsistency that needs correction but has limited downstream impact | Shift ≤ 10 m; internal cross-reference slips; count mismatch; errors in sheets not on the cost path |
| **Advisory** | For the officer's judgement | Policy confirmation (adopted e_max); marginal transition shortfall ≤ 5%; gradients between ruling and limiting |

Classifications:
- **Confirmed**: same item, unambiguous match, values differ.
- **Potential**: match by proximity, or the interpretation depends on an assumption.
- **Missing**: an expected item or document is absent.

Confidence combines the extraction confidence of both facts with the match distance relative to the window, multiplied by the verification factor of the requirement it tests (source-read 1.0, secondary 0.6, unverified 0.4). Severity is set by the consequence alone; the source quality of a requirement never raises or lowers it, but a secondary or unverified requirement makes the finding *potential* and is labelled with every finding ([REQUIREMENTS.md](REQUIREMENTS.md) §1).

**Circular coverage matrix.** Every circular the contract cites is listed with whether it is registered and whether a rule tests it. A cited circular without a register entry is a *coverage gap*, never a pass. Applicability conditions that the DPR cannot settle (a bid date) are reported as unresolved. Uploaded circular PDFs are recognised and matched, but a person writes the rule ([REQUIREMENTS.md](REQUIREMENTS.md) §8).

## 6. Evidence and review workflow

- **PDF evidence.** `evidence.pdf_crop` renders the region around the fact's bbox with a red outline. It works on rotated drawing sheets by rendering un-rotated and turning the image upright.
- **Excel evidence.** `evidence.excel_snippet` shows the cell in its row and column context, with the cell highlighted.
- **Console.** The web console (`python web/server.py`, http://localhost:8600) is a standard-library HTTP server with a JSON API over the engine, and a front end in plain ES modules (no framework, no build step, no internet needed). The flow:
  - **Start.** The officer chooses between uploading a DPR and opening a sample (NH-753B or one of the four unseen DPRs).
  - **Documents.** Uploaded PDF and .xlsx files are recognised from the file name, then schedule headings (the content router splits a bundle into Schedules A–D), then titles on the first pages; workbooks by their sheet names. The officer can correct any type before running. A main report also serves as the pavement and traffic report when those are not uploaded, as in `eval/test_dprs.py`.
  - **Run checks.** The engine runs unchanged in a subprocess with the DPR's environment (`DPR_DATA`, `DPR_OUT`, `DPR_MANIFEST`, model from `.env`); the screen shows readers and checks completed from its output.
  - **Review findings.** Severity filters, a ribbon of findings along the design chainage, a searchable list (keyboard: arrow keys or j/k), and the detail view with the requirement, suggested action, page crops (click to enlarge) and highlighted spreadsheet cells. The decision (Accept, Reject, Ask the consultant, plus remarks) is stored in `reviews.json`; "Save and go to next" moves to the next pending finding. Document-derived text is only ever inserted as text, never as HTML.
  - **Export.** The Excel register and the PDF report (both with the officer's decisions) and the findings JSON.
  - **Checks & coverage** and **Documents read** list every check with its logic and basis, passed and not-evaluated checks, cross-document matching, the seeded-defect and real-finding results, and the values read per document.
  - The earlier Streamlit console (`app.py`) is kept as a fallback.

## 7. Accuracy assessment

### 7.1 Synthetic testing with seeded defects, `eval/mutate.py`

Known errors are planted into **copies** of the real documents.
- **PDFs.** Text is replaced with PyMuPDF redaction, so the change goes through the same table and text extraction as the original. A table row can also be removed.
- **Excel.** Cells are edited at XML level, so all other formulas and cached values are untouched.

The full pipeline is re-run on the mutated set (`DPR_OVERLAY`), and new findings are compared with the baseline run.

**Attribution is one-to-one.** Maximum bipartite matching credits each planted defect only through a finding that no other defect has claimed. Each remaining attributable finding is credited to exactly one defect. A finding attributable to no defect counts as a false alarm.

**Negative controls** run as a separate set. They are changes that must produce no finding:
- a 1 m chainage shift inside the 2 m tolerance, in Schedule B and in the estimate;
- a wording change in narrative text;
- a rate change in an unlinked sheet that no rule checks.

All live figures are in [RESULTS.md](RESULTS.md).

| ID | Planted error | Detected by |
|---|---|---|
| M01 | Schedule B box culvert moved 30 m | STR-01, STR-02 |
| M02 | Schedule B minor bridge span 2×7 → 2×9 | STR-01, STR-02 |
| M03 | Schedule B pipe-culvert row deleted | STR-01, STR-02, STR-05 (count 22 vs 21) |
| M04 | Schedule B minor bridge moved 40 m | STR-01, STR-02 |
| M05 | TCS segment length 570 → 590 m | TCS-02, TCS-03 |
| M06 | TCS segment end shifted (overlap) | TCS-01, TCS-02 |
| M07 | Schedule A declared box culverts 21 → 23 | STR-05 |
| M08 | Schedule A project length 56.355 → 56.535 km | PRJ-01 |
| M09 | Estimate bridge span 1×7 → 1×9 | STR-02 |
| M10 | Estimate culvert chainage +25 m | STR-02 |
| M11 | Schedule B footpath-table skew 55° → 35° | STR-06 |
| M12 | Schedule B box culvert span 3.0 → 4.0 | STR-01, STR-02 |
| M13 | Estimate major-bridge chainage +35 m | STR-02 |
| M14 | Lane Configuration TCS-5 DBM 50 → 40 mm | PAV-08 |
| M15 | Estimate box culvert re-entered 15 m from an identical one | DUP-01, STR-02 |
| M16 | Pavement report LDF 0.75 → 0.60 on one page | PAV-01, PAV-03 |
| M17 | Pavement report design traffic 75 → 60 msa | PAV-02, PAV-05 |
| M18 | Schedule B VUP clearance 5.5 → 5.0 m | STR-09 |
| M19 | Curve Report crest at 117+089.59 shortened 332.7 → 150 m, K unchanged | IRC-06 |
| M20 | Schedule C bus shelter 124+460 moved RHS → LHS | FAC-01 |
| M21 | Estimate bus bays with shelter 7 → 9 (amount not recomputed) | FAC-02, EST-03 |
| M22 | Curve Report circular length of curve 287 (HIP 161+894.52) 394.277 → 374.277 m | ALN-01 |

**Synthetic result (seeded defects only):**
- 22 of 22 planted defects detected.
- 37 new findings, all 37 attributable to a planted defect under one-to-one attribution; none unattributable.
- 3 baseline findings were replaced by the same issue with the planted value.
- Negative controls: 6/6 applied (N06: a Schedule C bus shelter moved 10 m, inside the 30 m tolerance), 0 new findings and 0 baseline findings lost (**PASS**).

Caveats:
- The planted errors exercise the structures, TCS, count, length, pavement, duplicate and clearance rules. The IRC geometry and estimate-integrity rules are covered by the unit tests and by the cross-checks in 7.2, not by mutation.
- PDF edits can place the changed text at the end of the page's content stream. The pavement reader therefore also reads each page in position order as a fallback, so it reads an edited value in place.
- 18 + 5 cases is a small sample. The harness is designed to be extended: add an entry to `MUTATIONS` or `NEGATIVES`.
- These figures measure detection of *seeded* defects. They are not a measure of real-world precision; that is reported separately in 7.3.

### 7.2 Built-in consistency checks (no false-positive budget)

Several rules independently confirm that the extraction is correct, because they **pass** on the real data:
- ALN-01: every P&P curve label equals the Curve Report;
- TCS-01..04: 126 segments, no gap, Σ = 56,230 m;
- EST-03 and EST-04: estimate arithmetic.

Structure matching coverage is a second extraction check: 179/179 Schedule B structures were found on the drawings and 179/179 in the estimate, including all 33 underpasses and flyovers.

### 7.3 Real findings on the sample DPR (preliminary verification, reported separately)

Labels are kept in `eval/labels.csv`. Each row records the rule, a title substring, the TP/FP label, who labelled it and the basis. Officer decisions from the console are a second, independent source. `python eval/real_findings.py` reports results **per labeller** (a precision figure only for independent labellers) and never mixes the two sources. It also reports any label that no longer matches a finding, as a regression signal.

Current state (105 findings):
- **103 of 105 findings checked against the source documents and confirmed (TP).** That covers both Criticals, all 33 Majors, 46 of 47 Minors and 22 of 23 Advisories.
- 22 were labelled by the developer while building the tool. The other 74 were checked in one pass over every then-unlabelled finding: three verification agents each opened the cited pages and cells, re-read the values and redid each formula, and the developer reviewed each false positive and doubt.
- That pass found **5 false positives**, all STR-04 ("existing structure: treatment not shown"), and fixed them at the root (see the table below). The findings no longer exist, so they are not in the label file.
- 2 findings are unlabelled because the check was inconclusive:
  - PRJ-01 on the Schedule A p.15 length, where the wording may just mean the project length;
  - the IRC-02 superelevation Advisory, whose curve list wrongly included normal-camber curves. That is now fixed, and the finding is to be re-checked.
- All labels are **not independent**: the developer, assisted by AI agents, built the tool.
- No officer labels exist yet.

Independent precision must come from officer review or a separate labeller. Until then, quote "103 of 105 findings confirmed against the source, developer-checked (not independent)", not a precision figure for the tool.

False-positive classes found during verification were **fixed at the root and re-tested**, not suppressed:

| False-positive class | Root cause | Fix |
|---|---|---|
| 30+ superelevation Majors | e_max not stated; IRC-02 compared against 7% | Strict side-friction check, explicit-NC check, single Advisory |
| "Structure missing" at 134+940, 164+370, PUP 149+240 | Drawings place several call-outs in one text block | Split on each `TYPE:` |
| Spans dropped from findings | Finding-ID collision | ID includes the title |
| "Existing structure untreated" (×15) | Existing chainages printed in merged label blocks; realigned section unmapped | Read merged blocks; group unmapped section into one Minor |
| Canal syphon "missing" from estimate | Costed under the box-culvert sheet | Declared compatible types |
| P&P action "RETAIN + NEW" | Existing and proposed rows merged | Use the proposed row only |
| "Existing structure: treatment not shown" (×5, full verification pass) | A drawing table column was read from the first PDF block, so a stray label hid the chainage pair. Some tables print the pair inside a merged header. Schedule B rows stated on the existing chainage were not consulted | Read every block of a column top to bottom; keep a bare existing/proposed pair beside a structure-detail header; accept Schedule B rows on the existing chainage as a treatment |
| Superelevation Advisory counted normal-camber curves | A curve on camber was compared with V²/225R even when that is within camber | Camber curves within the camber limit are not listed |

**Officer review is the final measure.** Accept/Reject decisions in the console are stored per finding, so the precision of each rule can be computed from real use.

## 8. Performance

- **Hardware.** A Windows laptop, CPU only.
- **Cold run, no cache: about 2 minutes end to end (108–169 s measured).** This covers all extraction, including the 373 MB, 83-sheet Plan & Profile and the 84k-formula estimate.
- **Warm run.** Extraction is served from the JSON cache. All 56 rules take about 1 s in total, and a full warm run takes seconds.
- **Memory.** PDFs are opened lazily, and only the needed pages are parsed per extractor.

Output is deterministic: the same inputs always give the same register. Current counts (105 findings, 4,461 facts) are in [RESULTS.md](RESULTS.md).

**Run status: execution vs coverage.** Two separate statements are recorded in `summary.json` (`run_status`) and shown in the console banner, the Excel Summary, the PDF report and RESULTS.md:
- **Execution** - every extractor and rule ran without error. An exception never stops the others, but it marks execution **FAILED** (red banner) and `python -m dprcheck.engine` exits with code 2.
- **Validation coverage** - every registered input was supplied, every check was evaluated, and the cost total does not depend on material outside the submission. Each gap is listed (amber banner). Gaps do not change the exit code.
- `complete` is true only when both hold. On the sample DPR execution is OK and coverage is PARTIAL (3 gaps: IRC-02 partly and TCS-06 not evaluable, and the cost total's 28 links to workbooks not supplied).

**Extraction states and source coverage.** A structure is reported as missing only where the tool could confirm that it looked in the right place:
- **STR-02 (estimate).** A failed or missing extractor skips the check, with the reason stated. Otherwise each structure family is compared only if its estimate source sheet (Culvert, Bridge or Grade Separator) is confirmed, either in the workbook's sheet list or by structures extracted from it. A confirmed sheet that yields zero structures is compared, so its Schedule B structures are reported as not costed. Families whose sheet is not confirmed are excluded from the comparison, never reported as not costed, and recorded as a coverage gap ("not validated").
- **STR-01 (drawings).** A failed or missing extractor skips the check. A successful extraction that finds **zero** drawing structures is also skipped, with "drawing coverage not verified", because no independent check can confirm that the drawings were read. The skip is a coverage gap. Nothing is reported as missing and nothing as passed.

**Cache.** Extraction results are keyed on the SHA-256 of each input file's content plus the cache version, so any edit invalidates the cache even if the size and timestamp are unchanged.

## 8a. Regression tests

`python -m unittest discover -s tests` runs 197 tests (`tests/test_regressions.py`, `test_semantic.py`, `test_requirements.py`, `test_general.py`, `test_alignment.py` (ALN-01/02 and the KMZ spatial index against a brute-force search), `test_circulars.py` (including clause deletion and OCR of scanned circulars), `test_eval_consistency.py`, `test_doc_counts.py` (every rule, pack and passed-check count stated in the docs equals the code and the latest run), `test_title_block.py` (TCS-06), `test_saved_reviews.py` and others). Those in `test_regressions.py` each guard one corrected audit point; `test_general.py` guards the fixes and checks from the unseen-DPR test:
- optimal and ambiguous matching;
- STR-02 family coverage and count reconciliation;
- search-coverage evidence;
- formula-graph coverage (empty cached values, array formulas, defined names, external links, fail-closed trace);
- EST-01 aggregation;
- chainage-map duplicates, conflicts, monotonicity and discontinuities;
- CMP-01 with an empty map, empty TCS schedules and missing TCS lengths;
- EST-02 evidence;
- run completeness, and execution vs coverage (a missing input is a coverage gap, not an execution failure);
- internal vs full dependency completeness (external links inside and outside the total's precedents);
- cache invalidation on a same-size, same-timestamp edit;
- STR-02 with a failed extractor, a missing input, a successful zero-structure extraction, and a non-empty extraction with one expected sheet missing (coverage gap, `coverage_complete` false); STR-01 with zero drawing structures and with a failed extractor;
- evaluation wording (synthetic labels; no precision figure from developer labels);
- one-to-one attribution;
- the console's default decision and escaping.

A dataset-level test (skipped when the confidential data is absent) checks:
- that execution succeeded and that coverage reports the external dependencies;
- that the error count equals the number of error cells in the workbook XML;
- that `docs/RESULTS.md` and the documents' quoted figures match the outputs.

## 9. Limitations

- **Layout dependence.** The extractors key on table captions, labels and column semantics found in this consultant's documents. A different consultant's layout may need keyword and column-map tuning per extractor (no code changes to the rules). The semantic layer (`dprcheck/semantic/`, [SEMANTIC.md](SEMANTIC.md)) removes this for PDF structure tables and is benchmarked on 8 other projects' schedules; it is the default Schedule B reader of the engine (all 105 findings identical to the fitted reader's), while the other documents' readers and the Excel readers remain fitted. On four unseen DPRs ([TEST_DPRS.md](TEST_DPRS.md)) the fitted pavement reader found nothing in other consultants' pavement chapters; the format-independent checks (PAV-09/10, STD-04, CMP-04, DUP-05) found 20 true findings there. Scanned or outlined-text pages need the optional OCR step (`DPR_OCR=1`); tables read from OCR are unreliable.
- **Vector text only.** Scanned or rasterised drawings are not handled. An OCR fallback would be needed, and would be flagged as low confidence.
- **Clause references.** IRC formulas are curated, and clause numbers are shown for officer confirmation. A NHAI-maintained clause table is the intended source of truth.
- **e_max not stated** in this DPR, so superelevation adequacy is raised as a policy Advisory rather than graded.
- **TCS drawings.** Only the base type (TCS-1..13) is verifiable, because sub-type letters are split glyphs in the vector drawing.
- **Code values.** Register entries were transcribed from the IRC code texts and the circulars' official texts (`source-read`). An earlier secondary summary had given wrong shoulder values for 186381; such entries are now shown as potential with reduced confidence rather than at a lowered severity. Code edition years (STD-04) are secondary. IRC:SP:84 Amendment No. 1 was read and applied (cl. 5.4.1).
- **Entity resolution.** Structures are one record each across Schedule B, drawings and estimate (the structure register). Curves are matched per HIP between the Plan & Profile, the Curve Report and the KMZ, but are not yet held as one entity record with each source's representation, drawing revision and date. That is the next step, and it is where the remaining risk lies: deciding that two values describe the same engineering object under the same scope, revision and governing requirement.
- **Circulars.** 20 of the circulars Schedule D lists have no register entry and are reported as coverage gaps, not checked. Bid-date applicability conditions cannot be resolved from a DPR. Scanned circulars are read by local OCR when Tesseract is installed, and not recognised without it. See [REQUIREMENTS.md](REQUIREMENTS.md) §5.
- **Correspondence.** Query-reply letters are not read. A chainage a letter gives for a structure (e.g. 247+906) is not compared with the drawings (247+926); TCS-06 only compares each drawing's number with its own title.
- **Not yet covered:** quantity take-off of linear items (crash barrier, drain, service-road length) against the cross-section schedule and drawings (the sample's width-measurement quantities are zero; only facility counts are taken off, FAC-02); signs, markings and lighting on the road furniture drawings (only bus shelters, bus bays and truck lay-byes are read); the PATSC presentation.
- **Vertical curves.** IRC:SP:23 §7.1 sets no numbers for "sharp" horizontal or "pronounced" vertical curves, so the coordination check is an Advisory listing with stated, code-based definitions (below the SP:84 desirable radius; within 10% of minimum K). Sight distance on horizontal curves (set-back to obstructions) is not checked.
- **Road furniture positions.** A facility label without its own chainage is placed by projecting onto the sheet's 100 m ticks (±50 m) and matched with a 150 m window; the side is taken only from the label text.
- **Narrative understanding** is regex-plus-context. Statements whose chainage system cannot be resolved from their own sentence are kept as *unknown* and are not compared, which trades recall for precision.
- **Evaluation scale.** Detection is tested on one DPR with 22 synthetic seeded defects and 6 synthetic negative controls; 103 of 105 findings were verified against the source by the developer with AI assistance (not independent). No real-world precision or recall is claimed. Broader benchmarking needs more DPRs and officer-labelled outcomes.
- **Formula graph.** INDEX/MATCH ranges are taken whole. That can only add dependency edges, so an error could be shown as reaching the total when it does not, but never the reverse. One formula in the workbook has an unresolvable defined name (`STONE_COLUMN_1000_mm` → `RA!#REF!`); it is not among the total's precedents. 114 formulas link to other workbooks (28 among the total's precedents), and their values cannot be verified from the submission, so the cost total is reported as not fully verifiable.

## 10. Extending the system

- **Add a document.** Register it in `config.DOCS`, write an extractor returning `Fact`s, and add it to `extract/run.EXTRACTORS`.
- **Add a rule.**
  ```python
  @rule("XYZ-01", "Pack", "Title", logic="plain-language logic", clause="… or None")
  def my_rule(ctx):
      for f in ctx.all("fact_kind"): ...
      ctx.ok("XYZ-01", "what was verified")          # when consistent
      return [finding(...evidence=[ev(...), ev(...)])]
  ```
- **Add a seeded test.** Append to `MUTATIONS` in `eval/mutate.py`.
- **Add a circular.** Upload it (or put it in `data/Circulars/`) to see it in the coverage matrix; `out/register_drafts.yaml` has a stub. Write its entries in the register and reference them from a rule ([REQUIREMENTS.md](REQUIREMENTS.md) §8).
