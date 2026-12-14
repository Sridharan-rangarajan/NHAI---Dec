# DPR Sentinel — evidence-linked DPR review assistant

> **Get the app:** the complete source code, tests and sample outputs are in [`DPRSentinel.zip`](DPRSentinel.zip) (the file submitted to NHAI Innovation Hackathon 8.0). Unzip it and follow **Run** below; paths such as `dprcheck/` and `web/` refer to folders inside the zip. Documentation is in [`docs/`](docs/).


NHAI Innovation Hackathon 8.0. Problem statement: *AI-enabled tool for automated review and validation of DPRs.*

DPR Sentinel reads a DPR submission the way an appraising officer does. It reads the technical schedules, drawings, curve reports, cost estimate and reports. It cross-checks them against each other and against IRC geometric limits, and produces a register of observations.

Each observation:
- cites **both sides** of the discrepancy (document, page or sheet!cell, value, and a highlighted image of the source region);
- carries a **severity** (Critical, Major, Minor or Advisory), a **classification** (confirmed discrepancy, potential discrepancy or missing information) and a **confidence**;
- is marked *Machine-generated – pending officer review*. The officer accepts, modifies or rejects each one in the console.

Severity states the consequence; confidence and classification state how sure the tool is, including whether the requirement was read from the code itself. A **circular coverage matrix** lists every circular the contract cites and whether it is actually checked; one without a register entry is reported as a coverage gap, never as passed. A later circular that replaces or deletes part of an earlier one is applied: NHAI Policy Circular 17.5.89/2024 deletes para 10.6.2 of 17.5.82, so any check resting on that clause is withdrawn. Uploading a circular, scanned ones included (local OCR), gets it recognised and matched, but a person writes the rule ([docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) §8).

It is not a document chatbot. Every finding comes from a declared, deterministic rule over extracted facts. Processing is **local by default**: no document content leaves the machine unless a cloud model is explicitly enabled.

## Other consultants' layouts (semantic layer)

`dprcheck/semantic/` reads structure tables without knowing the consultant's layout: a lexicon (data, not code) proposes what each column means, the cell values must confirm it, and a model (by default NVIDIA NIM, Nemotron 3 Ultra, when `NVIDIA_API_KEY` is set; otherwise none, or local Ollama / OpenRouter / Google AI Studio) only labels columns that are left over - its label must also pass the value check. AI locates; code measures; evidence decides. On 8 public NHAI/NHIDCL schedules from other projects it finds about twice as many structures as the original extractor, with far fewer false readings (audited samples in [docs/RESULTS.md](docs/RESULTS.md)). It is the engine's default Schedule B reader: on the sample DPR it reproduces all 105 findings and the seeded-defect results of the original reader, and also reads the underpass clearances the original reader missed (so STR-09 runs). A wording stress test (unseen header paraphrases on 193 real columns) measures what survives without a model (122/193) and with one (NIM 184/193 with 1 wrong, Gemini 180, local Ollama 147). Principles and limits: [docs/SEMANTIC.md](docs/SEMANTIC.md).

## Results on the sample DPR (NH-753B, GJ/MH Border – Netrang, 56.23 km)

| | |
|---|---|
| Documents processed | 14 (4 schedules, TCS schedule and drawings, 83-sheet Plan & Profile, 58-sheet road furniture drawings, curve reports, alignment KMZ, 74-sheet cost estimate with 84k formulas, 3 reports) |
| Facts extracted, each with its source location | 4,461 |
| Rules | 56 in 11 packs, including code compliance against a requirements register of 41 IRC / circular entries ([docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)). **Execution: OK** (every extractor and rule ran). **Validation coverage: PARTIAL**, stated with its 3 gaps: one check partially not evaluated, one not evaluable on this DPR (TCS-06: its drawing numbers carry no chainage), and the cost total depends on 28 formulas linked to workbooks not in the submission. 53 checks verified consistent and shown as passed |
| Observations | **105**: 2 Critical, 33 Major, 47 Minor, 23 Advisory |
| Unseen DPRs | 4 other NHIDCL projects (3 consultants, 2016–2023), public main reports and schedules only: **20 findings, all checked true against the source**, e.g. an allowable subgrade strain carried over from a ~100 msa design into a 70 msa one, adopted design traffic below computed, duplicated Schedule B rows, unfilled template placeholders. The first run exposed engine defects (crashes on missing schedules, passes over nothing, reader errors); all were fixed by general rules ([docs/TEST_DPRS.md](docs/TEST_DPRS.md)) |
| Structure register | 184 physical structures, one record each across Schedule B, drawings and estimate: 179 in all three, 24 with a disagreement |
| Structure matching | Schedule B ↔ P&P 179/179, Schedule B ↔ Estimate 179/179 (culverts, bridges, underpasses, flyovers), Schedule A ↔ P&P existing 74/114 |
| Synthetic test (seeded defects) | On defects planted into copies of the real documents: 22 of 22 detected, 38 of 38 new findings attributable to a planted defect, and 6 of 6 negative controls produced no finding. This measures detection of known injected defects, not real-world precision or recall |
| Real findings (verification, not independent) | **103 of 105 findings checked against the cited pages and cells and confirmed**, including every Critical and Major; 2 inconclusive. The full pass first found 5 false positives (one rule, STR-04), fixed at the root, not suppressed. Checked by the developer with AI assistance, so no precision figure is claimed; officer decisions in the console are the independent measure |

