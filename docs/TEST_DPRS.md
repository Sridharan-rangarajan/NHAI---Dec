# Unseen-DPR test: four other projects

**Question:** does DPR Sentinel work on DPRs it was not built on, by other consultants, in other layouts?

**Test set:** four NHIDCL projects by three consultants, 2016–2023, downloaded as published
([Test_DPRs/README.md](../Test_DPRs/README.md)). Only main reports and technical schedules are public. Drawings,
estimate workbooks and curve reports are not, so the rules that compare structures against drawings and the
estimate cannot run on this set. The test therefore covers the schedules, the pavement design and the contract
text, and it checks that the engine degrades honestly when inputs are missing.

**Method:** `python eval/test_dprs.py`. Schedule bundles are split into Schedule A/B/C/D by the content router
(page headings, no file names). The main report is used as the DPR and also as the pavement and traffic report,
because in these DPRs those are chapters. Any document not supplied is absent (`DPR_MANIFEST`), never borrowed from
the sample. No model is used. Every finding below was checked by hand against the source page.

## 1. First run: the engine unchanged

| Project | Exit | Facts | Findings | What happened |
|---|---|---|---|---|
| T1 Bilasipura–Chapar PKG-1 | OK | 515 | 1 (input-missing advisory) | 9 "passed" checks, 5 of them **vacuous** ("all 0 curves comply", "0 abstract items") |
| T2 Badarpur–Churaibari Pkg-VI | OK | 99 | 6 | 1 true (STD-03). **3 false** (STR-05: reader errors). 2 input-missing advisories |
| T3 Senapati–Imphal Pkg 4-5 | **FAILED** | 2,928 | 1 | 2 rules crashed on a missing Schedule A/B |
| T4 Dimapur Bypass | **FAILED** | 45 | 1 | same crash |

So the first run on unseen DPRs had three kinds of failure: crashes when a schedule is missing, passes over nothing
(false assurance), and structure-reader errors. All three were invisible on the sample DPR, where every input is
present.

## 2. Engine defects found by the test and fixed (general fixes, no per-project code)

| Defect | Fix |
|---|---|
| CMP-01/CMP-02 crashed when Schedule A/B is not supplied | They now record "not evaluated: not supplied" |
| **Vacuous passes**: a check over zero items was reported as passed | `Context.ok` turns a pass over 0 items into a coverage gap ("nothing to check"). STR-08 is skipped without Plan & Profile. The structure-register statement needs at least two sources. CMP-01 needs the appendix to be found |
| Summary count "VUP (Single Span) 2 / VUP (Multi Span) 0" read as VUP = 0 | Rows of one type in a summary table add up |
| Summary count "38+20" (existing + newly added) not read; a bare "Box 0" row read as box culverts | "a+b" counts are summed; an ambiguous bare "Box" row is ignored |
| Minor-bridge tables missed (1 read of 24) | A "Total length" column written as span arrangements ("1 x 25.0") is read as spans. In one cell a function ("Box **MIB**") beats a construction form ("**Box**"). A word broken across a cell line ("Gas pipe- line") is joined, so it is no longer read as a pipe culvert |
| Sample project name hard-coded in one finding text and in the report header | Removed (`DPR_PROJECT`) |
| Scanned pages and text converted to outlines have no text layer | Optional OCR step (`DPR_OCR=1`, Tesseract): invisible text over the original page, cached by file hash |

## 3. New format-independent checks prompted by the test

Reading these DPRs by hand showed real problems that no existing rule could see, because the existing pavement
rules read the sample consultant's report format. Five checks were added. Each reads statements in any layout:

| Rule | Check |
|---|---|
| PAV-09 | A stated allowable subgrade strain must correspond to a stated design traffic (IRC:37 rutting model, 90%/80% reliability, within 3%) |
| PAV-10 | In any computed-vs-adopted design-traffic table, adopted ≥ computed |
| STD-04 | (a) Schedule D designating two editions of one code; (b) a design that follows an edition superseded at least a year before the document's date (edition years from the register; secondary, so shown as potential with reduced confidence) |
| CMP-04 | Template placeholders ("[Note: Specify …]", "[***]") and instructions to the DPR consultant left in the schedules |
| DUP-05 | One chainage range listed twice in one Schedule B table |

