# Normalization and Last-Iterate Limits of Large Adaptive Steps

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/normalization-last-iterate-limits-large-adaptive-steps.html) | [DOI](https://doi.org/10.5281/zenodo.25838513)

Gradient descent with steps that are scaled by the current risk was recently claimed to classify separable data with margin γ after 1/γ² steps, for logistic and exponential loss and for every base step size η, with a risk of the averaged iterate that is exponentially small in η. We show that this is false for logistic loss and determine what is true. The proof needs convexity of the inverse loss of the mean loss. We show that the exponential loss is the only loss with this property. For logistic loss the claim fails by a factor that grows with the step size and the number n of examples. We prove that some iterate classifies all examples after O(min(n, η)/γ²) steps for all η ≥ 1 + log n, and that this order cannot be improved for η ≥ 100 log(13/γ), even in dimension three and for the averages. So the burn-in is not independent of η. It grows in proportion to η until it reaches the order n/γ² of gradient descent with a constant step, and a base step of order log n has a burn-in of O(log n/γ²) on all data. The slowdown is caused by the normalization. If the weights are normalized to sum to one after a shift by the smallest margin, the average has exponentially small logistic risk after O(1/γ²) steps for all η ≥ log(2n). For exponential loss the claim for the average is true, and we give a better exponent. The last iterate is different. For three examples in dimension three it has an exponentially large risk at step 1/γ², while the average has an exponentially small one. After O(log(1/γ)/γ²) steps the last iterate is always exponentially good, and we show that the logarithm is necessary in high dimension.

Keywords: logistic regression, gradient descent, large step sizes, adaptive step sizes, separable data, margin, perceptron, last-iterate convergence, implicit bias, edge of stability

[Programs](supplement.zip)

## First release

`main_2026-08-11.pdf` and `supplement_2026-08-11.pdf` are the paper and supplement as first published on August 11, 2026 ([DOI](https://doi.org/10.5281/zenodo.21881521)), with their OpenTimestamps proofs. They contain the counterexample with ten examples and the last-iterate result. The dated TeX source in this repository belongs to that release.
