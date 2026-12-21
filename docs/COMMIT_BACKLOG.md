# Daily Commit Backlog — BDA

Queue of real work for this repo. A scheduled agent takes the **top unchecked item**, does it,
verifies it, and commits. Audit written 2026-10-30 from the repo contents (nothing here is guessed
from file names alone; see "What the repo contains").

## Rules

1. **Additive only.** This is submitted, graded coursework (BMSCE 23CS6PCBDA, Big Data Analytics
   lab record, Feb–Jul 2025 term as printed on the cover). Do not rewrite, re-run, reformat, rename
   or delete any lab file. Do not change any output shown in the PDFs/DOCX/PNG.
2. **One item per run.** Finish it or leave it uncommitted.
3. **Describe only what is verified.** Every README claim must come from reading the lab files.
   Image-only pages that cannot be read reliably must be described as such, not guessed.
4. **Never fabricate** results, dates, grades, or run commands the repo does not show.
5. Stage named paths only; never `git add -A` / `git add .`.
6. Conventional commit subjects; tick the item and append to the Log in the same commit.
7. Verification for these commits: confirm no lab file changed (`git diff --stat` touches only
   `README.md`, `.gitignore`, `docs/`).

## What the repo contains (verified)

Everything is a lab write-up; there is no source tree, only documents. `1WA23CS039.pdf` (35 pp,
7.7 MB) is the full submitted lab record (cover, certificate, index of 10 programs, then each
program). The other files look like the per-lab working documents the record was built from.

| Program | Topic (from the record's index) | Standalone file | Format / notes |
|---|---|---|---|
| 1 | MongoDB CRUD (Atlas + Ubuntu terminal) | `Lab 2.pdf` | text PDF, 5 pp. Filename says "2" but content is MongoDB (database `employee`, collection `employee_info`) |
| 2 | Cassandra: keyspace Employee, Employee_Info, batch insert, update, sort, collection column, TTL | `Cassandra 1 lab 2.pdf` | text PDF, 5 pp |
| 3 | Cassandra: keyspace Library, counter table, CSV export/import | `Lab 3.pdf` | image-only PDF, 3 pp (screenshots; no text layer) |
| 4–5 | HDFS commands (10+); WordCount on Hadoop | `Lab 5 HDFS and Wordcount.pdf` | text PDF, 7 pp; covers HDFS commands as well as WordCount despite the name. The record also embeds the Java driver/mapper/reducer (old `mapred` API) |
| 6 | NCDC weather: average temperature per year; mean max temperature per month | `LAB6-Avg-MeanMax-Temp.pdf` | image-only PDF, 2 pp |
| 7 | MapReduce top-10 most frequent words, sorted | `LAB7-TOPN.docx` | DOCX holding 3 screenshots, no prose |
| 8 | Scala: print 1..100 with a for loop | `LAB8-SCALA-Print(1-100).docx` | DOCX holding 2 screenshots |
| 9 | Spark RDD + flatMap word count, words with count > 4 | `LAB9.png` | spark-shell screenshot (word counts spark 6, hello 4, java 3, python 2, world 1; filter `_._2 > 4` yields `(spark,6)`) |
| 10 | Spark Streaming, text cleaning (open-ended) | `LAB10-Spark_Streaming_Program.pdf` | image-only PDF, 2 pp, titled "Spark Streaming Program (Scala)" |

Other facts: `README.md` is a single line (`# BDA`). There is no `.gitignore`, no `LICENSE`, and no
tracked junk (`.DS_Store`, duplicate files, checkpoints). The record's index links back to
`https://github.com/VIAMRSH123/BDA.git`. The record's index dates (Jan–Apr 2026) disagree with the
cover's "February 2025 – July 2025"; see D1.

## Queue

### A. Make the repo legible

- [x] **A1 — Write the real `README.md`.** Replace the one-line stub with: what the repo is
      (course, institution, submitted lab record), the 10-program table above (topic, which file
      holds it, tools used), the stack actually shown in the record (MongoDB/Atlas, Cassandra 4.1.4
      via cqlsh, Hadoop HDFS/YARN, Java MapReduce, Scala/Spark shell), and a note that the repo
      holds write-ups rather than runnable source. Re-read the record before writing so each tool
      and version named is one the documents show.
- [x] **A2 — Per-lab notes in `docs/LABS.md`.** For each program: the question set (copy the
      assignment wording from the record's index), what the submitted output demonstrates, and any
      commands/concepts it uses. Only describe image-only labs (3, 6, 10) after viewing the images.
- [ ] **A3 — Reproduction notes in `docs/RUNNING.md`.** How a reader would re-create each
      environment: the Hadoop start sequence and HDFS commands exactly as in `Lab 5 HDFS and
      Wordcount.pdf`, the WordCount/weather MapReduce class layout (WCDriver/WCMapper/WCReducer;
      package `temp`), the Cassandra `cqlsh` statements from Labs 2–3, the Spark shell session
      from `LAB9.png`. Transcribe only what the documents show; mark anything not shown as not
      stated in the submission.

### B. Hygiene

- [ ] **B1 — Add `.gitignore`** for OS/editor junk (`.DS_Store`, `Thumbs.db`, `~$*.docx` Word lock
      files, `.idea/`, `.vscode/`, `*.crc`, Hadoop `_SUCCESS`/`part-*` outputs) so future lab
      additions stay clean. Must not ignore any currently tracked file (check `git ls-files`).
- [ ] **B2 — Add the source code as text, additively.** The record prints the Java WordCount and
      weather MapReduce sources; if (and only if) they can be extracted from `1WA23CS039.pdf`
      losslessly, add them under `extracted/` with a header stating they are transcribed from the
      record and are not the graded artefact. Skip if extraction is lossy.
- [ ] **B3 — Licence/attribution note.** Record that the NCDC weather dataset is from
      `tomwhite/hadoop-book` (cited in the record's index) and give its licence only after
      checking the upstream repo; do not assume one.

### C. For VB to decide (do not act on these)

- [ ] **C1 — Filenames don't match program numbers** (`Lab 2.pdf` is program 1; `Cassandra 1 lab
      2.pdf` is program 2; `Lab 5 …` covers 4 and 5). Renaming would alter the submission, so
      this stays as a note unless VB approves.
- [ ] **C2 — Date discrepancy**: cover says Feb–Jul 2025, index dates are 2026. Probably a typo
      on the cover; not ours to change.
- [ ] **C3 — Large binary**: `1WA23CS039.pdf` is 7.7 MB. Fine for git, but flag if the repo grows.

---

## Log

Append one line per commit: `YYYY-MM-DD - <item> - <commit subject>`.

- 2026-10-30 - setup - docs: add audit-based commit backlog
- 2026-11-25 - A1 - docs: write real README for the BDA lab record
- 2026-12-21 - A2 - docs: add per-lab notes in docs/LABS.md