On the sample DPR the new checks give 3 passes (PAV-09: both stated strains, 339.90 µε for 75 msa and 454.95 µε for
20 msa, reproduce; STD-04; DUP-05: 681 range rows, no repeat) and one Advisory (CMP-04: Schedule B §7.3.5 still reads
"The specific locations are to be mentioned by DPR Consultant"). Nothing else on the sample changed. The seeded-defect
test was re-run (§6).

## 4. Final run: findings, each checked against the source

Page numbers are those of the published file (a split schedule's page + its offset in the bundle).

### T1 Bilasipura–Chapar PKG-1 (4-lane, Final DPR Dec 2023)

Severity note (fourth audit): severity now states the consequence only. A design that follows a superseded edition would have to be redone, so STD-04(b) is Major; its edition years come from a secondary source, so the finding is *potential* with confidence 0.45 and labelled "secondary". Before this change the source quality capped it at Minor. The findings themselves are unchanged.

| Rule | Severity | Finding | Verified |
|---|---|---|---|
| STD-04 | Minor | Schedule D (Schedules.pdf p.56) designates "IRC: SP: 84-2014 and IRC: SP: 84-2019" together as the Manual | **True**: both editions, no statement of which governs |
| STD-04 | Major, potential (secondary source, confidence 0.45) | Main Report p.463: "designed based on IRC: SP: 84-2014 & 2019" | **True** (as a statement; the DPR is dated 2023) |
| CMP-04 | Minor | Schedule D p.56: "[Note: Specify the relevant Manual, Specifications and Standards]"; Schedule D's deviations section is an empty template | **True** |
| CMP-04 | Minor | Schedule B p.42/45: "[Specify modifications, if any, required in the road level, etc.]", "[specify]", "[Specify additional new bridges if required. And attach GAD]" | **True** |
| CMP-04 | Minor | Schedule A p.21: "[***]" ×2 | **True** |
| CMP-03 | Advisory | Drawings, TCS, curve report, estimate not supplied | True (not public) |

Not reported, but seen while verifying: Schedule A says "Site of the [Two-Lane] Project Highway" for a 4-lane project.
STD-01 compares only the manual designation, not this sentence.

### T2 Badarpur–Churaibari Pkg-VI (4-lane, RFP Nov 2023)

| Rule | Severity | Finding | Verified |
|---|---|---|---|
| PAV-09 | Major | Main Report p.126 states an allowable subgrade strain of **319 µε**. IRC:37's rutting model gives that for ≈100 msa; the design is for **70 msa** (allowable 345 µε, which the report's own Table 8-12 on p.128 prints as 345.1) | **True**: worked by hand. 319 µε is carried over from a ~100 msa design |
| STR-05 | Minor | Summary (Schedules.pdf p.49) declares box culverts "38+20 (20 newly added)" = 58; 38 itemised in §7.2.4–7.2.5 | **True**: the 20 "newly added" are not itemised as box culverts (the additional-culverts table has 12 rows of both types) |
| STR-05 | Minor | Pipe culverts declared "10+20" = 30; 21 itemised | **True** in substance (same cause); recount the exact itemised number |
| STD-03 | Minor | Schedule B p.28: "paved shoulders of 1.5m width … (Clause No. 2.6 IRC: SP:84-2019)"; that clause gives 2.5 m | **True** (the same template sentence as the sample DPR) |
| STD-04 | Major, potential (secondary source, confidence 0.45) | Main Report p.64: "shoulder proposed as per IRC SP 84-2014" | **True** |
| DUP-05 | Minor, potential ×4 | Schedule B p.47 (§7.3.3, railings replaced by crash barriers): rows 8–11 repeat the chainage ranges of rows 1–4 (90.529–90.541 etc.), two with different lengths (24 vs 12, 12 vs 50) | **True**: duplicated rows |
| CMP-02 | Advisory | Bridge GADs "attached in the drawings folder" not supplied | True for this test set (not public) |
| CMP-04 | Advisory | Schedule B p.47/49/66: "are to be mentioned by DPR Consultant", "DPR Consultant to provide detailed drawings of FoB", "DPR consultant to specify details of equipment's" | **True** |
| CMP-03 | Advisory | inputs not supplied | True |

