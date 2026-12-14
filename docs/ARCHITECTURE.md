# DPR Sentinel — Architecture (v3, as built)

Principle: **extract → normalise → rule-check → cite → officer review.** Deterministic and local by default (an optional model only labels table columns, and its labels must pass a value check; cloud providers are opt-in).
The full validation logic, accuracy assessment and limitations are in [TECHNICAL.md](TECHNICAL.md).

## 1. Inputs (`data/raw/`, registered in `dprcheck/config.py`)

| ID | Source | Format | Chainage system | Used by |
|---|---|---|---|---|
| SCH_A | Schedule A – Site of the Project | Text PDF | existing | STR-03/04/05/06, PRJ-01, CMP-01 |
| SCH_B | Schedule B – Development of the Project Highway | Text PDF | design | STR-01/02/05/06/07, CMP-02 |
| SCH_C | Schedule C – Project Facilities | Text PDF | design | FAC-01/02/03, project lengths / limits |
| SCH_D | Schedule D – Specifications and Standards | Text PDF | design | STD-01..04, IRC-05/06, DUP-03, project limits |
| TCS_SCH, TCS_DWG | TCS schedule (126 segments) and drawings | Text / vector PDF | design | TCS-01..04 |
| PP | Plan & Profile, 83 rotated sheets, 373 MB | Vector PDF | both (structure tables) | STR-01/03/04/08, ALN-01, IRC-02/03, ChainageMap |
| RF | Road Furniture drawings, 58 rotated sheets | Vector PDF | design | FAC-01/02 |
| CURVE | Curve Reports (HCR, VCR) | XLSX | design | ALN-01/02, IRC-01..06, FAC-03 |
| KMZ | Alignment KMZ (R11), Google Earth export of the design drawing | KML in ZIP | design (WGS84 → UTM 43N) | ALN-02 |
| COST | Cost Estimate R4, 74 sheets, ~84.3k formulas | XLSX | design (metres) | STR-02, TCS-05, EST-01..04 |
| DPR, PAV, TRAFFIC | Main, Pavement Design, Traffic Survey reports | Text PDF | mixed | PRJ-01/02 |

The PATSC presentation is not used by any rule.

## 2. Pipeline

1. **Ingest** (`ingest/pdf.py`).
   - PyMuPDF `find_tables()` rows with their bboxes, plus text blocks, lines and words with their coordinates.
   - Section headings and caption text are carried across pages, so a table is classified by what it *is*, not by where it is.
   - Rotated drawing sheets are handled in un-rotated coordinate space.
2. **Extract** (`extract/*`). There are 30 extractors, and each emits `Fact {raw, norm, source, method, confidence}`. Results are cached as JSON, keyed on a SHA-256 of the file's content plus the cache version.
   - Schedule B is read by the layout-independent semantic layer (`semantic/`, see [SEMANTIC.md](SEMANTIC.md)) by default; `--reader fitted` selects the original reader. The rules are the same either way.
3. **Normalise.**
   - Chainage: raw form plus metres plus system. The `ChainageMap` between existing and design chainage is derived from the drawings' paired structure rows: 85 read, 74 used after merging agreeing duplicates, no constant offset, and gaps over 3 km are unmapped.
   - Structure types: 13 canonical categories in 6 families.
   - Span arrangements: n×L signatures.
4. **Derived models.** `FormulaGraph`, a cell-level precedent/dependent graph over all formulas with range expansion, used for error-impact tracing to the Total Project Cost.
5. **Rules** (`rules/*`). There are 56 rules in 11 packs; the code-compliance packs read their values from the requirements register (`requirements/register.yaml`, see REQUIREMENTS.md). Each declares its id, pack, title, plain-language logic and clause. It returns findings and records `ok` (verified consistent) or `skip` (not evaluable, with the reason). Every rule runs in isolation, so one failure cannot stop the others.
6. **Engine** (`engine.py`). Runs the extractors, then the rules. It removes duplicate findings, sorts them by severity, class and chainage, and writes:
   - `findings.json`;
   - `summary.json`: counts, passes, skips, match coverage, error impact and the chainage map;
   - `facts.json`.
7. **Present.**
   - The web console (`web/server.py` with `web/static/`) takes uploads or a sample DPR, runs the engine in a subprocess, and shows the evidence crops and Excel snippets (`evidence.py`) and records officer decisions in `reviews.json`.
   - The Excel register and PDF report are produced by `report.py`.
8. **Evaluate** (`eval/mutate.py`). Plants errors into document copies via `DPR_OVERLAY`, re-runs the pipeline, and scores synthetic detection and false alarms.

## 3. Decisions taken from the independent audit

| Audit point | Decision |
|---|---|
| Keep raw and normalised values, provenance and confidence on every fact | Adopted (`models.Fact`) |
| Do not assume a constant chainage offset | Adopted. The mapping comes only from document-established pairs; otherwise *unmapped* |
| Cite both sides of every comparison | Adopted. `Evidence.role` A/B on every comparison finding |
| Classify findings as confirmed, potential or missing | Adopted |
| The LLM must not invent findings or code requirements | Adopted, more strictly: no model produces a finding; a model (NIM by default when a key is set, none without one) may only label table columns, and only when the values confirm the label |
| Process locally unless authorised | Adopted: local by default; cloud models opt-in |
| Vertical slice first; few validated checks over broad coverage | Adopted. IRC checks run only where the formula and all inputs are established |
| Grade estimate errors by downstream impact | Adopted (EST-01 via `FormulaGraph`) |
| "P&P, Curve Reports, KMZ and Road Furniture are missing" | Rejected: the files are present in the fifth zip. P&P and Curve Reports are used; Road Furniture and KMZ are registered but not yet used by a rule |
| SQLite store, OCR fallback | SQLite deferred: JSON outputs are sufficient at this scale. OCR added as an option (`DPR_OCR=1`, Tesseract) for scanned DPRs met in the unseen-DPR test; the sample needs none |

