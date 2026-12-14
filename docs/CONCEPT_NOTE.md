# Concept Note — DPR Sentinel

**NHAI Innovation Hackathon 8.0 · AI-enabled tool for automated review and validation of DPRs**

## 1. The problem

A National Highway DPR is not one document. It is a set of a dozen or more documents written by different teams at different times:
- Technical Schedules A–D;
- the Typical Cross Section schedule and drawings;
- around 80 Plan & Profile sheets;
- curve reports;
- a cost estimate with tens of thousands of formulas;
- the main, pavement and traffic reports.

The defects that cause trouble later are rarely inside one document. They are **between** documents:
- a bridge that is 2×35 m in Schedule B is costed as 2×20 m;
- a culvert moves 20 m between the schedule and the drawing;
- a report quotes chainages from a different project.

Officers find these by manual cross-referencing under time pressure. Coverage depends on which pages they happen to compare.

## 2. What we built

DPR Sentinel is a **local, rule-based review assistant**. It turns every document in the submission into **facts with provenance**: each value keeps its document, page, bounding box or sheet!cell, raw text, extraction method and confidence. It then runs **declared validation rules** across those facts.

The output is an observation register. Every observation:
- cites both sides of the comparison, with a highlighted crop of the drawing or schedule and the spreadsheet cells;
- is graded by severity (Critical, Major, Minor, Advisory) and classified as a *confirmed discrepancy*, a *potential discrepancy* or *missing information*;
- states the rule logic and, for IRC checks, the formula and clause relied on;
- is sent to the officer as *pending review*. The officer accepts, modifies or rejects it, and the decision is carried into the Excel and PDF exports.

The tool **assists**; it does not decide. It makes no unsupported assertion: a check that cannot be evaluated reliably is listed as *not evaluated*, with the reason, rather than guessed.

## 3. Why it is different

| Typical approach | DPR Sentinel |
|---|---|
| Chat with the PDF / RAG summary | Deterministic rules over typed facts; every finding is reproducible |
| "Possible issue on page 40" | Both values, both sources, highlighted images, rule logic |
| One chainage number | Existing and design chainage kept separate. The mapping between them is *derived from the drawings themselves* (74 control points, piecewise-linear) and never assumed constant |
| Flags every #REF! | Traces each spreadsheet error through an 84k-formula dependency graph. **0 of 1,321 errors reach the Total Project Cost** through the workbook's own formulas (internal trace complete; if it were not, the tool would say 'undetermined' rather than 'safe'). The 28 precedent formulas that link to workbooks not supplied are reported, and the total is never claimed as fully verified |
| Shows only problems | Also shows the 53 checks that **passed**, and states any check it could not evaluate. Officers see what was verified, not just what failed |
| Extractors tuned to one consultant's layout | A **semantic layer** reads any consultant's tables: a lexicon (data) proposes what each column means and the cell values must confirm it. An optional model only labels leftover columns, and its label must pass the same value check. **AI locates; code measures; evidence decides.** On headers it has never seen (193 real columns, paraphrased), values alone recover 122; with a free cloud model 180, with 1 wrong label |
| Code limits applied blindly | A **requirements register** with precedence: code < circular listed in Schedule D < declared contract deviation. Each entry carries its verification status, which caps the severity it can support. Reduced design-speed stretches in Schedule D are read and applied per chainage |
| Accuracy claimed | Detection **tested**: synthetic defects are planted into copies of the real documents and must be found; benign changes must produce nothing. These synthetic results are not a real-world precision figure; real findings are verified separately |

## 4. Results on the sample DPR (NH-753B)

- **105 observations** from 56 rules: 2 Critical, 33 Major, 47 Minor and 23 Advisory. Execution OK: all extractors and rules ran. Validation coverage is reported as partial, with its gaps listed: one check partially not evaluable, one not evaluable on this DPR (TCS-06: its drawing numbers carry no chainage), and 28 external-workbook links among the cost total's precedents.
- **Structure matching.** All 179 Schedule B structures were matched to the Plan & Profile, and all 179 to the estimate. This covers culverts, bridges, underpasses and flyovers, using globally optimal one-to-one matching.
- **Discrepancies found**:
  - span mismatches between Schedule B and the estimate at six bridges and culverts;
  - chainage shifts of 15–40 m;
  - an estimate culvert that appears in neither the schedule nor the drawings;
  - side-friction demand above IRC limits on two curves;
  - a Pavement Design Report referencing Ch. 180–265 km (outside the 116–173 km project);
  - an empty Appendix A-IV;
  - a declared bridge count that does not match the itemised list;
  - inconsistent length statements;
  - a two-lane manual designated for a four-lane project, and a shoulder width attributed to a code clause that requires more;
  - service-road bituminous layers below circular 254799's minimum;
  - a circular listed twice and a bitumen circular listed alongside its later revision.
