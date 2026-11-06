# LLM Watermark Lab

A research lab that generates statistical watermarks in text with its own keys, then measures and detects them, reporting every result with its method, tokenizer, threshold, and false-positive estimate, and never as a single "AI percentage".

简体中文: 用自有密钥生成并测量、检测大语言模型文本中的统计水印的研究实验室;每项结果都附带方法、分词器、阈值和误报估计,不给出笼统的“AI 百分比”。

繁體中文: 以自有金鑰產生並量測、偵測大型語言模型文字中的統計浮水印的研究實驗室;每項結果都附有方法、分詞器、門檻與誤報估計,不提供籠統的「AI 百分比」。

## At a glance

| | |
|---|---|
| What it is | A laboratory for measuring and detecting statistical watermarks in large language model text: keyed detectors, blind hypothesis tests, calibration statistics, and survival measurements for watermarks the lab generated itself |
| Language | Python 3.12 or later, with an optional Rust core (PyO3 and maturin) for keyed primitives and blind detection |
| Tests | 679 passed, 8 skipped (Python); 20 passed (Rust); both run on 2026-11-06, with the skips explained on [Evidence](Evidence) |
| Status | Research lab. The KGW mechanics match the original authors' code on a bounded profile; no detector is calibrated or promoted, and every OCR reading returns `inconclusive` by design |
| Licence | Apache License 2.0 |

## Scope

This project measures and detects. It ships no tooling for removing watermarks or evading detection. The transformations in `src/watermark_lab/attacks/` exist to measure how much of a watermark survives ordinary edits, and they apply only to watermarks that this lab generated with keys held here.

## Why it matters

A positive result from a watermark detector says that a compatible mark is present, and it says nothing else. Reading more into it, that a named company wrote the text or that a person did not, is the error that turns a statistical instrument into an accusation, because the test depends on a secret key, a tokenizer, a minimum length, and a threshold whose false-positive rate someone has to measure.

The lab exists to do that measuring in the open. It produces watermarked text and matched clean controls under its own keys, runs several detectors separately, and records what survives printing, scanning, and text recognition. Where the data cannot support a claim, the software says `inconclusive` and states why, so that a reader sees the limit of the evidence before the number.

The design comes from two manuscripts written in August 2026, linked below. They are design and evidence drafts, and by their own statement the empirical validation of the application was pending at the date of the papers, August 14, 2026. The measurements reported here came afterward, on 2026-08-30 and 2026-08-31, they are pilots, and none is a calibrated detection claim.

## Skills shown

- Statistical design for detection: exact one-sided Clopper-Pearson bounds, cluster-aware false-positive estimates, multiplicity control for parameter sweeps, and worst-group rates.
- Reproducible research engineering: a pinned model revision, hashed tokenizer files and weights, frozen preregistration, and a gate report for each validation step.
- Differential testing against reference code, with zero mismatches in 10,000 green-list cases.
- Python with a Rust core, and a test run on each side.
- Measurement pipelines: print-scan-OCR round trips, locale comparison, and a hidden-Unicode and document-container scanner.
- Honest reporting: results labeled non-promotable, with the reason on the page.

## Results

Every figure comes from `project/artifacts/`, from a pinned GPT-2 model at revision `607a30d7`, run offline with matched unwatermarked controls. None is a calibrated detection claim.

| Finding | Number | Caveat |
|---|---|---|
| A statistical watermark survives print-scan-OCR where container-bound channels do not | 4 of 4 scorable cells kept a mean of 88% of the clean z-score; zero-width and whitespace channels survived in 0 of 5 cells | One generated text of 188 tokens, one seed, one OCR engine; a fifth cell dropped out |
| OCR damage depends on locale | Median token-to-character ratio of 12.0 for `en` and 0.92 for `zh-Hant-TW` | Synthetic corpora, one degradation level, one engine |
| The default recognizer contaminates Traditional Chinese | Simplified-form contamination in 6 of 12 readings | Same pilot |
| KGW mechanics match the authors' code | 0 mismatches in 10,000 green-list cases, 1,000 token-score cases, and 6 raw-text cases | One exact source and runtime profile; mechanics only |
| The pilot OCR calibration cannot support a low false-positive claim | 23 scorable clusters give a tightest 95% bound of 19%, against a 0.1% target that needs 2,995 independent negatives | Hence `inconclusive` for every OCR reading |

## Pages

- [Getting Started](Getting-Started): install, a first creation and detection, and what the output means.
- [How It Works](How-It-Works): architecture and one run followed through.
- [Evidence](Evidence): tests, measurements, and known failures.
- [Design Decisions](Design-Decisions): six choices and what would change them.
- [Limits and Next Steps](Limits-and-Next-Steps): what the lab does not show.

The two papers are in the companion repository, [papers](https://github.com/dboles99/papers).
