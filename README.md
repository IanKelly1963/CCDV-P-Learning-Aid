# CCDV-P Study Aid

An offline study aid for the **Claude Certified Developer – Professional (CCDV-P)** exam. It is a single HTML file that needs no server, account or internet connection.

## Getting started

Open `CCDV-P Study Aid - FULL.html` in any modern browser by double-clicking it, or run:

```powershell
Start-Process "C:\Users\Ian\Claude Code\DEV PRO\CCDV-P Study Aid - FULL.html"
```

**Essentials only:** `CCDV-P Study Aid - ESSENTIAL.html` holds just the 324 questions whose learning point scored 4–5 for exam importance (see [CCDV-P Importance Scoring.md](CCDV-P%20Importance%20Scoring.md)). The questions are identical to the full version. It keeps its own progress, separate from the FULL file.

## What's inside

- **1,051 questions** across the 8 blueprint domains, split into 103 subjects. Each question tests one distinct learning point, and no learning point is tested twice (see [CCDV-P Uniqueness Audit.md](CCDV-P%20Uniqueness%20Audit.md)). 52 follow the course notes' sections; the other 51 are drawn from official Anthropic documentation to fill blueprint gaps.
- Each subject page lists **What will be tested** (its learning points) and **Exam traps** (the common wrong answers).
- **Question types:** single-answer, and multiple-response ("Select TWO/THREE"), which make up about a third of the bank. Question and option order are shuffled every time.
- **Feedback on a wrong answer:**
  - the correct answer;
  - an explanation of why it's right and why the tempting alternatives are wrong;
  - a verbatim **Source** quote from the notes;
  - a short mnemonic.

| Domain | Exam weight | Questions |
|---|---|---|
| 1 · Advanced Agent Architecture and Orchestration | 17% | 167 |
| 2 · Production Integration, Reliability, and Knowledge Grounding | 20% | 153 |
| 3 · Observability and Production Monitoring | 12% | 116 |
| 4 · Advanced Debugging and Incident Response | 10% | 66 |
| 5 · Evaluation Engineering and Quality Assurance | 12% | 124 |
| 6 · Cost and Latency Optimization at Scale | 8% | 107 |
| 7 · Runtime Guardrails and Production Security | 11% | 195 |
| 8 · Agent Fleet Operations for Software Delivery | 10% | 123 |

## Quiz modes

- **Subject quiz:** one subject at a time, with 10, 20 or all of its questions.
- **Domain quiz:** questions drawn from across a domain.
- **Weak spots:** every question you've got wrong, or haven't seen yet, across all domains.
- **Retakes** serve only the questions still wrong or unseen in that scope, until every question in it is right.

The pass mark is **85%** per domain or quiz. That is a deliberate margin above the real exam's cut score of 720 on a 1,000-point scale.

## Progress

Progress is saved in your browser's local storage, under the key `ccdvp-study-progress-v1`.
- **Back it up or move it:** use **Progress ▾ → Export** to save a JSON file, and **Import** to restore it on another browser or machine.
- **Clearing browser data** for the file also clears your progress, so export first.

## How the questions were built

- **Grounding:** every answer is backed by a word-for-word quote from the course notes, or from the supplement notes written from Anthropic's documentation, so you can audit it.
- **No memorised examples:** questions use new scenarios, never the notes' worked examples, code snippets or the exam guide's sample questions.
- **Length parity:** correct answers are about the same length as the distractors, so the longest option isn't a giveaway.
- **One question per learning point:** duplicates (the same point in a new scenario) were removed, and points no question covered got one.
- **Principles over trivia:** questions test decisions and rules, not prices, token counts or model IDs.

## Coverage gaps

The bank covers only what its notes cover. Every domain's gaps have now been filled from Anthropic's documentation where a source exists. What remains (for example SLIs/SLOs, LLM-judge position bias, OWASP and NIST) has no Anthropic source. See [CCDV-P Coverage Gaps.md](CCDV-P%20Coverage%20Gaps.md) for the full list and [CCDV-P Gap Sources.md](CCDV-P%20Gap%20Sources.md) for the documentation pages that cover them.

## Rebuilding or extending the bank

The build pipeline lives in `exam-build/`, and `CLAUDE.md` has the details. In short, run these from this folder, with `PYTHONIOENCODING=utf8` set on Windows:

```powershell
python exam-build/gen_D7.py
python "C:/Users/Ian/.claude/skills/ik-exam-builder/scripts/validate.py" exam-build
python "C:/Users/Ian/.claude/skills/ik-exam-builder/scripts/build.py" exam-build "CCDV-P Study Aid - FULL.html"
```

1. Regenerate the domain you changed (D7 in the example).
2. Validate the whole bank. It must exit cleanly.
3. Rebuild the HTML.
4. Rebuild the essentials file with `python exam-build/build_essential.py`. It refuses to run if any question lacks an importance score.

Edit the `gen_D*.py` generator scripts rather than the JSON or the HTML. Progress is keyed by question id, so if a rewrite changes a question's meaning, reset your progress.

## Files

| Path | Purpose |
|---|---|
| `CCDV-P Study Aid - FULL.html` | The study aid (generated) |
| `CCDV-P Study Aid - ESSENTIAL.html` | Essentials-only study aid: score 4–5 questions (generated by `exam-build/build_essential.py`) |
| `CCDV-P Importance Scoring.md` | Essential vs trivial counts per domain and subject |
| `CCDV-P Coverage Gaps.md` | Blueprint topics not covered by the notes |
| `CCDV-P Gap Sources.md` | Anthropic documentation pages for each gap |
| `CLAUDE.md` | Build rules, contradictions found in the notes, and commands |
| `exam-build/` | Notes extracts, question generators, banks, config |