- **Code compliance with precedence.** Cross-section, clearances, curve radius and the IRC:37 pavement design are checked against a requirements register (value, clause, verification status). A circular listed in Schedule D overrides the code; a declared contract deviation relaxes the manual but not a circular. The pavement design is re-computed from its own printed inputs and passes.
- **Structure register.** One record per physical structure (184) across Schedule B, drawings and estimate, with every disagreement listed.
- **Seeded-error test (synthetic).** 22 realistic errors were planted across schedules, the TCS schedule, the pavement report, the curve report, the road furniture drawings and the cost estimate. **All 22 were detected, and all 38 new findings were attributable to a planted error**; 6 benign changes produced no finding.
- **Unseen DPRs (other projects).** The engine was run on the public main reports and schedules of four other NHIDCL projects by three consultants (2016–2023). The first run exposed engine defects that the sample could not: crashes when a schedule is missing, checks "passed" over zero items, and reader errors. All were fixed by general rules. The final run gives **20 findings, each checked true against the source page**: an allowable subgrade strain carried over from a ~100 msa design into a 70 msa one; adopted design traffic (30 msa) below the computed 31.6 msa; four duplicated Schedule B rows; 20 "newly added" culverts declared but never itemised; template placeholders ("[Note: Specify the relevant Manual …]") left in the contract; two editions of IRC:SP:84 designated together; designs to superseded code editions ([TEST_DPRS.md](TEST_DPRS.md)). Drawings and estimates of those projects are not public, so about 31–38 of 56 checks could not run there; the engine says so instead of passing them.
- **Source reading corrects the register.** The two circulars were read from their official texts. A summary had quoted IRC:73-2023's shoulder widths for circular 186381; the circular itself requires 1.5 m + 1.0 m. The verification cap had held the wrong value to "Minor, potential", and reading the source removed two false findings.
- **Real findings (separate).** Every finding was checked against its cited pages and cells: **103 of 105 confirmed**, including all Criticals and Majors, and 2 inconclusive. The pass first found 5 false positives in one rule: a drawing-table reading error and a Schedule B row type the rule ignored. Both were fixed at the root, which also surfaced two true findings on an existing bridge. The checks were done by the developer with AI assistance, so they are not independent; officer decisions in the console provide the independent measure.

**What this saves.** On the sample, the cross-checks behind the register compare 179 structures across three documents (537 records), 126 TCS segments, 100 horizontal and 130 vertical curves (against 98 drawing labels and the KMZ alignment), 23 Schedule C facility locations against 58 road furniture sheets, and trace 1,321 spreadsheet errors through 84k formulas. That takes the tool about 2 minutes. The officer's time goes to judging 105 evidence-linked observations, each with both sources on screen, instead of finding them.

**Technology stack.** Python 3 (standard library plus PyMuPDF for PDF text, page crops and rendering, openpyxl for the Excel estimate and curve reports, RapidFuzz for wording tolerance, Tesseract OCR for scanned pages and circulars, PyYAML for the requirements register and lexicon); a browser console in plain JavaScript and CSS served by a small Python HTTP server (no framework, no build step); Excel and PDF exports. Optional AI: NVIDIA NIM (Nemotron 3 Ultra) or a local Ollama model, used only to label table columns.

## 5. Feasibility

- It runs on a standard laptop with open-source Python (PyMuPDF, openpyxl) and a browser console with no framework or build step. There is no GPU and no licence cost; no cloud service is needed (the optional AI table reading uses NVIDIA NIM with a free key).
- It runs fully locally by default, so confidential DPRs never leave NHAI infrastructure (cloud models are opt-in only).
- A cold run over the full 12-document submission takes **about 2 minutes**. Re-runs use cached extraction and finish in seconds.
- The rules are plain Python functions with stated logic. Each new check is typically 30–80 lines and is reviewable by an engineer.

## 6. Scalability and roadmap

1. **More DPRs.**
   - Document families are registered in a single config.
   - Extractors work off table structure and labels, not page numbers.
   - Schedule B is read by the layout-independent semantic layer; new vocabulary is a data edit (`lexicon.yaml`), not code. On 8 other projects' schedules it reads about twice as many structures as the fitted extractor, with far fewer false readings in audited samples.
   - The Plan & Profile, curve-report and estimate readers are still fitted to the sample consultant's layout; extending the semantic layer to them is the next step.
2. **More checks** as the inputs become reliable:
   - TCS widths vs Schedule D;
   - estimate quantities of linear items (crash barrier, drains, service roads) vs the cross-section schedule;
   - signs, markings and lighting on the road furniture drawings vs Schedule C (bus shelters, bus bays and truck lay-byes are checked now);
   - vertical/horizontal curve coordination.
3. **NHAI clause library.** IRC/MoRTH clause numbers and limits are maintained as a curated, versioned table, confirmed by NHAI's technical wing.
4. **Optional model assistance (built, off by default).** A model may label a table column or a document segment, under a closed schema, and the label is used only when the source values confirm it. It never supplies a value in a finding. It runs locally (Ollama) or, only if NHAI authorises it, on a cloud model.
5. **Integration.**
   - JSON outputs plug into NHAI's DPR workflow systems.
   - Officer decisions become labelled data for measuring precision per rule over time.

## 7. Deliverables

The deliverables are:
- a working prototype: a browser console (upload a DPR or open a sample, run the checks, review the evidence, export) plus a command-line engine;
- source code;
- sample outputs: an Excel observation register and a PDF report with evidence images;
- technical documentation: architecture, validation logic, accuracy assessment and limitations;
- this concept note.
