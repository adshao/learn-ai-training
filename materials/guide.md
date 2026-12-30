# Lab guide

Use a separate private workspace. A Python environment with NumPy, PyTorch and a test runner is sufficient. Jupyter and plotting libraries are optional. With uv in a new empty lab, run `uv init --bare`, then `uv add numpy torch pytest`. Record the lockfile, device and command. Keep datasets and checkpoints out of Git.

## Rules for independent work

- Weeks 01–05 use loops or NumPy for the target operation. A library implementation or PyTorch autograd may serve as an independent check after the attempt.
- Weeks 06–10 use manual gradients where requested. After verifying them, use tensor autograd for larger compositions.
- Weeks 11–24 allow tensor primitives, autograd and stock optimizers. Write the target mechanism yourself. Avoid built-in attention, Transformer modules, trainer wrappers and adapter packages for the assessed operation. Compare to a reference only after testing a hand case.
- Weeks 25–26 reuse your code. Freeze a revision before collecting results. Keep exploratory work separate.

## Mathematical tools

**Shapes.** Read $X_{ij}$ as sample i, feature j. If $X$ has shape $(B,D)$ and $W$ has shape $(D,H)$ then each output $Y_{ik}=\sum_j X_{ij}W_{jk}$ contracts D. Write free indices first. A bias shared by every sample receives a contribution from every row during backward.

**Derivatives.** The derivative is the limiting slope as step size goes to zero. For $f(x)=x^2$, expanding $(x+h)^2-x^2$ and dividing by h leaves $2x+h$. For a composition, multiply successive local slopes along each path and sum paths. For a vector input, test the slope along a unit direction v.

$$
\frac{L(w+hv)-L(w-hv)}{2h}\approx v^T\nabla L(w)
$$

Use float64, try h from $10^{-2}$ to $10^{-7}$ and report absolute error. A decrease followed by an increase can indicate cancellation. Avoid ReLU kinks for smooth checks. For tanh use $1-\tanh^2(x)$, which follows by differentiating its exponential quotient.

**Probabilities.** Conditional probability divides joint mass by the conditioning mass when it is positive. Multiplication recovers the joint. Natural logs turn products into sums, so one rare observed event can dominate the loss. Use $\log e^z=z$ and $d\log x/dx=1/x$. Softmax assigns $p_i=e^{z_i}/\sum_j e^{z_j}$. Entropy is $-\sum_i p_i\log p_i$ with zero terms omitted.

**Variation.** Variance is the mean squared distance from the expectation. Expanding the square of a centered sum gives individual variances plus cross terms. Independent centered terms have zero expected cross product. Check this assumption before using the attention scaling argument.

## Small, reproducible fixtures

Start on CPU. These sizes are starting points. Reduce width, examples or steps together across conditions if needed. Record every change. A smoke test establishes that code runs. It does not establish a learning effect.

1. **Weeks 06–07.** Use all four binary XOR inputs. For regression draw 128 x values uniformly in $[-3,3]$ with Gaussian noise of standard deviation 0.15 added to sine. Hold out 32 for validation. Keep test data separate.
2. **Weeks 08–15.** Generate 512 independent length-24 strings. Start with two random bits and append their XOR repeatedly, flipping each new bit with probability 0.1. Use a fixed alphabet including start and end. Split by document 384/64/64 and audit duplicate strings. For strict unseen-string claims group duplicates before splitting. Evaluate the same target positions. Use a separate deterministic fixture for the overfit check.
3. **Weeks 13–18.** Try two blocks, width 32, four heads, context 32 and batch 8. Use dropout zero for parity checks. LayerNorm subtracts the per-token feature mean and divides by the square root of feature variance plus epsilon, then applies learned gain and bias. Use a causal attention branch followed by a pointwise two-layer MLP branch, each with its own pre-normalization and residual addition. For gated units use $\mathrm{SiLU}(x)=x\sigma(x)$ with $\sigma(x)=1/(1+e^{-x})$. Keep an unmodified baseline checkpoint.
4. **Weeks 19–21.** Train the same architecture on a fresh task with a matching vocabulary. Sample eight distinct symbols from 16 and repeat the block. End a prompt partway through the second copy. The next symbol is the target and another symbol is the foil. Reserve disjoint blocks for development and evaluation. Compare against uniform accuracy and a simple copy rule. If the model cannot predict above chance, diagnose training or report a null result. For patching, hold the clean target fixed and change its first occurrence to the foil. Evaluate both runs at the same final prompt position.
5. **Weeks 22–24.** Use a base decoder trained on random strings with digits and reserved separator and end symbols. Keep its original validation split. Generate unique inputs of 3–5 digits and format each example as `123|321<end>`. Treat the end marker as one token. Hold out whole inputs before creating pairs. Swap two distinct answer digits for a rejected response. Exclude constant strings. Compare policies initialized from the same supervised checkpoint with an immutable reference copy.
6. **Weeks 25–26.** A small default replication is the width versus entropy prediction in Week 11. A follow-up can change query-key correlation. Choose your own hypothesis, freeze the primary contrast and record where the toy task differs from the paper.

For comparisons keep data, evaluation mode, step budget and seed pairing fixed unless they are the variable under test. Keep the test split sealed until the protocol is fixed. Include failed runs and report the effect size in metric units. Use [the experiment record](../templates/experiment.md).