Sample observations:
- **Critical.** The Pavement Design Report places its trial pits on Ch. 180+000–265+500, outside the project stretch.
- **Critical.** The side-friction demand of 0.169 at HIP 138+724.65 (R = 230 m, V = 80 km/h, e = 5%) exceeds 0.15.
- **Contract precedence, per chainage.** Four curves have R = 230 m, below IRC:SP:84's 250 m absolute minimum. All lie in Schedule D's 80 km/h stretches, so three that meet the 80 km/h formula are Minor (confirm the deviation covers them). The fourth stays Major: its drawing shows e = 5%, which needs 252 m.
- **Vertical curves, per chainage.** All 130 vertical curves meet sight distance at their own stated speed, but 10 lie outside Schedule D's 80 km/h stretches and are designed for 80 km/h only; at the highway's 100 km/h, 3 crests do not give even stopping sight distance. Schedule D's declared deviation ("vertical profile designed for at least 80 kmph") covers them but contradicts its own stretch list, so it is raised for the officer to confirm.
- **Schedule C vs drawings vs estimate.** The bus shelter at 127+740 is LHS in Schedule C and RHS on the road furniture drawing; Schedule C states 7 bus bays, the drawings label 6; the estimate costs 27 bus shelters against 21 in Schedule C and on the drawings. The KMZ alignment matches the curve report to 0.1 mm at all 343 element points.
- **Major.** The estimate costs the major bridge at 135+540 as 2×20 m, but Schedule B gives 2×35 m. The same applies to 147+970 (3×25 m vs 3×35.35 m) and to four more structures.
- **Major.** Schedule D designates IRC:SP:73 (the two-lane manual) as "the manual" for a four-lane project; Schedule B attributes its 1.5 m paved shoulder to IRC:SP:84 cl. 2.6, which requires 2.5 m. The shortfall against the manual is a declared deviation (recorded, not reported), and the listed circular 186381 (1.5 m + 1.0 m in open country, read from its official text) is met.
- **Major.** The service road's 50 mm DBM and 30 mm BC are below circular 254799's 60 mm binder and 40 mm wearing course (para 3(B)(ii)(b)); Schedule D lists the circular.
- **Passed, with evidence.** The pavement design re-computes from its own inputs: 67.3 msa over 2028–2047 ≤ 75 msa adopted, and the allowable strains of 160.50 / 339.90 microstrain reproduce from IRC:37 at 90% reliability.
- **Minor.** Of the estimate's 1,321 spreadsheet errors, the internal formula-dependency trace (100,847 precedent cells, no unresolved references within the workbook) shows **none** reach the Total Project Cost through this workbook's own formulas. 28 of the total's precedent formulas link to workbooks not supplied, so the total itself is reported (Major) as not fully verifiable. 1,301 sit in sheets disconnected from the total; 9 unlinked sheets demonstrably hold another project's data (e.g. chainages 2+850–72+000).

## Screenshots

**Review findings**: every finding with its severity, rule, requirement, suggested action and the page crop or spreadsheet cells it relies on; the officer accepts, rejects or asks the consultant.

![Review findings](docs/img/review.png)

**Checks & coverage**: every check, what passed, and what could not be evaluated and why.

![Checks and coverage](docs/img/checks.png)

| Start | Documents read | Export (Excel, PDF, JSON) |
|---|---|---|
| ![Start](docs/img/landing.png) | ![Documents read](docs/img/documents.png) | ![Export](docs/img/export.png) |

## Run

