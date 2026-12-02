# CCDV-P Learning Aid

An offline study aid for the **Claude Certified Developer – Professional (CCDV-P)** exam. It is a single HTML file that needs no server, account or internet connection.

> This is an independent study aid, not an official exam resource. It is not affiliated with or endorsed by Anthropic.

## Which file to use

**Use `CCDV-P Study Aid - MASTER.html`.** It holds every question, and a **Question set** filter at the top of its home page chooses what you study:

| Question set | Questions | Use it for |
|---|---|---|
| **ESSENTIAL** (the default) | 324 | Only the learning points most likely to decide an exam question |
| **FULL** | 1,051 | Complete coverage of every learning point |

ESSENTIAL holds exactly the same questions as FULL, filtered to those scoring 4 or 5 on the importance scale described below. Subjects with no such question are hidden. Each set keeps its own progress, so you can switch between them freely.

`CCDV-P Study Aid - FULL.html` and `CCDV-P Study Aid - ESSENTIAL.html` are the earlier single-set versions, kept for anyone already using them. Their progress carries over to the matching set in MASTER (see [Progress](#progress)).

## Getting started

1. Download `CCDV-P Study Aid - MASTER.html`: open it in the file list above and choose **Download raw file**. Alternatively, download the whole repository with **Code → Download ZIP**.
2. Open the file in any modern browser by double-clicking it.
3. Pick a question set at the top of the home page. The file remembers your choice.

GitHub shows HTML files as source code, so the app only works once it is downloaded and opened locally.

## What's inside

- **Domains and subjects:** questions cover the 8 exam blueprint domains, split into subjects. Each subject page lists **What will be tested** (its learning points) and **Exam traps** (the common wrong answers).
- **Question types:** single-answer, and multiple-response ("Select TWO/THREE"). Question and option order are shuffled every time.
- **Feedback on a wrong answer:**
  - the correct answer;
  - an explanation of why it's right and why the tempting alternatives are wrong;
  - a verbatim **Source** quote from the study notes it is based on;
  - a short mnemonic.

| Domain | Exam weight | FULL | ESSENTIAL |
|---|---|---|---|
| 1 · Advanced Agent Architecture and Orchestration | 17% | 167 | 65 |
| 2 · Production Integration, Reliability, and Knowledge Grounding | 20% | 153 | 46 |
| 3 · Observability and Production Monitoring | 12% | 116 | 30 |
| 4 · Advanced Debugging and Incident Response | 10% | 66 | 15 |
| 5 · Evaluation Engineering and Quality Assurance | 12% | 124 | 49 |
| 6 · Cost and Latency Optimization at Scale | 8% | 107 | 30 |
| 7 · Runtime Guardrails and Production Security | 11% | 195 | 48 |
| 8 · Agent Fleet Operations for Software Delivery | 10% | 123 | 41 |
| **Total** | | **1,051** | **324** |

## Quiz modes

- **Subject quiz:** one subject at a time, with 10, 20 or all of its questions.
- **Domain quiz:** questions drawn from across a domain.
- **Weak spots:** every question you've got wrong, or haven't seen yet, across all domains.
- **Retakes:** a retake serves only the questions still wrong or unseen in that scope, until every question in it is right.

The pass mark is **85%** per domain or quiz. That is a deliberate margin above the real exam's cut score of 720 on a 1,000-point scale.

## Progress

Progress is saved in your browser's local storage, separately for each question set. Answers, weak spots, quiz history and resets in one set never change the other, even for a question that's in both.
- **Back it up or move it:** use **Progress ▾ → Export** to save the selected set's progress as `CCDV-P-ESSENTIAL-progress-<date>.json` or `CCDV-P-FULL-progress-<date>.json`. Use **Import** to restore it on another browser or machine. An import always goes back into the set it came from, switching to that set if needed.
- **Coming from the FULL or ESSENTIAL file:** MASTER reads the same saved progress, so in Chrome or Edge your progress appears in the matching set straight away. If it doesn't (for example in Firefox), export from the old file and import into MASTER.
- **Clearing browser data** also clears your progress, so export first.

## How the questions were built

- **Grounding:** every answer is backed by a word-for-word quote from the study notes, so you can check it. Notes on topics the course material didn't cover were written from Anthropic's public documentation.
- **One question per learning point:** each question tests one distinct learning point, and no learning point is tested twice.
- **New scenarios:** questions never reuse worked examples, code snippets or the exam guide's sample questions, so you can't pass by recognising a memorised scenario.
- **Length parity:** correct answers are about the same length as the distractors, so the longest option isn't a giveaway.
- **Principles over trivia:** questions test decisions and rules, not prices, token counts or model IDs.

## Importance scoring (ESSENTIAL set)

Every learning point was scored 1–5 on one question: *if a candidate didn't know this, how likely is it to cost them an exam question, and how many scenarios would it decide?*

| Score | Meaning |
|---|---|
| 5 | A core principle or decision rule at the heart of a blueprint skill |
| 4 | An important decision rule, failure mode, trade-off or diagnostic step that applies across situations |
| 3 | Useful but narrow: how one feature behaves in one situation |
| 2 | A product detail: a setting, field or command name, or a feature quirk |
| 1 | An isolated fact with almost no decision content |

The ESSENTIAL set contains the questions scoring 4 or 5. Subjects with no such question are left out of it.

## Known gaps

The questions cover only what the study notes cover. A few blueprint topics have no source material in the notes or in Anthropic's documentation, so they aren't tested: for example SLIs and SLOs, LLM-judge position bias, and OWASP and NIST guidance.
