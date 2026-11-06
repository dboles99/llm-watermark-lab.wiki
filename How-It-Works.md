# How It Works

The architecture follows one commitment: a number means only as much as the record of how the run produced it, so every run freezes its inputs, method, tokenizer, key identifier, threshold, and software version before it scores anything, and every method runs on its own. The result is a modular Python application, with a narrow Rust core for the keyed primitives, in which no stage can quietly change what an earlier stage decided.

## Architecture

```mermaid
flowchart TD
    A[Intake: text, DOCX, PDF, or OCR of a scan] --> B[Normalize and hash]
    B --> C[Run manifest: method, tokenizer, key ID, threshold, seed, version]
    C --> D1[Keyed detector<br/>KGW reference path]
    C --> D2[Research adapters<br/>MCmark-inspired, MirrorMark-inspired]
    C --> D3[Blind tests<br/>seven candidate hypothesis tests]
    C --> D4[Unknown-pattern scan<br/>hidden Unicode, whitespace, container anomalies]
    T[Transformation lab<br/>measures survival of marks this lab generated] --> C
    D1 --> E[Calibration and decision policy]
    D2 --> E
    D3 --> E
    D4 --> F[Finding with no attribution claim]
    E --> G[verified compatible watermark / not detected / inconclusive]
    G --> H[(Run record with hashes)]
    F --> H
    M[Simulated provider for development] -.-> C
```

## The main parts

| Part | Where | What it does |
|---|---|---|
| Keyed detection | `src/watermark_lab/adapters/`, `run_engine/` | A KGW reference path that scores the green-list count for a given key, tokenizer, and context width; `kgw_author.py` is the compatibility backend pinned to the original authors' code |
| Blind detection | `src/watermark_lab/blind_detection/` | Seven candidate tests: parameter sweep, cross-document variance ratio, perturbation invariance, entropy-conditioned test, reference-corpus two-sample test, embedding-space cluster anomaly, and length-stratified meta-analysis. Each is a hypothesis test and none attributes authorship |
| Statistics | `src/watermark_lab/statistics/` | Empirical nulls, exact Clopper-Pearson bounds, multiplicity control, goodness of fit, and calibration manifests |
| Survival | `src/watermark_lab/ocr/`, `attacks/` | Controlled transformations and print-scan-OCR round trips applied to watermarks that this lab generated, reported as survival curves |
| Unknown patterns | `src/watermark_lab/forensics/` | Scans for zero-width characters, bidirectional controls, normalization differences, and document-container anomalies, reported without a claim about origin |
| Storage | `src/watermark_lab/storage/` | SQLite repository and hashing; the compose file also defines a PostgreSQL service |
| Rust core | `crates/watermark-core/` | Keyed pseudorandom primitives and blind-detection hot paths, exposed to Python through PyO3 |
| Simulated provider | `mock-server/`, `testing/mock_provider.py` | A deterministic stand-in that labels itself as simulated, so that development of intake, jobs, and reports needs no real provider |
| Schemas | `schemas/` | Versioned JSON schemas for manifests, gate reports, and the literature ledger |
| Evidence | `project/artifacts/`, `research/` | The measured artifacts behind the results, and a ledger of admitted literature |

The interface is a Typer CLI (`watermark-lab`) and a PySide6 desktop GUI (`watermark-lab-gui`). Statistical calculation stays in local, deterministic Python and Rust; language models, where they appear at all, generate text for the lab to measure and do not make decisions.

## Decision language

The reporting layer allows three decision strings for a keyed detection: `verified compatible watermark`, `not detected`, and `inconclusive`. A keyless statistical finding is a separate category, reported as a signal under matched controls and never as verification. The lab does not output "human-written", because failing to find a mark cannot establish that, and it does not collapse results from different methods into one score, because a KGW z-score, a variance ratio, and a perturbation statistic measure different things.

## One real example: does a watermark survive a scan?

The question asked of `project/artifacts/ocr-survival/2026-08-30/` was whether a statistical watermark, which lives in token choice, survives a print-scan-OCR round trip that destroys every channel bound to the file. The run proceeded in six steps.

1. **Generate.** A pinned GPT-2 model (revision `607a30d7`, weights hashed) generated 180 new tokens with the KGW authors' default configuration: green-list ratio 0.25, bias 2.0, hash key 15485863, context width 1, seed 11. The reference text scored a z of 9.67 over 188 tokens.
2. **Embed the comparison channels.** The run embeds zero-width characters and whitespace patterns in the same cover, because these channels bind to the file container and give the statistical channel a comparison on identical input.
3. **Render and degrade.** The text was set in a page image at 300 dpi and degraded in five ways: clean, JPEG at severity 0.6, downsampling at 0.5, noise at 0.5, and a paper texture at 0.5.
4. **Recognize.** A fixed RapidOCR profile, version 1.2.3, read each image, with the model files hashed into the record.
5. **Re-score.** The recovered text was tokenized again and scored with the same key.
6. **Compare.** The record reports the share of the clean z-score that remained.

The four scorable cells retained 86%, 88%, 90%, and 90% of the score, a mean of 88%, while the zero-width and whitespace channels survived in none of the five cells. The fifth cell, the clean render, recovered 167 tokens against 188 and returned no score; the lab marks it `detection_dropout` and states that it "measures a detection failure rather than watermark degradation". The artifact is also labeled `NON-PROMOTABLE`, because no calibration null is frozen for this engine, locale, and degradation level, so a surviving score is evidence about signal degradation and implies no false-positive rate.

Two details of the record carry the design. Each cell lists a `predicted_corruption` beside the observed score, which in these cells equals twice the token error because a context width of 1 lets one wrong token corrupt the green-list lookup of the next. And every cell repeats a warning that the bundled recognizer models are trained mainly on Simplified Chinese and Latin script, so the Traditional Chinese accuracy is unmeasured and must not be assumed.
