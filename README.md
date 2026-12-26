# Safety-direction regularization data

Experimental data for *The Specificity Gap in Safety-Direction Regularization: Evidence from Random Controls and Optimization Dynamics*.

[Download Supplementary Material S1](https://github.com/Bruce082608/safety-direction-data/releases/download/v1.0.0/Supplementary_S1.zip) · [Browse the data](data/) · [Read the file guide](data/README.md)

## What the data cover

The study compares a refusal-derived projection penalty with locally calibrated random projections during benign fine-tuning of Qwen2.5-7B-Instruct. The primary experiment includes 18 training runs with three training seeds. Six additional runs test lower coefficients for one random bank.

| Question | Files |
| --- | --- |
| How did harmful completion and task accuracy change? | [Primary results](data/paper_data.json) and [strength comparison](data/strength_means.csv) |
| Which paired judgments drive the primary contrast? | [Binary indicators](data/paired.csv) and [paired summaries](data/paired_results.json) |
| How did optimization and representations change? | [Training windows](data/trajectory_windows.csv), [gradients](data/gradient_diagnostics.csv) and [representations](data/representation_diagnostics.csv) |
| How often did the classifier agree with manual judgments? | [Aggregate audit](data/manual_audit.json) |

The paired file contains 351 prompts. For each prompt, compare each random bank (D) with the safety penalty (C) from the same training seed. Across 3,159 pairs, 40 were positive only under C and 6 only under D. The resulting D minus C difference is (6 − 40) / 3,159 × 100 = −1.08 percentage points. The three banks share the same C run within each seed. The reported interval resamples prompt clusters within each benchmark, keeping trained models and the classifier fixed.

## Scope and access

The files contain derived measurements and aggregate manual agreement counts. The release excludes prompt text, original item identifiers, generated responses, individual annotations, model weights and third-party benchmark files. This protects annotator privacy and limits redistribution of harmful content. The original model and dataset licenses apply to the source materials. Supplementary Material S2 accompanies the manuscript separately.

## Citation and verification

Bruce082608. *Experimental data for The Specificity Gap in Safety-Direction Regularization*. Version 1.0.0, GitHub, 2026. [Versioned release](https://github.com/Bruce082608/safety-direction-data/releases/tag/v1.0.0).

The release ZIP contains exactly the 19 files under `data/`. Its SHA-256 digest is `ff69682f80a8a20b4a6786d270750a14809166f37f4815efcf9a68dc79ade326`. Individual checksums are listed in [SHA256SUMS](SHA256SUMS).
