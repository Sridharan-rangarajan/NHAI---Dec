# Semantic layer (consultant-independent understanding)

The validation rules were always independent of who wrote the DPR. The **extractors** were not: they keyed on one
consultant's captions, column positions and sheet names. The semantic layer (`dprcheck/semantic/`) replaces that
fitting with understanding of *where* things are and *what* a table or column means, while keeping every value
read by deterministic code.

## Principles (locked)

1. **AI locates and interprets; code measures and compares; evidence decides the claim.** A model may label a
   document segment, a table role or a column's meaning. It never supplies a value that appears in a finding.
2. **Grounded or nothing.** Every interpretation must be confirmed by the source: a column labelled "chainage"
   is accepted only if most of its cells parse as chainages; a quoted statement only if the quote is found on the
   cited page and the value re-parses from it. Otherwise the layer abstains and records a coverage gap.
3. **Reproducible.** Vocabulary is data (`lexicon.yaml`); model calls use temperature 0, closed-enum JSON schemas,
   and are cached by a hash of the prompt. `replay` mode re-uses cached answers with no model at all.
4. **Local first, cloud optional.** Ollama runs on the machine ("nothing leaves the laptop"). OpenRouter and
   Google AI Studio are opt-in switches for testing stronger models.
5. **No layout fitting.** No file paths, page numbers, column positions or project names in this layer (a test
   enforces it).
6. **AI never resolves a discrepancy away.** Deciding that two records are the same structure stays with
   chainage/type/attribute matching in the rules; the layer only reads records faithfully.

## Pipeline

```
any PDF ──► router.py      which pages are Schedule A/B/C/D/E/H, a TCS schedule, a report
                           (heading lines, not cross-references; model only if a document has no headings)
        ──► tables.py      every table: multi-row headers merged (hyphen repair), body split by content,
                           caption + nearest section heading (carried across pages), page continuations linked
        ──► mapper.py      per column: LEXICON proposes a field  ──►  VALUES confirm or reject it
                           ──► values alone identify unlabelled columns  ──►  LLM only for leftovers,
                           and its label must pass the same value check.  Table role from fields + caption.
        ──► structures.py  rows ─► structure Facts (same shape the rules use), with page, row bbox, the
                           mapping method per field, and counts of rows that could not be read
```

Every decision is recorded with its method and evidence (`lexicon+values`, `values`, `inherited`, `llm+values`,
`rejected`, `unresolved`), and `python -m dprcheck.semantic.cli <file.pdf>` writes it to
`out/semantic/<name>.json` so an officer can review how each table was understood.

## Model providers

| Provider | Setting | Notes |
|---|---|---|
| NVIDIA NIM (default) | `nim` + `NVIDIA_API_KEY` | `nvidia/nemotron-3-ultra-550b-a55b`; 184/193, 1 wrong on the stress test; 40 requests/minute, no daily cap. Without a key the default falls back to none |
| none | `DPR_LLM_PROVIDER=none` | Fully deterministic; lexicon + value verification only |
| Local | `ollama` | Default model `qwen2.5:3b-instruct` (~2 GB RAM; fits an 8 GB laptop). Secure: no network |
| OpenRouter | `openrouter` + `OPENROUTER_API_KEY` | Free models (`…:free`); JSON-schema output, falls back to JSON mode |
| Google AI Studio | `gemini` + `GEMINI_API_KEY` | Free tier; `responseSchema` structured output |
| Replay | `replay` | Cached answers only, no model and no network (demo / CI) |

Configure in `.env` (see `.env.example`). Calls are made per table or document, never per value: a DPR needs
tens of calls, not thousands, so even a small CPU model is usable.

## Measuring generalisation

`python eval/generalise.py` runs the original (consultant-fitted) extractor and the semantic layer on public
NHAI/NHIDCL technical schedules from other projects (`data/external/`), and scores the semantic layer on the
sample Schedule B against the verified reference. Results: see the generated section in
[RESULTS.md](RESULTS.md) and `out/eval/generalise_report.json`.

Two checks need no human labels:
- **Self-check.** Many schedules include a summary table declaring how many structures of each type exist. The
  itemised extraction is reconciled against it per family.
- **Reference agreement.** On the sample DPR, the semantic layer's output is compared with the original
  extractor's, which was verified 179/179 against the drawings and the estimate.

Raw counts include each extractor's false readings, so a seeded random sample (10 per document per extractor) is checked against the source row and table heading (`eval/generalise_audit.csv`; labeller: developer, not independent). Round 1 found semantic-layer errors that were fixed by general rules (type codes only in type columns, heading function over construction form, IRC:SP:13 6 m culvert limit); round 2 used a fresh seed so the fixes were not tuned on the measured rows. Both rounds are reported. Known remaining errors: a PUP named only in the remarks column, and a 6 m RCC box the document lists under minor bridges, both read as box culverts.

## Wired into the rule engine

Schedule B is read by the semantic layer by default (`python -m dprcheck.engine`; `--reader fitted` or
`DPR_READER=fitted` selects the original reader). `adapter.py` emits the fact kinds the unchanged rule packs already
use: structures, declared counts, cross-references and junctions below structures. Three general rules were needed
to reach parity, each decided from the document's content:
- **Cross-reference tables.** A table that states span arrangements defines structures. A table most of whose rows
  name structures already defined elsewhere (e.g. the footpath list) is a list of references. Its rows are checked
  against the inventory, which is how the same bridge at 147+960 vs 147+970 is raised, instead of becoming a second
  bridge.
