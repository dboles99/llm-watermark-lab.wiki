# Limits and Next Steps

The lab shows that its statistical machinery runs, that its KGW mechanics agree with the original authors' code on a bounded profile, and that a token-choice watermark kept most of its z-score through one print-scan-OCR pilot. It does not show that any detector is calibrated, that any result transfers to real text or other models, or that a provider's watermark can be verified, and the limits below mark where each of those claims would have to be earned.

## Limits

**Empirical validation is incomplete.** The two papers describing the design, dated August 14, 2026, state that empirical validation of the application was pending. The artifacts dated 2026-08-30 and 2026-08-31 are pilots, and each is labeled non-promotable. No detector has a frozen calibration on real text, so every CLI result carries `estimated_fpr: null`.

**The pilots are small.** The survival result rests on one generated text of 188 tokens, one seed, one recognizer, and four scorable cells. The locale comparison uses synthetic corpora at one degradation level. The calibration pilot has 23 scorable clusters, which cannot bound a false-positive rate below 19%, and its positives in the earlier preregistered study were forced-green token sequences and not real model text.

**One model and one language pair.** The measurements use GPT-2, an English baseline, and its ability to encode Traditional Chinese bytes is no evidence that it writes Traditional Chinese well. Other models, tokenizers, and languages need their own calibration.

**Parity is bounded.** Agreement with the authors' code holds for one commit, one PyTorch build, one operating system, and token-ID mode, plus six fixed raw-text strings. The tests that exercise it skipped on the machine used for this wiki, so the counts rest on the recorded gate report.

**The research adapters are specifications.** The MCmark-inspired and MirrorMark-inspired adapters are labeled `experimental specification`. They are independent implementations of published ideas, and the lab makes no claim that they agree with the original methods, still less with any provider's system.

**No provider verification.** Only that provider's own compatible detector can verify a provider's mark, and the lab reports `unsupported` for it. A keyless statistical signal is never presented as verification, and a language model's opinion is never treated as evidence of a mark.

**Interpretation limits.** A positive result indicates a compatible mark and not authorship, since a text can acquire a mark during legitimate processing such as proofreading or translation. A negative result does not establish that text is human-written. The lab is not a tool for grading, hiring, or discipline, and its threat model prohibits such use.

**Environment drift.** The recorded OCR numbers used RapidOCR 1.2.3, and a fresh environment from the lockfile installs 1.4.4, so the 2026-08-30 results would need the original engine to reproduce exactly.

**Stubs.** The `paraphrase` transformation is a placeholder, and the real-model generation path needs `torch` and locally held weights that the lab never downloads.

## Next steps

The sequence below follows the gates that the repository itself lists, and none of it carries a date.

1. Finish the KGW parity gates: randomized raw-text parity with the authors' optional normalizer, generation-time logits parity on a pinned model, and a blind clean-room rerun.
2. Build separate frozen calibration corpora for English and Traditional Chinese from licensed or public-domain text, with enough independent negative units (2,995 for a 0.1% bound at 95% confidence) and cluster-aware inference.
3. Repeat the survival measurements over many generated texts, seeds, recognizers, and degradation levels, so that the 88% figure becomes a distribution with an interval.
4. Archive the recognizer assets with each artifact, so that a profile can be restored and not only detected as different.
5. Reproduce the MCmark and MirrorMark methods against their papers' equations with golden vectors and an independent audit, before any claim of compatibility.
6. Promote a detector only after its calibration, parity, and rerun gates pass, and state the promotion in the gate report, not in prose.
