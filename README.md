# Normalization and Last-Iterate Limits of Large Adaptive Steps

## Abstract

Large risk-adaptive steps were recently shown to drive separable logistic regression to exponentially small risk after a margin-dependent burn-in, uniformly over the base step scale. We identify a normalization obstruction to this conclusion. The cited convexity theorem applies to an inverse loss of a sum, while the adaptive objective uses an inverse loss of the empirical mean. These transforms agree up to a constant for the exponential loss, but not for logistic loss. We give a ten-point separable logistic instance on which the claimed averaged risk diverges linearly in the base scale, although its stated upper bound vanishes exponentially. We then characterize the valid loss class through quasi-arithmetic-mean geometry and prove a corrected averaged-iterate theorem with a sharper constant. It preserves the exponential-loss result but excludes logistic loss. Finally, even in this surviving exponential case, we show that averaging is essential at the stated burn-in. Three examples in dimension three induce an exact five-state herding cycle at zero temperature. A quantitative softmax transfer proves that the finite-temperature last iterate has exponentially growing risk at time $1/\gamma^2$, while the parameter average has exponentially small risk. This resolves the corresponding last-iterate question negatively at the published burn-in.

## Contributions

- We trace the logistic convexity failure to the exact sum-to-mean
normalization step. We use the classical convexity characterization of
quasi-arithmetic means rather than claiming this
geometry as new.
- We construct one hard point and nine easy points in $\mathbb R^2$. At the
claimed burn-in, their averaged logistic risk satisfies
$\mathcal L(\bar w_5)/\eta\to1/50$, while the claimed bound is
$e^{-11\eta/120}$.
- We separate convexity from Lipschitzness for inverse-loss means and
prove a corrected loss-class theorem. For every valid loss, it gives
$\mathcal L(\bar w_t)\le \ell(\gamma^2\eta/2)$ after burn-in. Exponential loss is
valid with Lipschitz constant one. Logistic loss is one-Lipschitz but
nonconvex.
- We exhibit an exact five-state transverse cycle for exponential loss.
A finite-temperature theorem gives, at $T=1/\gamma^2$,

$$\mathcal L(w_T)\ge \tfrac13e^{\eta c/2},
 \qquad
 \mathcal L(\bar w_T)\le e^{-\eta/(2T)}.$$

Thus a best-iterate consequence of averaging cannot be replaced by the last
iterate at the same burn-in.

## Keywords

adaptive gradient methods, normalization, last-iterate convergence, large step sizes, nonconvex optimization, limit dynamics

## Files

- `main_2026-08-11.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-11.pdf.ots`.
- `supplement_2026-08-11.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_2026-08-11.pdf.ots`.
- source: `aistats2027.sty`, `main_2026-08-11.tex`, `references.bib`, `supplement_2026-08-11.tex`.
