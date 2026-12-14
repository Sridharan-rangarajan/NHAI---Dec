<p align="center">
  <img src="docs/img/banner.png" alt="DPR Sentinel: evidence-linked review of highway Detailed Project Reports" width="100%">
</p>

<p align="center">
  <img alt="Python 3.13" src="https://img.shields.io/badge/python-3.13-102A4C?style=flat-square&logo=python&logoColor=white">
  <img alt="197 tests passing" src="https://img.shields.io/badge/tests-197%20passing-2E7D4F?style=flat-square">
  <img alt="56 checks in 11 packs" src="https://img.shields.io/badge/checks-56%20in%2011%20packs-F59E1B?style=flat-square">
  <img alt="Runs offline" src="https://img.shields.io/badge/runs-offline-1D3D68?style=flat-square">
  <img alt="AI optional" src="https://img.shields.io/badge/AI-optional%2C%20labels%20only-5B6B82?style=flat-square">
  <img alt="NHAI Innovation Hackathon 8.0" src="https://img.shields.io/badge/NHAI-Innovation%20Hackathon%208.0-0B1F3A?style=flat-square">
</p>

<p align="center">
  <b><a href="DPRSentinel.zip">Download the app</a></b> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/CONCEPT_NOTE.md">Concept note</a> ·
  <a href="docs/TECHNICAL.md">Technical documentation</a> ·
  <a href="docs/RESULTS.md">Results</a> ·
  <a href="docs/DEMO.md">Demo script</a>
</p>

---

**DPR Sentinel reads a highway DPR the way an appraising officer does.** It reads the technical schedules, drawings, curve reports, cost estimate and reports. It cross-checks them against each other and against IRC limits, and produces a register of observations. Every observation cites both sides of the discrepancy: document, page or sheet!cell, the value, and a highlighted crop of the source.

> [!IMPORTANT]
> **It is not a document chatbot.** Every finding comes from a declared, deterministic rule over extracted facts. An optional AI model may only *label table columns*, and the column's values must confirm that label. Every finding is marked *Machine-generated: pending officer review*; the officer accepts, rejects or asks the consultant.

## Results on the sample DPR

*NH-753B, GJ/MH border to Netrang, 56.23 km. All numbers come from [docs/RESULTS.md](docs/RESULTS.md), which is generated from the outputs.*

<table>
  <tr>
    <td align="center" width="25%"><h2>105</h2>observations<br><sub>2 Critical · 33 Major · 47 Minor · 23 Advisory</sub></td>
    <td align="center" width="25%"><h2>4,461</h2>facts extracted<br><sub>each with its page, sheet or cell</sub></td>
    <td align="center" width="25%"><h2>22 / 22</h2>planted defects found<br><sub>6 of 6 harmless edits: no false finding</sub></td>
    <td align="center" width="25%"><h2>103 / 105</h2>findings confirmed<br><sub>against the cited pages and cells; 2 inconclusive</sub></td>
  </tr>
  <tr>
    <td align="center"><h2>14</h2>documents read<br><sub>schedules, drawings, curve reports, KMZ, estimate, reports</sub></td>
    <td align="center"><h2>179 / 179</h2>structures matched<br><sub>Schedule B with Plan & Profile and with the estimate</sub></td>
    <td align="center"><h2>20</h2>findings on 4 unseen DPRs<br><sub>other consultants; all checked true</sub></td>
    <td align="center"><h2>184 / 193</h2>table columns read with AI<br><sub>1 wrong; 122 without any model</sub></td>
  </tr>
</table>

> [!NOTE]
> The 103 of 105 confirmation was done by the developer with AI assistance, so no precision figure is claimed. The seeded-defect test measures detection of known injected defects, not real-world recall. Officer decisions in the console are the independent measure.

## See it

![Review findings](docs/img/review.png)

