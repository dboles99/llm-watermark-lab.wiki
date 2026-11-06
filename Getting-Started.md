# Getting Started

The lab runs entirely offline. Its first run uses a simulated provider built into the package, so the run needs no account, key, network connection, or model download, and the real-model path stays opt-in and separate.

## What it needs

| Need | For | Notes |
|---|---|---|
| Python 3.12 or later | everything | The recorded run used 3.14.4 under the lockfile |
| Rust toolchain and `maturin` | the `watermark-core` extension | Required for the blind-detection tests; without it 5 tests fail with `No module named 'watermark_core'` |
| `torch` and `transformers` | real-model generation (`generation` extra) | Optional; the lab never downloads weights, and refuses a directory that lacks them |
| A recognizer such as RapidOCR | OCR measurements (`ocr` extra) | Optional; offline, no system binary |
| Docker | the mock provider and PostgreSQL in `docker-compose.yml` | Optional; the CLI examples below do not use it |

## Install

```bash
git clone https://github.com/dboles99/llm-watermark-lab.git
cd llm-watermark-lab
pip install -e ".[dev,ocr]" ./crates/watermark-core
```

The repository also ships a `uv.lock`, and the recorded run used it:

```bash
uv sync --frozen --extra dev --extra ocr
uv pip install ./crates/watermark-core
```

## First run: what the lab can do

```bash
watermark-lab capabilities
```

```text
kgw: experimental
mcmark-inspired: experimental specification
mirrormark-inspired: experimental specification
anthropic/claude-style: unsupported without an official compatible detector
```

The last line is a statement of scope and not a feature list: only that provider's own detector can verify a provider's mark, and the lab does not pretend otherwise.

## Second run: create a watermarked sample and verify it

```bash
watermark-lab create --prompt "Explain the water cycle." --disclosure --max-new-tokens 80
```

The `mock` profile is a deterministic simulated provider, and its "text" is a string of integer token IDs, which is enough to exercise the statistics and nothing more. The relevant part of the real output on 2026-11-06 was:

```json
{
  "status": "completed",
  "model_profile": { "profile_id": "mock", "provider": "mock_local", "model": "kgw-test", "simulated": true },
  "method_id": "kgw",
  "key_id": "test-kgw-v1",
  "self_verification": {
    "decision": "verified compatible watermark",
    "score": 9.158934214708996,
    "p_value": 0.0,
    "token_count": 79,
    "estimated_fpr": null,
    "scoring_variant": "naive-binomial-uncalibrated",
    "warnings": ["estimated_fpr is null; calibration corpus not built (blocked-pending-corpus)"]
  }
}
```

Two things in that block matter more than the score. The decision is `verified compatible watermark` only because the lab holds the key that made the sample, and `estimated_fpr` is `null` because no calibration corpus has been built for this method, so the result carries no false-positive claim.

## Third run: detect, and see an honest refusal

Save the generated text to `sample.txt` and run the keyed detector over it, then over a short clean sentence:

```bash
watermark-lab detect --input sample.txt --method kgw --key-id test-kgw-v1 --threshold 4.0
watermark-lab detect --input "The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog again." --method kgw --key-id test-kgw-v1 --threshold 4.0
```

The first returns `"decision": "verified compatible watermark"` with a score of 9.16 over 79 tokens. The second, taken from a real run, returns this:

```text
"decision": "inconclusive",
"score": -0.2721655269759087,
"p_value": 0.6072526264408229,
"token_count": 18,
"warnings": [
  "token_count below 30; reported as inconclusive",
  "estimated_fpr is null; calibration corpus not built (blocked-pending-corpus)"
]
```

Eighteen tokens are too few for the statistic to mean anything, so the lab says `inconclusive` instead of `not detected`, and it names the reason. The decision strings are a closed set (`verified compatible watermark`, `not detected`, `inconclusive`), and none of them says "human-written", because a failure to detect cannot establish that.

## Other commands

```bash
watermark-lab runs                 # list recorded runs
watermark-lab ocr-engines          # recognizer profile and asset hashes
watermark-lab generation-environment   # reports whether torch and transformers are present
watermark-lab ocr-survival sample.txt  # print-scan-OCR round trip on a sample (not run for this wiki)
```

On the recorded machine `generation-environment` returned `"ready": false, "missing": "torch"`, which is the expected result without the `generation` extra.

## Run the tests

```bash
pytest
cargo test --workspace --locked
python scripts/validate_repository.py --skip-notebooks
```

The counts from the recorded run are on the [Evidence](Evidence) page. `validate_repository.py` was not run for this wiki.