```powershell
pip install -r requirements.txt
python -m dprcheck.engine            # extract + check → out/findings.json, summary.json, facts.json
                                     #   (--reader fitted: original Schedule B reader instead of the semantic one)
python eval/reader_compare.py        # both readers through the full engine → out/eval/reader_compare.json
python -m dprcheck.report            # → out/DPR_review_observations.xlsx, out/DPR_review_report.pdf
python web/server.py                 # officer review console on http://localhost:8600 (upload or sample DPR)
python -m streamlit run app.py       # earlier Streamlit console, kept as a fallback (http://localhost:8501)
python eval/mutate.py                # seeded-error test + negative controls → out/eval/mutation_report.json
python eval/real_findings.py         # real-finding labels / officer decisions → out/eval/real_findings_report.json
python eval/generalise.py            # other-consultant benchmark → out/eval/generalise_report.json
python eval/test_dprs.py             # full engine on the unseen DPRs in Test_DPRs/ → out/eval/test_dprs_report.json
python -m dprcheck.semantic.cli <pdf>  # semantic structure extraction of any schedule PDF
python eval/results.py               # regenerate docs/RESULTS.md from the outputs
python -m unittest discover -s tests # regression tests
```

**Saved reviews (web console).** An uploaded DPR is saved by default: its documents, findings and officer decisions are kept in `%LOCALAPPDATA%\DPR Sentinel\reviews` (set `DPR_SAVED_DIR` to use another folder) and listed under *Saved reviews*, where they can be reopened, renamed, unsaved or deleted. With "Save this review" switched off, the review is kept only until the console next starts. Started from inside a packaged (MSIX) app, such as the Claude desktop app, Windows redirects that folder to the app's own `AppData\Local\Packages\<app>\LocalCache\Local\DPR Sentinel\reviews`, so reviews saved there are not visible to a console started from a normal terminal, and vice versa.

Every number in this README is taken from [docs/RESULTS.md](docs/RESULTS.md), which is generated from the outputs; a regression test fails if it goes stale.

The input files are expected under `data/raw/`, unzipped with their original folder names. Set `DPR_DATA` to point elsewhere. Extraction results are cached per file, keyed on a SHA-256 hash of each file's content, so re-runs take seconds.


### Optional: AI table reading (NVIDIA NIM)

The checks need no model and no key. The sidebar switch **AI table reading** (off by default) lets an AI model label table columns the rules cannot identify; the column's values must still confirm the label, and findings always come from the rules. To use it: get a free API key at https://build.nvidia.com, copy `.env.example` to `.env`, and set `NVIDIA_API_KEY=<your key>`. The model is `nvidia/nemotron-3-ultra-550b-a55b` (184 of 193 columns recovered, 1 wrong, on the wording stress test in [docs/RESULTS.md](docs/RESULTS.md)). First runs are slower (about 30 s per unfamiliar table); answers are cached.

## Repository

```
dprcheck/
  ingest/pdf.py        PDF tables, text blocks and section headings with page + bbox
  ingest/ocr.py        optional OCR text layer for scanned pages (DPR_OCR=1, Tesseract)
  extract/             one extractor per document family → typed Facts with provenance
  chainage.py          chainage parsing, existing/design systems, document-derived mapping
  rules/               11 rule packs: TCS, structures, alignment, IRC, project, estimate, completeness, standards,
                       pavement, duplicates, facilities (general.py holds the format-independent rules of several packs)
  requirements/        register.yaml: IRC / circular entries with clause, value and verification status
  engine.py            runs extractors + rules, writes findings / summary / facts
  evidence.py          highlighted PDF crops and Excel cell snippets
  report.py            Excel register and PDF report
  semantic/            layout-independent reading: router, tables, lexicon.yaml, mapper, LLM providers, grounding
web/                   review console: server.py (standard-library JSON API over the engine) and static/ (ES modules, no build step)
app.py                 earlier Streamlit console (fallback)
eval/                  mutate.py (seeded test), real_findings.py + labels.csv, reader_compare.py,
                       generalise.py (other consultants), test_dprs.py (unseen DPRs), wording_stress.py, results.py
Test_DPRs/README.md    sources of the public test DPRs (the PDFs themselves are not redistributed)
tests/                 regression tests for every corrected issue
docs/                  concept note, technical documentation, architecture
```

Documentation: [Concept note](docs/CONCEPT_NOTE.md) · [Demo script](docs/DEMO.md) · [Technical documentation](docs/TECHNICAL.md) · [Architecture](docs/ARCHITECTURE.md) · [Requirements register](docs/REQUIREMENTS.md) · [Semantic layer](docs/SEMANTIC.md) · [Unseen DPRs](docs/TEST_DPRS.md) · [Results](docs/RESULTS.md)

> The sample DPR data is confidential under the hackathon terms. It is not included in, or redistributed with, this repository.