<table>
  <tr>
    <td width="50%"><img src="docs/img/checks.png" alt="Checks and coverage"><br><b>Checks & coverage</b>: every check, what passed, and what could not be evaluated and why.</td>
    <td width="50%"><img src="docs/img/export.png" alt="Export"><br><b>Export</b>: Excel observation register, PDF report with page crops, JSON.</td>
  </tr>
  <tr>
    <td><img src="docs/img/landing.png" alt="Start a review"><br><b>Start</b>: upload a DPR's PDFs and Excel files, or open a sample.</td>
    <td><img src="docs/img/documents.png" alt="Documents read"><br><b>Documents read</b>: what was read from each document.</td>
  </tr>
</table>

## How it works

```mermaid
flowchart TB
    subgraph R["1 · Read"]
        direction LR
        A["DPR documents<br/>PDF · Excel · KMZ"] --> B["Readers<br/>tables · text · OCR · formulas"] --> C["Facts<br/>value + page / cell"]
    end
    subgraph K["2 · Check"]
        direction LR
        D["Chainage alignment<br/>existing ↔ design"] --> E["56 rules · 11 packs<br/>IRC · MoRTH · circulars"] --> F["Observations<br/>severity + evidence"]
    end
    subgraph O["3 · Officer"]
        direction LR
        G["Review<br/>accept · reject · ask"] --> H["Export<br/>Excel · PDF · JSON"]
    end
    R --> K --> O
    S(["Semantic layer: lexicon + value checks,<br/>optional AI column labels"]) -.-> B
    classDef step fill:#102A4C,stroke:#3B7DD8,color:#fff
    classDef ai fill:#FEF3E0,stroke:#F59E1B,color:#102A4C
    class A,B,C,D,E,F,G,H step
    class S ai
```

| Pack | What it checks |
|---|---|
| **TCS** | Cross-section schedule continuity, lengths, coverage, drawings, drawing numbers vs titles |
| **Structures** | Schedule B vs Plan & Profile vs estimate: spans, types, counts, clearances |
| **Alignment · IRC** | Curve radii, superelevation, side friction, sight distance against IRC and Schedule D's design speeds |
| **Project · Estimate** | Project limits, cost totals, formula errors traced to the Total Project Cost |
| **Completeness** | Required appendices, referenced drawings, unfilled template text |
| **Standards · Pavement** | Code editions, pavement design re-computed from its own inputs, circular requirements |
| **Duplicates · Facilities** | Repeated rows, one register of 184 physical structures, Schedule C facilities vs drawings and estimate |

> [!TIP]
> **Circulars are tracked, not guessed.** A coverage matrix lists every circular the contract cites and whether it is actually checked; one without a register entry is a *coverage gap*, never a pass. A later circular that deletes a clause withdraws the checks resting on it (e.g. NHAI Policy Circular 17.5.89/2024 deletes para 10.6.2 of 17.5.82). Scanned circulars are read by local OCR; a person writes the rule.

<details>
<summary><b>Sample observations</b> (click to expand)</summary>

