# GLM and kinematics review · 28 December 2026

[Book source on Overleaf](https://www.overleaf.com/project/6b2f8f5990926d1e63d099e0) · [Checked English proof](../GLM_revision_20261228/From_Zero_to_Neuro.pdf) · [中文校样](../GLM_revision_20261228/从零开始，读懂神经元.pdf)

## What the original book already taught

The review used the 234-page English PDF in this folder. Printed page numbers exclude eight front pages. The two-marker simulation makes the most important conceptual point. A direction with a small range of movement can carry most of the variation in the neuron's log rate. The variance of the movement and the accuracy of the spike prediction need separate measurements.

| Earlier lesson | Printed page | PDF page | Keep |
|---|---:|---:|---|
| §§5.16–5.19 | 114–117 | 122–125 | How penalties affect correlated marker weights |
| §§5.22–5.24 | 120–122 | 128–130 | Whole-trial splits, nested selection, paired comparisons and dependence across repetitions |
| §5.28 | 126 | 134 | Pool log gains before dividing by spike count. Silent test folds contribute to the numerator |
| §5.38 | 136 | 144 | Position and velocity PC bases need not coincide |
| §§5.39–5.42 | 137–140 | 145–148 | The full basis, changes under regularization, loss of a low-variance direction, an apparent tone response and a positive control |
| §5.43 | 141 | 149 | Timing, matched masks and the danger of future frames in forecasts |

## Changes in the two Overleaf editions

The updated source is commit `740faf1`. Both proofs have 237 pages. The position examples use an idealized lift and the textbook's synthetic marker simulation. They contain no unpublished experimental records.

| New or corrected location | Printed page | PDF page | What to look for |
|---|---:|---:|---|
| Figure 5.1 | 98 | 106 | Both right-turn peaks were clipped by the upper limits chosen when the first series was drawn. The regenerated figure shows the full curves and uses the original counts. |
| §5.10 | 108 | 116 | Zero conditional information requires the cue column to lie in the span of the nuisance design in this calculation. A nonlinear deterministic relation alone need not do that. |
| §5.24 | 122 | 130 | A complete elastic-net example derives the all-zero threshold with exposure, distinguishes mean from summed loss and compares three fractions on four inner folds. The lowest total validation NLL is 65.037. Refit at 0.1 × 0.25 = 0.025. The earlier fixed ridge grid remains a separate, valid example. |
| §5.45 and Figure 5.21 | 143 | 151 | A paw can be still at two heights. A current-frame velocity feature can use future measurements. Compare position, velocity and speed on identical bins. A slope change at a training median allows a preferred intermediate value. |
| §5.46 and Figure 5.22 | 144 | 152 | Use eigenvalues before rescaling PC scores. Link a score to actual frames and current coordinates within one basis. Occupancy, spike count and rate answer different questions. Selection of successes can induce an association that survives whole-trial testing. |

## Useful follow-up exercises

1. **Track an error through the design matrix.** Add one displaced frame to a held trajectory. Have students mark every derivative window it touches, distinguish a missed point from a real rapid reach by checking the video, and compare several prespecified smoothing widths using identical valid bins. Show why a centered derivative can anticipate a cue.
2. **Test translation separately from posture.** Translate every landmark by the same time-dependent vector. Compare camera coordinates, a body centroid and coordinates relative to that centroid. Check which features change and which conclusions are identifiable. Show how the axes of a PC basis can change between folds. Keep the centering rule fixed on held-out data.
3. **Score individual trials and the mean time course separately.** Construct predictions that reproduce an event-aligned mean yet assign the wrong responses to individual trials. Compare held-out bits per spike with the fit of the mean profile. Repeat with shorter observation windows and inspect the variance in the denominator.
4. **Measure the cost of conditioning on success.** Extend the binary example to include a stopping time, failed attempts and a delayed feedback signal. Compare estimates from all attempts and from successes alone under a known null. Report the analysis population with each score.

## Reproduction

From the Overleaf source root, run `python3 check_pair.py`, `python3 labs/GLM/position_checks.py` and `python3 labs/GLM/draw_posture.py`. Rebuild `main.tex` with pdfLaTeX and `main_zh.tex` with XeLaTeX, both with BibTeX. The paired structure check found 201 lessons, 105 figures and 59 matched exercises and answers. Both builds had no unresolved references, missing glyphs or overfull boxes. The local Chinese build used the Fandol fallback.

The two PDFs already in this Git checkout had local edits. The new proofs were saved separately, leaving both tracked copies intact.