## 3a. Corrections from the second (code) audit

All 18 points were checked against the code and accepted. Each now has a regression test in `tests/`.

| Point | Change |
|---|---|
| Greedy matching | Hungarian assignment per family. Ambiguous pairs are flagged and downgraded |
| STR-02 filtered families | All families are compared. The estimate's Grade Separator sheet is now read, adding 35 VUP/LVUP/PUP/flyover/FOB items that had never been checked. Absent families are reported; count-only families are reconciled by count |
| FormulaGraph coverage | Array formulas (314 had been ignored), defined names, formula cells with empty cached values, and cells under merged ranges are now traced. Unresolved and external references are recorded, and the trace fails closed (an error is reported as "undetermined", never as safe) |
| EST-01 aggregation | Errors that reach the total are excluded from "none reach" aggregates. Errors are never capped and dropped |
| ChainageMap | Duplicates are merged or recorded as conflicts. A longest-increasing subset is kept with rejections recorded, and discontinuities are never interpolated |
| CMP-01 / TCS-01 / TCS-03 | Empty map, empty schedule and missing-length cases are handled explicitly |
| EST-02 | The other-scope claim rests on the sheet's own content, never on its name or a hard-coded description |
| Search coverage | Absence findings state what was searched |
| Run completeness | Failed rules or extractors mark execution FAILED in every output, with exit code 2 (refined in 3b into execution vs coverage) |
| Evaluation | One-to-one attribution, negative controls, and real-world labels reported separately (developer labels marked not independent) |
| Console | No preselected decision; document strings are escaped |
| Error count | 1,321, verified against the workbook XML. The earlier 1,303 had missed 18 cells under merged ranges |
| Reproducibility | `docs/RESULTS.md` is generated from the outputs, and a test fails if it or the quoted figures go stale |

## 3b. Corrections from the third audit

All five points were confirmed in the code and corrected without changing the architecture. Each has regression tests.

| Point | Change |
|---|---|
| External dependencies | `trace_status` reports `internal_complete` and `dependencies_complete` separately. External links among the total's precedents raise a Major finding ("cannot be fully verified"); the total is never described as fully verified |
| Cache fingerprint | SHA-256 of file content replaces size + mtime (seconds); the in-run memo is cleared at the start of every run |
| STR-02 empty / partial extraction | A failed or missing extractor skips the check. Each family is compared only if its estimate source sheet is confirmed; families whose sheet is absent are a recorded coverage gap, never "not costed". STR-01 skips a zero-structure drawing extraction as "drawing coverage not verified" (final audit) |
| Run status | `execution_ok` and `coverage_complete` are separate; missing inputs, skipped checks and external dependencies are coverage gaps. Shown in the console, exports and RESULTS.md |
| Evaluation wording | Seeded-defect results are labelled synthetic; developer labels are preliminary verification with no precision figure |

## 3c. Changes from the fourth audit

| Point | Decision |
|---|---|
| Severity mixed consequence with source quality | Separated. Severity is the consequence; verification status sets confidence (×1.0 / 0.6 / 0.4), classification and a *Requirement verified as* label |
| Circular applicability | Each circular source records `effect` (amends / supplements / replaces), its applicability clause and condition, and `superseded_by`. A superseded circular is not applied. Conditions the DPR cannot settle (bid date) are reported as unresolved, not guessed |
| Coverage statuses | Circular coverage matrix (Fully / Partially covered, Coverage gap, Not cited, Superseded, Deletion applied, Recognised only, Not recognised; scanned circulars read by OCR) in the Excel, the PDF and the app |
| Upload a circular | Recognised (number, issuer, date, subject, paragraphs with page), hashed, matched to Schedule D and the register; draft stubs written, never activated. No automatic rule generation: a person writes the register entry |
| Applicability vs incorporation (fifth audit) | Citation, recognition, applicability and evaluation are separate columns. A circular governs a check only when the contract itself lists it; its own condition (bid date) is shown as *not established*, and every finding based on it says so |
| Evaluation from one run (fifth audit) | The engine stamps each run with a findings hash; the mutation, real-findings and reader-comparison reports record the hash they evaluated, and `eval/results.py` refuses to generate RESULTS.md from mismatched reports. The default (semantic) reader now writes the main outputs |
| Alignment tests (fifth audit) | `tests/test_alignment.py`: each ALN-01 parameter, printed-precision tolerance, ALN-02 at ±0.5 m, beyond-radius points, zone handling, and the KMZ index against a brute-force search on long, diagonal and competing segments |

## 4. LLM policy (built as `dprcheck/semantic/`, off by default; see SEMANTIC.md)

If NHAI authorises it:
- the LLM extracts only from narrative text, into a schema;
- every value must carry a verbatim quote that is verified on the cited page, or it is rejected;
- it may phrase a finding's text from the structured record, but it never creates findings, values or code requirements.