- **Critical.** The Pavement Design Report places its trial pits on Ch. 180+000–265+500, outside the project stretch.
- **Critical.** The side-friction demand of 0.169 at HIP 138+724.65 (R = 230 m, V = 80 km/h, e = 5%) exceeds 0.15.
- **Contract precedence, per chainage.** Four curves have R = 230 m, below IRC:SP:84's 250 m absolute minimum. All lie in Schedule D's 80 km/h stretches, so three that meet the 80 km/h formula are Minor (confirm the deviation covers them). The fourth stays Major: its drawing shows e = 5%, which needs 252 m.
- **Vertical curves, per chainage.** All 130 vertical curves meet sight distance at their own stated speed, but 10 lie outside Schedule D's 80 km/h stretches and are designed for 80 km/h only; at the highway's 100 km/h, 3 crests do not give even stopping sight distance. Schedule D's declared deviation covers them but contradicts its own stretch list, so it is raised for the officer to confirm.
- **Schedule C vs drawings vs estimate.** The bus shelter at 127+740 is LHS in Schedule C and RHS on the road furniture drawing; Schedule C states 7 bus bays, the drawings label 6; the estimate costs 27 bus shelters against 21 in Schedule C and on the drawings. The KMZ alignment matches the curve report to 0.1 mm at all 343 element points.
- **Major.** The estimate costs the major bridge at 135+540 as 2×20 m, but Schedule B gives 2×35 m. The same applies to 147+970 (3×25 m vs 3×35.35 m) and to four more structures.
- **Major.** Schedule D designates IRC:SP:73 (the two-lane manual) as "the manual" for a four-lane project; Schedule B attributes its 1.5 m paved shoulder to IRC:SP:84 cl. 2.6, which requires 2.5 m. The shortfall is a declared deviation (recorded, not reported), and the listed circular 186381 (1.5 m + 1.0 m in open country) is met.
- **Major.** The service road's 50 mm DBM and 30 mm BC are below circular 254799's 60 mm binder and 40 mm wearing course (para 3(B)(ii)(b)); Schedule D lists the circular.
- **Passed, with evidence.** The pavement design re-computes from its own inputs: 67.3 msa over 2028–2047 ≤ 75 msa adopted, and the allowable strains of 160.50 / 339.90 microstrain reproduce from IRC:37 at 90% reliability.
- **Minor.** Of the estimate's 1,321 spreadsheet errors, the formula-dependency trace (100,847 precedent cells) shows **none** reach the Total Project Cost through this workbook's own formulas. 28 of the total's precedent formulas link to workbooks not supplied, so the total itself is reported (Major) as not fully verifiable.

</details>

<details>
<summary><b>Full results table</b>: coverage, structure matching, unseen DPRs</summary>

| | |
|---|---|
| Documents processed | 14 (4 schedules, TCS schedule and drawings, 83-sheet Plan & Profile, 58-sheet road furniture drawings, curve reports, alignment KMZ, 74-sheet cost estimate with 84k formulas, 3 reports) |
| Facts extracted, each with its source location | 4,461 |
| Rules | 56 in 11 packs, including code compliance against a requirements register of 41 IRC / circular entries ([docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)). **Execution: OK.** **Validation coverage: PARTIAL**, stated with its 3 gaps. 53 checks verified consistent and shown as passed |
| Observations | **105**: 2 Critical, 33 Major, 47 Minor, 23 Advisory |
| Unseen DPRs | 4 other NHIDCL projects (3 consultants, 2016–2023): **20 findings, all checked true against the source** ([docs/TEST_DPRS.md](docs/TEST_DPRS.md)) |
| Structure register | 184 physical structures across Schedule B, drawings and estimate: 179 in all three, 24 with a disagreement |
| Structure matching | Schedule B ↔ P&P 179/179, Schedule B ↔ Estimate 179/179, Schedule A ↔ P&P existing 74/114 |
| Synthetic test | 22 of 22 planted defects detected, 38 of 38 new findings attributable to a planted defect, 6 of 6 negative controls produced no finding |
| Real findings | 103 of 105 confirmed against the cited pages and cells, including every Critical and Major; 2 inconclusive |
| Other consultants' layouts | On 8 public NHAI/NHIDCL schedules the semantic reader finds about twice as many structures as the original extractor, with far fewer false readings |
| Wording stress test | Unseen header paraphrases on 193 real columns: 122 recovered with no model; NVIDIA NIM 184 (1 wrong), Gemini 180, local Ollama 147 |

</details>

## Quick start

> [!NOTE]
> The complete app (source, tests and sample outputs) is in **[`DPRSentinel.zip`](DPRSentinel.zip)**, the file submitted to NHAI Innovation Hackathon 8.0. Unzip it; the commands below run inside the unzipped folder.

```powershell
pip install -r requirements.txt
python web/server.py          # review console on http://localhost:8600: upload a DPR or open a sample
```

The DPR documents go under `data/raw/`, unzipped with their original folder names (or set `DPR_DATA`). Extraction results are cached per file by content hash, so re-runs take seconds. Ready-made outputs for the sample DPR are in the zip's `sample_outputs/` folder.

<details>
<summary><b>All commands</b>: engine, reports, evaluations, tests</summary>

