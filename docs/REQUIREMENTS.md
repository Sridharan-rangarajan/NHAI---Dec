# Requirements register: code, circulars and the contract

The cross-document rules ask whether the documents in a DPR agree with each other. The rules described here ask a second question: **do the documents meet the codes, circulars and contract that govern the project?** Four packs answer it:
- **Standards:** cross-section, clearances, cited clauses, curve radius.
- **Pavement:** the IRC:37 design re-computed from its own inputs.
- **Duplicates:** repeated items and circulars.
- **Structure register:** one record per physical structure.

Every value these rules test is a **register entry** in `dprcheck/requirements/register.yaml`. The value is data, not code. Each entry names its source and clause, and states how far the value has been verified. The rule only evaluates the entry, and each finding cites it.

## 1. Entry schema

The schema follows RASE (Hjelseth & Nisbet, 2011): **R**equirement, **A**pplies, **S**elect/**E**xceptions.

```yaml
- id: SP84-T2.3-paved-shoulder
  source: IRC:SP:84-2019            # a key of `sources:` (issuer, date, scope, how a contract cites it)
  clause: "2.5, Table 2.3"
  title: Paved shoulder width, open country
  topics: [shoulder]                # used to find a declared deviation in Schedule D
  requirement: {parameter: paved_shoulder_m, op: ">=", value: 2.5, unit: m}
  applies: {lanes: [4], setting: [open]}
  supersedes: []                    # a circular entry lists the code entries it overrides
  verification: {status: source-read}
```

**Severity is the consequence; verification status is how sure we are of the requirement.** The two are kept apart (fourth audit). A rule sets the severity from what the shortfall would mean on site or in cost. The entry's verification status never changes it; it sets the finding's confidence, its classification and the *Requirement verified as* field shown with every finding.

| Status | Meaning | Confidence factor | Classification |
|---|---|---|---|
| engineer-verified | checked by a qualified engineer against the official text | × 1.0 | as proposed |
| source-read | transcribed from the code or circular text itself | × 1.0 | as proposed |
| secondary | taken from summaries of a circular; the official text was not read | × 0.6 | potential at most |
| unverified | placeholder | × 0.4 | potential at most |

So a safety shortfall stays Critical even if its requirement came from a summary, but it is shown as a potential discrepancy with low confidence and the label "secondary source", and the officer sees both facts. Earlier versions capped the severity instead; that hid the consequence behind the source quality.

**Circular sources carry their applicability** (`sources:` in the register):

```yaml
  MoRTH-254799-2025:
    effect: supplements             # amends | supplements | replaces (what it does to the code)
    applicability: {clause: "para 4-5", condition: "bids received after 3 Nov 2025", check: bid_date, after: 2025-11-03}
    superseded_by: []               # later circulars that replace this one
```

`check` says how the circular's own condition is decided: `always`; `dpr_in_progress` (established if the main report is marked draft); `bid_date` (a DPR never states a bid date, so it is **not established**, never guessed).

Four things are kept apart, as separate columns of the coverage matrix: the contract **cites** the circular; its file is **recognised**; its **applicability** is established; its technical requirement is **evaluated**. A circular entry governs a check only when the contract itself lists the circular (`R.governing` requires a Schedule D citation; on the sample all 23 come from Schedule D, and 17.5.82 from Schedule C). That listing incorporates it into the contract even where the circular's own condition is not established, so the matrix shows *incorporated by contract; own condition not established*, and every finding based on it says so in its requirement text. A circular that is only uploaded, or cited outside the contract, with its condition unresolved, is never applied. A circular whose `superseded_by` circular the contract also lists is not applied (`R.superseded`, `R.governing`) and is shown as *Superseded*.

## 2. Precedence: code < circular < contract

Three layers decide what governs.

1. **Code.** The IRC value applies, as in IRC:SP:84 Table 2.3.
2. **Circular.** A MoRTH or NHAI circular overrides a code value where its entry `supersedes` that entry, but **only if Schedule D lists the circular**. The match is made by computer number or subject (`R.governing()`).
3. **Contract deviation.** Schedule D's "deviations from the manual" table permits a shortfall against the manual.
   - A shortfall that a deviation covers is **recorded, not reported**. It appears in the summary, the Excel sheet *Declared deviations*, the PDF and the console, so the officer still sees it.
   - A deviation relaxes the **manual**, not a circular. Schedule D §2(c) states that Ministry instructions supersede the manual. So a shortfall against a listed circular is reported even when a deviation covers the manual value.
   - A deviation is matched on its item name first, then its description. Among several matching items the most specific (shortest) name wins, regardless of order. This stops "Separate structure for Service Road at Major Bridge" from covering service-road width.

This is a small instance of defeasible rules: a later or more specific norm defeats an earlier one, as in LegalRuleML (OASIS, 2021). Here it is written as three explicit steps rather than a general reasoner.

## 3. Rules

### Standards pack (`rules/standards.py`)
| Rule | Logic | Sample DPR |
|---|---|---|
| STD-01 | The manual that Schedule D designates must cover the project's lane configuration (SP:73 two-lane, SP:84 four-lane, SP:87 six-lane) | 1 Major confirmed: Schedule D §2(a) designates IRC:SP:73-2018, the two-lane manual, for a four-lane project. Annex-I separately names SP:84 |
| STD-02 | Costed cross-section for each TCS type (lane, paved and earthen shoulder, median with kerb shyness, service road) vs the governing entry for its setting, using the precedence above | Passed. Circular 186381 governs (Schedule D lists it): open country 1.5 m paved + 1.0 m earthen, built-up / walled approaches 2.5 m paved, both met. The median shortfall (deviation item 6) and the service-road shortfall (item 3) are recorded as declared deviations. **Correction:** an earlier version reported 2 Minor findings against 2.0 m + 1.5 m. Those values came from summaries and are IRC:73-2023's, which the circular itself supersedes (para 7). Reading the official text removed both false findings |
| STD-03 | A value that Schedule B attributes to a clause must agree with that clause. The Schedule B clearance table is compared with SP:84 §2.10.2 | 1 Minor confirmed: "paved shoulders of 1.5 m width (Clause 2.6, IRC:SP:84)", but SP:84 requires 2.5 m. The clearance table matches |
| STR-09 | Each underpass's vertical and horizontal clearance vs the contract table and SP:84 §2.10.2 | Passed for 19 VUP/LVUP. PUPs are not checked, because SP:84 has no PUP row |
| IRC-05 | Horizontal radius vs SP:84 Table 2.6, plain or rolling terrain (Schedule D states rolling) | Four curves have R = 230 m, below the 250 m absolute minimum. All four lie inside Schedule D's 80 km/h stretches (Annexure-II). 3 are Minor potential: they meet the 80 km/h formula minimum (229 m at e = 7%), so the reviewer confirms acceptance. 1 stays Major potential: at 138+600 the drawing states e = 5%, which needs 252 m. 1 Advisory: 24 curves lie between 250 and 400 m |
| IRC-06 (`rules/alignment.py`) | Vertical curves vs SP:84 §2.9.5 Table 2.7 (sight distance) and §2.9.6.1 (grade changes 150 m apart), with the IRC:SP:23-1993 length formulas (§5.7, §6.3.3; read) and its Table 7 minimum lengths (§5.8). An Advisory lists minimum-K vertical curves whose apex lies on a horizontal curve below the 400 m desirable radius (§7.1(ix), which sets no numbers). The speed at each curve is the Schedule D reduced speed inside the Annexure-II stretches, the highway's design speed elsewhere; Schedule D's deviation item 7 ("vertical profile design shall be done using intermediate sight distance") sets the crest criterion, and its declared deviation (iii), "vertical profile designed for at least 80 kmph", is read as a speed floor | 1 Minor potential, covered by deviation (iii): 10 curves outside the 80 km/h stretches are designed for 80 km/h; at 100 km/h 5 crests fall short of intermediate sight distance (3 also of stopping sight distance, which §2.9.5 requires throughout) and 5 valleys of headlight distance. The deviation and Annexure-II disagree here, so the reviewer confirms. All 130 curves meet their own stated speed |

### Pavement pack (`rules/pavement.py`)
The pavement design is **re-computed from the inputs the report prints**. A finding therefore names which printed number does not follow from which inputs.

| Rule | Logic | Sample DPR |
|---|---|---|
| PAV-01 | Each year row: MSA per class = CV × VDF × 365 × D × LDF / 10⁶; totals; cumulative. A table continued over pages must print one set of factors | Passed (56 rows) |
| PAV-02 | Cumulative traffic over the design life, from the opening year, ≤ the adopted design traffic. Design life ≥ 20 years (IRC:37 §4.3.1); SP:84 §5.4.1 as amended by Amendment No. 1, effective 1 Feb 2020 (20 years for National Highways; above 300 msa, long-life or ≥ 30 years) | Passed: 67.3 msa (2028–2047) ≤ 75 msa |
| PAV-03 | LDF = IRC:37 §4.5.1 value for the carriageway (0.75 for dual two-lane) | Passed |
| PAV-04 | Base-year commercial traffic = surveyed CVPD at the same location; the pavement and traffic reports' projections agree year by year | Passed (3,153 CVPD; 23 years identical) |
| PAV-05 | C = 10^(4.84(Vbe/(Va+Vbe) − 0.69)); allowable tensile and vertical strains from the IRC:37 fatigue and rutting models at 90% reliability; computed ≤ allowable; MR ≤ the IRC:37 value for the binder | Passed: 160.50 / 339.90 με (main) and 225.44 / 454.95 με (service road) reproduce |
| PAV-06 | Subgrade MR = 17.6·CBR^0.64 (10·CBR up to 5%; cap 100 MPa); granular MR = 0.2·h^0.45·MR_support | Passed (76.83 and 166.73 MPa) |
| PAV-07 | Service road vs circular 254799 when Schedule D lists it (≥ 20 msa; binder ≥ 60 mm and wearing ≥ 40 mm) | 1 Major confirmed: DBM 50 mm and BC 30 mm, below para 3(B)(ii)(b)'s 60 mm binder and 40 mm wearing course (official text read) |
| PAV-08 | Crust agrees across the pavement report, every flexible TCS drawing and the costed cross-section; granular base ≥ 150 mm | Passed (89 layer entries) |

### Duplicates pack and structure register (`rules/duplicates.py`)
A duplicate is a **candidate**, reported as potential, because legitimate repeats exist. This follows the audit-analytics practice of Nigrini (*Forensic Analytics*, 2011). Before reporting, each test asks a second source.

| Rule | Logic | Sample DPR |
|---|---|---|
| DUP-01 | Two estimate rows describe one structure: the same family within the matching window with the same spans, or different families within 30 m, and only one of them is in Schedule B or the drawings | Passed. 3 close pairs (culvert beside an LVUP, a PUP and an FOB), each shown as two structures by Schedule B and the drawings |
| DUP-02 | Same description, rate and quantity twice in one abstract sheet, with a non-zero amount | Passed. A repeated zero-quantity tack-coat line is ignored; tack coat is legitimately applied on two layers |
| DUP-03 | Circulars keyed by MoRTH computer number: the same number and date twice is a repeat; the same number at two dates is a revision series | 3 Advisory: 221534 listed twice; 165688 (bitumen grade) at 2023 and 2024, so the earlier may be superseded; 185417 at two dates |
| DUP-04 | One structure itemised twice in Schedule B | Passed |

**Structure register.** Schedule B, the drawings and the estimate are matched with the globally optimal one-to-one matching used by STR-01/02. Each record keeps every source's chainage, spans and type side by side, with the Schedule B clearance, the estimate amount and the disagreements between them.

On the sample DPR it gives 184 physical structures: 179 in all three sources, 24 with a disagreement. The same spans listed in a different order count as agreement. The register is written to `out/structure_register.json`, to the Excel sheet *Structure register*, and to the console (*Checks & coverage*).

### Format-independent checks (`rules/general.py`)
Added after the unseen-DPR test ([TEST_DPRS.md](TEST_DPRS.md)) showed problems in other consultants' DPRs that the
layout-specific readers could not see. Each reads statements in any layout.

| Rule | Logic | Sample DPR | Unseen DPRs |
|---|---|---|---|
| PAV-09 | Every stated allowable subgrade strain, converted back to traffic with the IRC:37 rutting model (90% and 80%), must reproduce a stated design traffic within 3% | Passed (339.90 με = 75 msa; 454.95 με = 20 msa) | T2: 319 με = ~100 msa in a 70 msa design (Major) |
| PAV-10 | In a computed-vs-adopted design-traffic table, adopted ≥ computed | (covered by PAV-02) | T3: 30 msa adopted < 31.6 msa computed (Major) |
| STD-04 | (a) Schedule D designating two editions of one code; (b) design stated to follow an edition superseded at least a year before the document's date (edition years: `secondary`) | Passed | T1: SP:84-2014 and -2019 designated together; T1–T3: superseded editions cited for design |
| CMP-04 | Template placeholders and instructions to the DPR consultant left in the schedules | 1 Advisory: §7.3.5 "to be mentioned by DPR Consultant" | T1: "[Note: Specify the relevant Manual …]", "[***]"; T2, Dergaon |
| DUP-05 | One chainage range listed twice in one Schedule B table (same side) | Passed (681 range rows) | T2: 4 crash-barrier rows repeated |

## 4. Seeded defects for these rules

Six defects are added to `eval/mutate.py` (results in [RESULTS.md](RESULTS.md)):

| ID | Planted error | Detected by |
|---|---|---|
| M14 | Lane Configuration: TCS-5 DBM costed 50 → 40 mm | PAV-08 |
| M15 | Estimate: a box culvert re-entered 15 m from an identical one | DUP-01, STR-02 |
| M16 | Pavement report: LDF 0.75 → 0.60 on one page, table not recomputed | PAV-01 (rows; factors differ between pages), PAV-03 |
| M17 | Pavement report: design traffic 75 → 60 msa | PAV-02, PAV-05 |
| M18 | Schedule B: VUP clearance 5.5 → 5.0 m | STR-09 |
| M19 | Curve Report (VCR): crest at 117+089.59 shortened 332.7 → 150 m, K unchanged | IRC-06 |

There is also one negative control. N05 changes the crust in the superseded "Old TCS" sheet, which no total depends on, and it must produce no finding.

## 5. Sources and what was not verified

**Read.** The values were transcribed from the code texts:
- **IRC:SP:84-2019:** lane, shoulders, median, kerb shyness, crossfall, ROW, underpass and overpass clearances, service road, radius, gradient, sight distance (Table 2.7), spacing of grade changes, pavement design period.
- **IRC:SP:73-2018:** scope.
- **IRC:SP:84 Amendment No. 1** (Notification No. 32, effective 1 February 2020; copy in `Files/614832298-3.pdf`): replaces §5.4.1. Flexible pavement design period 20 years for National Highways; the 2019 text's "at least 15 years and 20 msa" no longer applies. PAV-02 uses the amended text.
- **IRC:SP:23-1993:** sight-distance measurement criteria (Table 5), summit-curve formulas (§5.7), minimum curve lengths (§5.8, Table 7), valley-curve formula (§6.3.3), coordination of horizontal and vertical curves (§7.1). The formulas also reproduce the "Minimum K" columns of the consultant's own vertical curve report.
- **IRC:73-1980:** superelevation e = V²/225R capped at 7% (§9.3.1), radius R = V²/127(e + f) with f = 0.15 (§9.4.1), transition length (§9.5.2), used by IRC-01 to IRC-03, which had cited them from secondary sources; the values were unchanged by reading.
- **IRC:38-1988** (scanned copy in `Files/`, read from the page images): radius (§4.4.2, eq. 6), superelevation (§5.2, eq. 7) and transition length (§7.3) are the IRC:73-1980 formulas; the run-off term is printed as 2.67V²/R, against IRC:73's 2.7V²/R (kept, slightly stricter; the centrifugal term governs on the sample).
- **IRC:80-2022:** bus stop location (§4.2: not on horizontal curves or summit tops, as far as possible; §5.10: opposite stops staggered), used by FAC-03.
- **IRC:37-2018:** LDF table, design period, reliability, fatigue and rutting models, the C factor, moduli, VG-40 modulus, minimum base.

**Read from the official circulars** (copies supplied by the team in `Files/`; `source-read`):
- 186381 (4 June 2024, shoulder widths): para 3 and the Annexure (plain/rolling: open country 1.5 m paved + 1.0 m earthen, plus 1.0 m extra earthen on free-slope stretches; built-up and walled approaches 2.5 m paved). Para 6: applies to new projects whose bids are received 60 days after issue. Para 7: supersedes the manuals and IRC:73-2023.
- 254799 (3 November 2025, service and slip roads): para 3(A) design life = construction period + 6 years; 3(B)(ii)(a) at least 20 msa; 3(B)(ii)(b) binder ≥ 60 mm and wearing ≥ 40 mm; 3(C) rigid pavement in high-rainfall, urban and industrial areas. Para 4/5: bids yet to be received, or adopted with approval for projects under implementation.
- 17.5.82 (NHAI policy circular, 24 May 2021, toll plazas after ETC/FASTag): amends Section 10 of IRC:SP:73/84/87. Para 3(i)/(ii): land and layout for the 10-year projected peak hour traffic, at least 6 / 8 / 12 toll lanes for a 2- / 4- / 6-lane highway, all lanes ETC, 400 veh/h per lane; islands at least 35 m × 0.6 m; taper 1 in 10. Para 4: deviations go into Schedule D Annexure-I. Para 6: applies to DPRs in progress. Used by FAC-04.

**Lesson recorded.** The summaries quoted 2.0 m + 1.5 m for 186381; the circular says 1.5 m + 1.0 m. The verification cap held the wrong value to "Minor, potential", and reading the source removed two false findings. This is the reason a `secondary` entry can never produce more than a Minor potential finding.

**Secondary.** Code edition years used by STD-04 (`editions:` in the register), from IRC publication lists.

**Not read.**
- The bitumen-grade circulars' tables.

**Assumptions.**
- Plain or rolling terrain for IRC-05, since Schedule D says rolling.
- Four-lane divided, from Schedule B.

**Before any finding is acted on**, an engineer should confirm the entries against the official texts. Confirmed entries can then be marked `engineer-verified`.

## 6. Prior work this design draws on

- **Automated code checking in building (BIM rule checking).**
  - Eastman et al., *Automatic rule-based checking of building designs*, Automation in Construction, 2009: the four-stage structure of rule interpretation, model preparation, execution and reporting.
  - Solihin & Eastman, 2015: rule complexity classes. Our rules are mostly class 1–2 (single values and derived values); PAV-05 is class 3 (computed through a model).
- **RASE** (Hjelseth & Nisbet, 2011): marking up requirement / applies / select / exception in normative text.
- **LegalRuleML** (OASIS): defeasibility and precedence between norms.
- **Highway design consistency software** such as FHWA's IHSDM *Policy Review Module*: checks a design against a policy table by speed and terrain. It is the closest analogue to STD-02 and IRC-05.
- **Entity resolution.** Fellegi & Sunter, 1969; Splink: record linkage with field-level agreement. Our structure register uses one-to-one assignment within type family and keeps per-field disagreements instead of a single score.
- **Duplicate testing in audit analytics.** Nigrini, 2011: duplicates are candidates for review, never conclusions.
- **Mutation testing.** Jia & Harman, *An analysis and survey of the development of mutation testing*, IEEE TSE 2011: seeded defects measure detection.

We found no published tool that checks Indian highway DPRs against IRC and MoRTH with evidence citations. NHAI reported an in-house AI review aid in 2026. This register is intended as a transparent, editable layer for such a tool: an engineer can read, correct and extend every value without touching code.

## 7. Adding an entry

1. Add the source (once) under `sources:` with its issuer, date and, for a circular, the `match` keys by which Schedule D cites it.
2. Add the entry with its `verification.status`. The loader rejects unknown sources, unknown superseded ids and unknown statuses, and a test checks the register.
3. Reference it from a rule with `R.get(id)` or `R.governing(id, cited)`. Use `req.cite()` for the finding's requirement text (it carries the verification status, which `finding()` turns into confidence) and `req.cap()` for the classification.

## 8. A new circular: upload, recognise, report the gap, a person writes the rule

Uploading a circular never creates a check. It does this (`dprcheck/circulars.py`):

1. **Keep the file.** Circular PDFs can be uploaded with the DPR (role *Circular*, recognised by the circular number in the page header) or placed in `data/Circulars/`. Each is hashed (SHA-256).
2. **Recognise it.** Number (MoRTH Computer No., NHAI policy circular no., e-file no., or IRC amendment no.), issuer, date, subject and numbered paragraphs, each with its page. A scanned circular without a text layer is read by local OCR (Tesseract, first three pages, cached by file hash) and marked *read by OCR*; without Tesseract it is listed as *not recognised*, with the reason. The circular's own number in its header decides which circular it is, not the earlier circulars it quotes; its date is the one after "dated"; its issuer is the authority its letterhead names first.
3. **Match it.** Against the circulars Schedule D (and Schedules A–C) cite, and against the register's sources.
4. **Coverage matrix.** One row per circular, in the Excel sheet *Circular coverage*, the PDF report and the *Checks & coverage* page:

   | Status | Meaning |
   |---|---|
   | Fully covered | cited by the contract; every register entry for it is tested by a rule |
   | Partially covered | cited; some of its entries are tested |
   | Coverage gap | cited by the contract, but no register entry: **not checked, and never shown as passed** |
   | Not cited | in the register, but this contract does not list it |
   | Superseded | a later circular the contract lists replaces it |
   | Deletion applied | cited; it deletes a clause of an earlier circular (shown on both rows) |
   | Recognised only | uploaded and recognised, neither cited nor registered |
   | Not recognised | uploaded, but its number could not be read |

   Applicability (resolved / unresolved, with the condition and the reason) and the rules that used each entry in this run are shown alongside.
5. **Draft stubs.** `out/register_drafts.yaml` holds a source stub for every uncovered circular, with `effect` and `applicability` left empty. The engine never reads it.
6. **Deleted clauses.** A circular that deletes a clause of an earlier one is registered with `effect: deletes` and `deletes: [{source, clause}]`; the earlier circular lists it under `amended_by`. Any register entry resting on the deleted clause is withdrawn: a rule asking for it gets an error instead of a value, and `governing()` never picks it. Example: NHAI Policy Circular 17.5.89/2024 (19 Aug 2024) deletes para 10.6.2, *Service Time at Toll Plazas*, of 17.5.82 with immediate effect. No entry rests on 10.6.2, so no check changes; the rest of 17.5.82 (toll lanes, para 10.3 and 10.4.1) still applies.
7. **A person activates it**: reads the circular, writes the entries (clause, value, applies, supersedes, verification status) into `register.yaml`, and references them from a rule. Only then does the circular become a check.

On the sample DPR: 4 circulars fully covered (186381, 254799, 17.5.82, and IRC:SP:84 Amendment No. 1, which applies with the designated manual), 20 cited in Schedule D with no register entry (coverage gaps), and 17.5.89/2024 registered but not cited by this contract. Both scanned circulars supplied (186381 and 17.5.89) are recognised by OCR.