Passed with figures: minor bridges declared 24 = itemised 24; VUP 2 = 2; LVUP 4 = 4; major bridges 0 = 0; 6 junctions
coincide with a grade-separated structure; 6 underpasses meet the contract clearance table and SP:84 2.10.2.

### T3 Senapati–Imphal Pkg 4-5 (Draft DPR Jan 2020, main report only)

| Rule | Severity | Finding | Verified |
|---|---|---|---|
| PAV-10 | Major | Table 6.18 (p.150): Kangpokpi–Imphal design traffic **31.6 msa**, adopted **30 msa** | **True**: under-design by 5% |
| STD-04 | Major, potential (secondary source, confidence 0.45) | "The new flexible pavement design as per IRC: 37-2012" (p.63; also p.64, p.108) in a 2020 DPR; IRC:37-2018 was in force | **True** |
| STD-04 | Major, potential (secondary source, confidence 0.45) | Horizontal curves "as per IRC-SP: 73-2007" (p.126) | **True** |
| STD-04 | Major, potential (secondary source, confidence 0.45) | Service-road traffic, bus bays, truck lay-byes, median drains "as per … IRC:SP:84-2014" (p.151–153) | **True** |
| CMP-03 | Advisory | inputs not supplied | True |

### T4 Dimapur Bypass (Revised Final DPR Dec 2016, main report only)

Only the input-missing advisory, plus one pass (STD-04: IRC:37-2012 was current in 2016). The report's text layer is
the consultant's own poor OCR ("Davement thickness desian chart", "7.34 msa, i.e. design vol 6.94 msa"), so no
pavement statement parses. This is the honest limit of a text-only reading.

### Summary

| | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| Findings (excl. input-missing advisory) | 5 | 11 | 4 | 0 |
| Checked true | 5 | 11 | 4 | – |
| False | 0 | 0 | 0 | – |
| Passed checks with figures | 3 | 8 | 0 | 1 |
| Not evaluated (input not supplied / nothing to check) | 34 | 31 | 37 | 38 |

All 20 findings on the four DPRs are true. The first run's 3 false findings were reader errors, fixed by general
rules (§2).

## 5. Stress cases

- **X_Dergaon_partial** (Schedule B and a 10-page summary only): CMP-04 finds "[specify]" left in Schedule B
  (p.11). 28 structures read, no repeats, 26 range rows, no repeated range.
- **X_Chapar_Tulungia_PKG2_scanned**: Schedules A–D are text converted to vector outlines, with no text layer
  (1,700+ drawing paths a page, no image). Without OCR nothing is read, and the run says so (coverage gaps). With
  `DPR_OCR=1` (Tesseract, about 1 s a page, cached), the content router finds Schedule A (p.3–25) and Schedule B
  (p.26–81), and CMP-04 finds the same placeholders as T1, by the same consultant: "[***]", "[Specify additional new
  bridges if required. And attach GAD]", "[Note: Specify the relevant Manual …]". Structure tables read from OCR of
  outlined text are not reliable (merged cells), and none are extracted. That is the honest limit: OCR makes such
  pages searchable, not tabular.

## 6. Honest reading of these results

- The fixes in §2 and the checks in §3 were made **after** seeing these documents, so the final run is not blind.
  What supports generality: every fix is a general rule (no project names, page numbers or file names), and the
  sample DPR's results are unchanged apart from the corrected circular (STD-02) and one new Advisory. The seeded
  defects (22 now) are still all found (`python eval/mutate.py`).
- **Coverage on this set is narrow** because drawings, estimates and curve reports are not public. About 31–38 of
  the 56 checks could not run on each project, and the engine says so for each one rather than passing it.
- Some itemised counts are the reader's (T2's 38 box / 21 pipe culverts). The officer should recount before
  relying on the exact number.