```powershell
python -m dprcheck.engine            # extract + check → out/findings.json, summary.json, facts.json
python -m dprcheck.report            # → out/DPR_review_observations.xlsx, out/DPR_review_report.pdf
python web/server.py                 # officer review console on http://localhost:8600
python eval/mutate.py                # seeded-defect test + negative controls
python eval/real_findings.py         # real-finding labels / officer decisions
python eval/generalise.py            # other-consultant benchmark
python eval/test_dprs.py             # full engine on the unseen DPRs in Test_DPRs/
python eval/wording_stress.py        # header-paraphrase stress test (DPR_LLM_PROVIDER selects a model)
python eval/embed_stress.py bge-small  # optional on-device embedding step, same test
python -m dprcheck.semantic.cli <pdf>  # semantic structure extraction of any schedule PDF
python eval/results.py               # regenerate docs/RESULTS.md from the outputs
python -m unittest discover -s tests # 197 regression tests
```

</details>

<details>
<summary><b>Optional: AI table reading (NVIDIA NIM)</b></summary>

The checks need no model and no key. The sidebar switch **AI table reading** is off by default; turning it on asks first, because runs take longer. It lets an AI model label table columns the rules cannot identify; the column's values must still confirm the label, and findings always come from the rules.

1. Get a free API key at <https://build.nvidia.com>.
2. Copy `.env.example` to `.env` and set `NVIDIA_API_KEY=<your key>`.
3. Restart the console and switch on **AI table reading**.

The model is `nvidia/nemotron-3-ultra-550b-a55b`: 184 of 193 columns recovered with 1 wrong on the wording stress test. First runs take about 30 s per unfamiliar table; answers are cached, so repeat runs stay fast.

</details>

<details>
<summary><b>Saved reviews</b></summary>

An uploaded DPR is saved by default: its documents, findings and officer decisions are kept in `%LOCALAPPDATA%\DPR Sentinel\reviews` (set `DPR_SAVED_DIR` to use another folder) and listed under *Saved reviews*, where they can be reopened, renamed, unsaved or deleted. With "Save this review" switched off, the review is kept only until the console next starts.

</details>

<details>
<summary><b>Repository layout</b> (inside the zip)</summary>

```
dprcheck/
  ingest/        PDF tables, text blocks and headings with page + bbox; optional OCR (Tesseract)
  extract/       one extractor per document family → typed facts with provenance
  chainage.py    chainage parsing, existing/design systems, document-derived mapping
  rules/         11 rule packs
  requirements/  register.yaml: IRC / circular entries with clause, value and verification status
  engine.py      runs extractors + rules, writes findings / summary / facts
  evidence.py    highlighted PDF crops and Excel cell snippets
  report.py      Excel register and PDF report
  semantic/      layout-independent reading: tables, lexicon.yaml, mapper, LLM providers
web/             review console: server.py (standard-library JSON API) + static/ (ES modules, no build step)
eval/            seeded test, real findings, reader comparison, other consultants, unseen DPRs, stress tests
tests/           197 regression tests
docs/            concept note, technical documentation, architecture, results
sample_outputs/  Excel register, PDF report and JSON for the sample DPR
```

</details>

## Documentation

| | |
|---|---|
| [Concept note](docs/CONCEPT_NOTE.md) | Problem, solution, method, technology stack, feasibility, roadmap |
| [Technical documentation](docs/TECHNICAL.md) | Architecture, fact model, rule catalogue, severity policy, accuracy, limitations |
| [Architecture](docs/ARCHITECTURE.md) | Inputs, pipeline, design decisions and audit corrections |
| [Results](docs/RESULTS.md) | Every number, generated from the outputs |
| [Requirements register](docs/REQUIREMENTS.md) | IRC and circular entries, circular coverage |
| [Semantic layer](docs/SEMANTIC.md) | Reading any consultant's tables; model providers |
| [Unseen DPRs](docs/TEST_DPRS.md) | Results on four other NHIDCL projects |
| [Demo script](docs/DEMO.md) | The five-minute demonstration |

<sub>The sample DPR documents are not included in this repository; they are available from the hackathon organisers.</sub>
