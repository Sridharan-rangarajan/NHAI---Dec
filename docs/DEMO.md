# Demo script: DPR Sentinel in 5 minutes

The order follows the judging weights: Innovation 30, Feasibility 30, Scalability & Sustainability 20, Presentation & Documentation 20.

## Before the demo (once, 10 minutes ahead)

```powershell
python -m dprcheck.engine
python -m dprcheck.report
python eval/test_dprs.py
python web/server.py
```

- Run the engine first: it warms the extraction cache, so later runs take seconds.
- Run the report so the Excel and PDF exports already exist and nothing waits on rendering.
- Run `eval/test_dprs.py` only if `out/test_dprs/` is empty; it fills the sample list with the unseen projects.
- Open http://localhost:8600. The start screen asks for the one decision: upload a DPR, or open a sample. For the demo, open the sample (NH-753B) so the findings appear at once; upload is shown afterwards if time allows (a first run on new files takes about two minutes).
- If the web console fails for any reason, `python -m streamlit run app.py` (http://localhost:8501) shows the same results.
- Close other apps. The app's **AI table reading** switch (sidebar) is off by default: no model is called, no internet connection is needed, and a run takes about two minutes. Turning it on (it asks first, and needs `NVIDIA_API_KEY` in `.env`) sends table columns the rules cannot identify to NVIDIA NIM (Nemotron 3 Ultra); the first run on the sample took 33 minutes (62 model calls) with the same 105 findings. Answers are cached, so repeat runs stay fast.
- To jump to a finding, type its chainage in the search box above the list (e.g. `139+721`), or click its mark on the chainage ribbon.
- The first view of a finding renders its page crops in a second or two. Click through the findings you will show once beforehand: the crops are cached.
- Click a page crop to enlarge it. Use a wide browser window (1280 px or more).

## The five minutes

| Time | Show | Say |
|---|---|---|
| 0:00–0:30 | One picture: major bridge 135+540, 2×35 m in Schedule B, 2×20 m in the estimate | "A DPR is a dozen documents by different teams. The defects that hurt are *between* them, and nobody has time to compare 179 structures across three documents by hand." |
| 0:30–1:45 | Open that Major finding: both highlighted crops side by side. Then the Critical side-friction finding at HIP 138+724.65 (0.169 > 0.15), with its formula and clause. Accept one finding; reject one with a comment | "Every observation cites both sides with the page image. Nothing is asserted without evidence. The officer decides; the tool assists." |
| 1:45–2:15 | The coverage banner (PARTIAL, with its 2 named gaps) and the passed-checks list | "It shows what it verified, not only what failed, and it never passes a check over nothing. If it cannot evaluate something, it says so." |
| 2:15–2:45 | Curve 139+722 (R = 230 m): Minor, inside the Schedule D 80 km/h stretch, with the stretch as evidence. Then curve 138+600, still Major: the drawing states e = 5%, which needs 252 m | "Precedence follows the contract: code, then circular, then declared deviation. A deviation can cover a curve only if the curve still meets the formula at the reduced speed." |
| 2:45–3:30 | Start a review → Open a sample DPR → T2 (another consultant, another state). The 319 µε strain belongs to a ~100 msa design, not 70 msa; the duplicated Schedule B rows | "This is a DPR the tool had never seen. The rules are general: no project names, no page numbers." |
| 3:30–4:10 | Checks & coverage: seeded-defect test 22/22 detected, 6/6 benign changes silent. Error trace: 0 of 1,321 spreadsheet errors reach the Total Project Cost; 28 external links stated | "We test detection by planting real-looking defects into copies of the documents. Spreadsheet errors are graded by whether they reach the cost total." |
| 4:10–4:40 | Export step: download the Excel register and the PDF report; show the accept/reject decisions carried into them | "This is the officer's deliverable: an observation register ready for the consultant." |
| 4:40–5:00 | Close | "Runs on a laptop in about 2 minutes, with no licence and no GPU. Data stays local. 56 declared rules and a requirements register that NHAI's technical wing can extend." |

## If asked

- **Accuracy.** The seeded test measures detection, not real-world precision. Real findings have been checked by the developer (not independent); officer decisions in the console are the independent measure. See [RESULTS.md](RESULTS.md).
- **Other consultants.** See [TEST_DPRS.md](TEST_DPRS.md) and [SEMANTIC.md](SEMANTIC.md). Drawings and estimates of the test projects are not public, so about half the checks could not run there, and the tool reports them as not evaluated.
- **AI.** A model may label a table column, and only when the values confirm the label. It never supplies a number in a finding. In the app this is the AI table reading switch, off by default; the model behind it is NVIDIA NIM (Nemotron 3 Ultra).
- **Scanned DPRs.** Optional OCR (`DPR_OCR=1`) adds a text layer. Tables read through OCR are not reliable yet.