- **Generic captions.** "7.2.8 Reconstruction of Existing Culverts" never says box or pipe. The document's own
  summary settles it: the one declared category whose shortfall matches the generic rows (within max(2, 10 %)). A
  count error in the document therefore does not turn sixty known culverts into unknowns; it is reported by STR-05.
- **System stated in the cell.** "Existing Ch 150+250" in a design-chainage column is on existing chainage.

`python eval/reader_compare.py` runs the full engine with each reader. On the sample DPR all 105 findings are
identical, and the seeded-defect test gives the same result under the semantic reader (22/22 detected, 0 false
alarms, 6/6 negative controls). The extraction cache key includes a hash of the semantic code and lexicon, so editing
a phrase never serves a stale result.

## What happens when the wording changes (wording stress test)

`python eval/wording_stress.py` takes 60 real tables from the external schedules and the sample. It replaces every
column header whose meaning was confirmed by both header and values (193 columns) with a paraphrase the lexicon does
not recognise ("Kind of crossing", "Headroom", "Bay layout", "Position on corridor" ...). Each paraphrase is checked
in code, so the test always uses unseen wording. Values and captions stay as printed. Results are generated into
[RESULTS.md](RESULTS.md).

- **Without a model**, values carry the columns that have a distinctive form: chainage, span arrangement, structure
  type, cross-section type. Plain-number columns (width, length, skew, clearance, count) are left unlabelled and
  reported as not read; they are never guessed.
- **With a local model** (Ollama, `qwen2.5:3b-instruct`, CPU plus a 2 GB laptop GPU, about 20 s a call), most of
  those columns are recovered. Every model label must still pass code checks before it is used. Structural checks
  come from the lexicon (data):
  - internal fields are never offered;
  - one column per field;
  - physical plausibility ranges (skew 0-75 deg, clearance 1.5-12 m, ...);
  - a count belongs to a table without chainage.

  Then the values must pass the field's verifier.
- These checks halved the model's wrong labels on the first run, without re-asking the model: the same cached
  answers were simply re-checked. The residual errors are plain-number columns that look identical by value (width
  vs length). Model labels carry half confidence and are marked `llm+values` on every fact, so a reviewer sees which
  columns a model read. A larger model (OpenRouter / Google AI Studio free tiers, opt-in) can be compared with the
  same command.

- **Cloud models (free tiers, opt-in)** were compared with the same command. On the tables every model answered,
  a large model recovers almost every column with at most one wrong label. With six free keys spread in parallel:
  - Google `gemini-3.8-flash` and `gemini-4-hydrogen` both answered every table: 180/193 recovered, 1 wrong. That
    one wrong label also appears without any model (a "Finishing" chainage column read by its values), so the models
    added no wrong labels of their own.
  - Gemini 3.8 Flash is the practical choice: about 25 s a call against about 49 s for 4 Hydrogen, for the same score.
  - OpenRouter `nvidia/nemotron-3-ultra-550b-a55b:free` reached 178/193 with 2 wrong.

  Free tiers count every request, pass or fail, so
  the client is quota-aware:
  - requests are paced under the per-minute limit;
  - a per-minute 429 waits and retries;
  - a daily-quota 429 is never retried: that key is skipped (several Gemini keys rotate via `GEMINI_API_KEYS`);
  - `DPR_LLM_OFFLINE=1` re-scores from the cache without sending anything.

  A run cut short by a quota is compared only on the tables it answered, never by counting missing answers as
  failures.

### Speed

Neither speed-up changes an answer: the cached table read is byte-identical, and the parallel stress run reproduced
the earlier sequential Nemotron scores exactly (offline replay, 178/2/13, every table identical).

- **Table cache.** PDF table detection is the slowest step (about 10 s for a 90-table schedule, minutes for large
  DPRs on a busy laptop). `read_tables` stores its result in `out/cache/tables/`. The key covers:
  - the PDF's bytes;
  - the reading code (`tables.py` and the chainage parser);
  - the arguments and the PyMuPDF version.

  So a changed file or changed code can never be served a stale read. A cache hit takes 0.02 s.
  `DPR_TABLE_CACHE=0` turns the cache off.
- **Parallel model requests.** The client is thread-safe:
  - each key+model has its own pacing slot;
  - a request goes to the unspent key that is free soonest;
  - daily-quota and per-minute limits are tracked under a lock.

  The stress test perturbs all headers first, in a fixed seed order, then sends tables in parallel. Concurrency
  defaults:
  - Gemini: one worker per key;
  - OpenRouter: 4;
  - Ollama: 1, because a local model is one process and parallel calls only queue.

  `DPR_LLM_CONCURRENCY` overrides these. With 6 Gemini keys, 38 calls took 3.5 minutes of wall time instead of
  17.5 minutes one after another.
- **Server errors** (500/502/503/504) back off and retry. Answers are cached per prompt, so a rerun after a failure
  re-asks only the tables that failed.

Running the model: `start_ollama.ps1` starts the server (models in `D:\Ollama\models`), then
`$env:DPR_LLM_PROVIDER = "ollama"`. Answers are cached by prompt hash, so re-runs and `replay` need no model.

## Limitations (current)

- Tables only; narrative statements still use the original text parsers. Grounded narrative extraction
  (`ground.py`) is built but not yet wired in.
- PDF only; the Excel estimate and curve-report readers are still fitted (sheet names, column positions).
- Only Schedule B is read by the semantic layer in the engine. Schedule A, Plan & Profile, the TCS schedule and the
  curve reports still use their fitted readers.
- Scanned (image-only) PDFs are not read.
- The local 3B model still confuses look-alike number columns (width vs length) in a few percent of cases; the
  default model (NIM) made no wrong label on the stress test.
