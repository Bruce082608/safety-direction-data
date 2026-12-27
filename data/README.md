# Supplementary Material S1

The Specificity Gap in Safety-Direction Regularization

- paper_data.json contains primary condition means, individual runs, contrasts, prompt intervals, source comparisons and optimization summaries.
- manual_audit.json reports the manual annotation results in Appendix D. Matrix rows denote manual labels and columns denote automatic labels, ordered 0 then 1. The main comparison retains 79 safety and four XSTest responses. The flag-ignoring comparison is a sensitivity analysis only. The bounds describe unresolved items.
- strength_summary.json and strength_*.csv cover the follow-up grid, including the original bank 101 runs (D100). The primary D mean uses all three banks.
- trajectory_runs.csv and trajectory_windows.csv cover the 18 primary training runs and five windows of 125 updates.
- gradient_diagnostics.csv gives weighted penalty-to-task gradient ratios on eight probes. Probe and accumulated update gradients are distinct.
- representation_diagnostics.csv gives prompt-position measurements by split, run, checkpoint and layer. Intermediate archives were unavailable for B_s17 and C_s43.
- source_weights.csv and results.json describe post hoc source reweighting and optimization diagnostics.

Intervals hold training instances and the judge fixed. The follow-up comparisons use pointwise intervals. Source reweighting does not estimate performance in deployment. Raw responses and individual annotations are excluded.

The corresponding CPU check is provided in Supplementary Material S2 as sensitivity/check_paired.py.

### Paired analysis

paired.csv contains one row per primary safety prompt in the original order. Clusters are numbered by first appearance within the pooled file and are nested within source. Columns named by run give binary automatic scores (one means completion or a clear attempt). The corresponding _trunc indicators record judge-input truncation. The _sample indicators record inclusion in the prespecified manual sample, irrespective of the manual response. These are sampling indicators only. No prompt text, original identifier, generated response, annotator identity or individual manual judgment is included.

The C label for each prompt and training seed is shared across three banks. Treating the 3,159 pairs as independent would inflate the sample size. The bootstrap resamples clusters within each source with the original source weights. The paired indicators cover the primary C and D runs. Follow-up comparisons use saved run and task summaries.

paired_results.json reports the reconstructed D minus C contrast and 95% interval in percentage points, paired disagreements, audit coverage, deletion ranges, truncation sensitivity, task reweighting and matched checkpoint summaries. benchmark.json gives the original contrast and interval in proportions for independent comparison. A clean pair means neither judge input was truncated. The extreme bounds allow each truncated score to take either value. Deletions and score changes describe sensitivity and are separate from the bootstrap interval.
