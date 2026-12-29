# Normalization and Last-Iterate Limits of Large Adaptive Steps

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/normalization-last-iterate-limits-large-adaptive-steps.html) | [DOI](https://doi.org/10.5281/zenodo.25735927)

Does gradient descent with very large, risk-adaptive steps classify separable data after 1/γ² steps?

Here γ is the margin of the data, and the step size is scaled by the current risk. A recent theorem claims this for logistic and exponential loss, for every base step size η. The paper shows that the claim is false for logistic loss, where the number of steps must grow with the number n of examples. For some data in the plane and large η, about n/γ steps are necessary, and O(n/γ²) steps are always enough for some iterate to classify all examples. The proof of the claim needs a convexity property that only the exponential loss has.

Keywords: logistic regression, gradient descent, large step sizes, adaptive step sizes, separable data, margin, perceptron, last-iterate convergence, implicit bias, edge of stability

## First release

`main_2026-08-11.pdf` and `supplement_2026-08-11.pdf` are the paper and supplement as first published on August 11, 2026 ([DOI](https://doi.org/10.5281/zenodo.21881521)), with their OpenTimestamps proofs. They contain the counterexample with ten examples and the last-iterate result. The TeX source and bibliography in this repository belong to that release.
