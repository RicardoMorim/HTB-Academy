
# Mathematics Refresher for AI

A quick reference for mathematical notation used in AI, machine learning and adversarial machine learning.

## 1. Basic Operators

| Notation | Meaning |
|---|---|
| `+`, `-`, `*`, `/` | Arithmetic operations |
| `>=`, `<=` | Greater/less than or equal to |
| `==`, `!=` | Equality and inequality |
| $x_t$ | Indexed variable or time step |
| $x^n$ | Exponentiation |
| $\sum_{i=1}^{n} x_i$ | Summation |
| $\frac{1}{x}$ | Reciprocal |
| $\max(x), \min(x)$ | Maximum and minimum |

## 2. Vector Norms

Norms measure the magnitude of a vector.

| Norm | Formula |
|---|---|
| L1 (Manhattan) | $\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$ |
| L2 (Euclidean) | $\lVert x \rVert_2 = \sqrt{\sum_i x_i^2}$ |
| L∞ (Maximum) | $\lVert x \rVert_\infty = \max_i \lvert x_i \rvert$ |

Applications:
- Vector distances
- Model regularization
- Data normalization

## 3. Logarithms and Exponentials

| Function | Description |
|---|---|
| $\log_2(x)$ | Base-2 logarithm |
| $\ln(x)$ | Natural logarithm |
| $e^x$ | Natural exponential |
| $2^x$ | Base-2 exponential |

Common applications include information theory, probability distributions, growth and decay models.

## 4. Linear Algebra

| Operation | Notation | Description |
|---|---|---|
| Matrix-vector multiplication | $Av$ | Linear transformation of a vector |
| Matrix multiplication | $AB$ | Composition of linear transformations |
| Transpose | $A^T$ | Swap rows and columns |
| Inverse | $A^{-1}$ | $AA^{-1} = I$, when invertible |
| Determinant | $\det(A)$ | Determines invertibility |
| Trace | $\text{tr}(A)$ | Sum of diagonal elements |

### Eigenvalues and Eigenvectors

$$
Av = \lambda v
$$

- $A$: square matrix
- $v$: non-zero eigenvector
- $\lambda$: corresponding eigenvalue

Applications include PCA, dimensionality reduction and optimization.

## 5. Set Theory

| Notation | Meaning |
|---|---|
| $\lvert S \rvert$ | Set cardinality |
| $A \cup B$ | Union |
| $A \cap B$ | Intersection |
| $A^c$ | Complement |

## 6. Probability and Statistics

### Conditional Probability

$$
P(X \mid Y)
$$

Probability of X given Y.

### Expected Value

$$
E[X] = \sum_i x_i P(X=x_i)
$$

Probability-weighted average for a discrete random variable.

### Variance

$$
\text{Var}(X) = E[(X-E[X])^2]
$$

Measures dispersion around the mean.

### Standard Deviation

$$
\sigma_X = \sqrt{\text{Var}(X)}
$$

### Covariance

$$
\text{Cov}(X,Y) = E[(X-E[X])(Y-E[Y])]
$$

Measures how two random variables vary together.

### Correlation

$$
\rho_{X,Y} =
\frac{\text{Cov}(X,Y)}{\sigma_X \sigma_Y}
$$

Normalized covariance, ranging from -1 to 1 when both standard deviations are non-zero.

## 7. Key Takeaways

- Linear algebra provides the mathematical foundation of neural networks.
- Norms quantify vector magnitudes and distances.
- Eigenvalues and eigenvectors describe linear transformations.
- Probability and statistics support reasoning under uncertainty.
- Logarithms and exponentials are fundamental to information theory and probabilistic models.
