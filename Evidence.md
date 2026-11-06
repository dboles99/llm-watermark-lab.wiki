# Evidence

The evidence here falls into three layers that carry different weights: tests of the code, a differential check of the KGW mechanics against the original authors' implementation, and a small set of pilot measurements on a pinned model. The papers behind the design, dated August 14, 2026, say that empirical validation of the application was pending at that date, and the layers below are what exists since; none of them amounts to a calibrated detection claim, and each artifact says so in a `promotion_status` field.

## Tests

Both suites ran on 2026-11-06 in an environment built from the repository's lockfile (Python 3.14.4), with the Rust extension compiled from `crates/watermark-core`. The build output went to a directory outside the repository.

```text
$ pytest
679 passed, 8 skipped in 416.66s (0:06:56)

$ cargo test --workspace --locked
test result: ok. 20 passed; 0 failed; 0 ignored
```

The Python suite has 40 unit test files, 8 integration files, a stego test file, and a blind-detection file. Integration tests drive the CLI and the GUI. The eight skips all come from optional runtimes that the recorded machine did not have:

| Skips | Reason |
|---|---|
| 1 in `test_real_generate.py` | Real generation requires `torch` |
| 4 in `test_kgw_author_compat.py`, 1 in `test_scientific_detect.py` | The pinned PyTorch runtime for the authors' KGW source is not installed |
| 2 in `test_statistical_survival.py` | Require RapidOCR and the pinned GPT-2 weights |

A first run without the Rust extension ended in `5 failed, 674 passed, 8 skipped`, and all five failures were `No module named 'watermark_core'` in the blind-detection tests. The install instructions therefore treat the extension as required.

Because the skipped tests are the ones that compare against the authors' code, the parity numbers below were not reproduced for this wiki. They come from the recorded gate report, `project/artifacts/scientific-validation/kgw-author-parity/step-01-greenlist/gate-report.json`, and from the repository's own statement of them.

## Layer 1: KGW mechanics against the authors' code

The compatibility backend reproduces the ordered `simple_1` green list and the token-score semantics of one exact source and runtime profile: a pinned upstream commit, hashed source files, PyTorch 2.13.0 on CPU, Windows AMD64, additive PRF, context width 1, and hash key 15485863. A differential script verifies the source digests before importing anything. The recorded gate report lists four passed checks and these counts:

| Comparison | Cases | Mismatches |
|---|---|---|
| Randomized ordered green lists | 10,000 | 0 |
| Complete token-score cases | 1,000 | 0 |
| Raw text through the pinned GPT-2 tokenizer | 6 (3 English, 3 Traditional Chinese) | 0 |

The report's own disposition is that the named profile "passes its bounded parity gate"; `promotion_eligible` and `deployment_ready` are both false. Any change to the runtime creates a different profile, and the backend refuses a mismatch instead of substituting another random number generator.

## Layer 2: pilot measurements

All from a pinned GPT-2 model at revision `607a30d7`, offline, with matched unwatermarked controls.

| Artifact | Question | Result | What limits it |
|---|---|---|---|
| `ocr-survival/2026-08-30` | Does a token-choice watermark survive print-scan-OCR? | 4 of 4 scorable cells kept a mean of 88% of the clean z-score; zero-width and whitespace channels survived in 0 of 5 cells | One text of 188 tokens, one seed, one engine; the fifth cell dropped out and returned no score |
| `ocr-locale/2026-08-31` | Does OCR damage depend on locale? | Median token-to-character ratio 12.0 for `en` and 0.92 for `zh-Hant-TW`; Simplified-form contamination in 6 of 12 Traditional Chinese readings | Synthetic corpora, one degradation level, one engine, a descriptive margin and no hypothesis test |
| `ocr-calibration/2026-08-31` | Can the pilot support a low false-positive claim? | No: 24 clusters, 23 scorable, 1 false positive, a tightest attainable 95% bound of 0.1902 against a target of 0.001 | Synthetic negatives; status stays `draft` until a licensed corpus is measured |
| `scientific-validation/kgw-calibration-phase1` | Does the calibration pipeline run to its frozen preregistration? | 0 of 40 false-positive clusters in each of two locales, exact upper bound 0.0722 | Synthetic corpora; positives were forced-green token sequences; three recorded deviations from the preregistration |

The arithmetic behind the third row is checkable. One false positive in 23 scorable clusters gives an exact one-sided 95% upper bound of 0.1902, and the function `minimum_zero_event_sample_size(0.001, 0.95)` returns 2,995, which is how many independent negative units a zero-event result would need before the bound reached 0.1%. The pilot has 23. The software therefore returns `inconclusive` for every OCR reading, and the artifact's `target_attainable` field is `false`.

## Known failures and gaps

- No detector has a frozen calibration on real text, so `estimated_fpr` is `null` in every CLI result. The decision threshold of 4.0 in the examples is a user setting and is not a calibrated operating point.
- The parity gate covers token IDs and six fixed raw-text strings. The repository lists randomized raw-text parity, generation-time logits parity, and a blind clean-room rerun as gates not yet passed.
- The MCmark-inspired and MirrorMark-inspired adapters report as `experimental specification` in `watermark-lab capabilities`. They are independent research implementations and make no claim of compatibility with any proprietary system.
- The `paraphrase` transformation in the survival catalog is a stub that combines substitution and deletion; a real paraphrase step is described as future work and would fall under the same authorization rules.
- The OCR artifacts record RapidOCR 1.2.3, while the environment built from the lockfile on 2026-11-06 reports 1.4.4 with different model files. The profile fingerprint exists to catch exactly this drift, and a rerun would need the original engine version to reproduce the 2026-08-30 numbers.

## Check it yourself in 5 minutes

```bash
git clone https://github.com/dboles99/llm-watermark-lab.git && cd llm-watermark-lab
pip install -e ".[dev,ocr]" ./crates/watermark-core
watermark-lab capabilities
watermark-lab create --prompt "Explain the water cycle." --disclosure
watermark-lab detect --input "The quick brown fox jumps over the lazy dog." --method kgw --key-id test-kgw-v1 --threshold 4.0   # inconclusive, under 30 tokens
python -c "from watermark_lab.statistics import minimum_zero_event_sample_size as m; print(m(0.001, 0.95))"   # 2995
python -c "from watermark_lab.statistics import clopper_pearson_upper_bound as c; print(round(c(1, 23), 4))"   # 0.1902
cargo test --workspace --locked                    # 20 passed
pytest tests/unit/test_calibration_statistics.py   # the exact-bound primitives
```

The full `pytest` run takes about seven minutes. The two one-line Python checks reproduce the numbers in the calibration row from the repository's own functions, and the artifacts they describe are plain JSON in `project/artifacts/`.
