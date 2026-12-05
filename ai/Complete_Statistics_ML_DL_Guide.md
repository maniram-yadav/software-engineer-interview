# The Complete Statistics, Machine Learning & Deep Learning Guide
### From First Principles to Expert-Level Data Science

> **How to use this guide:** Work through it in order. Parts I–II build the mathematical and statistical intuition every later algorithm depends on. Parts III–V cover classical ML, deep learning, and modern architectures. Part VI covers applied practice (evaluation, MLOps, ethics). Part VII has cheat sheets, interview questions and a learning roadmap.
>
> Every algorithm section follows the same template: **Intuition → Math → Key hyperparameters → Strengths → Weaknesses → Use cases**.

---

## Table of Contents

**PART I — MATHEMATICAL FOUNDATIONS**
1. Linear Algebra
2. Calculus & Optimization
3. Probability Theory
4. Probability Distributions
5. Information Theory

**PART II — STATISTICS**
6. Descriptive Statistics & EDA
7. Sampling & Estimation
8. Hypothesis Testing
9. Bayesian Statistics
10. Regression Analysis (Statistical View)
11. Experimental Design & A/B Testing
12. Causal Inference
13. Time Series Analysis
14. Resampling & Non-parametric Methods

**PART III — MACHINE LEARNING FOUNDATIONS**
15. Core ML Concepts
16. Data Preprocessing & Feature Engineering
17. Model Evaluation & Metrics
18. Model Selection & Hyperparameter Tuning

**PART IV — CLASSICAL ML ALGORITHMS**
19. Linear Models
20. Instance-Based & Probabilistic Models
21. Support Vector Machines
22. Decision Trees
23. Ensemble Methods
24. Clustering
25. Dimensionality Reduction
26. Anomaly Detection
27. Association Rules & Recommender Systems
28. Semi-supervised, Self-supervised & Other Paradigms

**PART V — DEEP LEARNING**
29. Neural Network Fundamentals
30. Training Deep Networks
31. Convolutional Neural Networks
32. Recurrent Networks & Sequence Models
33. Attention & Transformers
34. Large Language Models
35. Generative Models
36. Graph Neural Networks
37. Reinforcement Learning

**PART VI — APPLIED DATA SCIENCE**
38. NLP Pipeline
39. Computer Vision Tasks
40. Interpretability & Explainability
41. Fairness, Ethics & Privacy
42. MLOps & Production ML

**PART VII — REFERENCE**
43. Algorithm Selection Cheat Sheet
44. Master Tradeoff Tables
45. Common Pitfalls
46. Interview Question Bank
47. Learning Roadmap & Resources

---

# PART I — MATHEMATICAL FOUNDATIONS

## 1. Linear Algebra

ML represents data as vectors and matrices, so linear algebra is the language of the whole field.

### 1.1 Core Objects
| Object | Notation | ML meaning |
|---|---|---|
| Scalar | $a$ | A single value: a learning rate or a label |
| Vector | $\mathbf{x} \in \mathbb{R}^n$ | One sample's features, or a weight vector |
| Matrix | $X \in \mathbb{R}^{m \times n}$ | A dataset (m samples × n features), or a layer's weights |
| Tensor | $\mathcal{T} \in \mathbb{R}^{a\times b\times c}$ | Images (H×W×C), batches, sequences |

### 1.2 Operations
- **Dot product:** $\mathbf{a}\cdot\mathbf{b} = \sum a_i b_i = \|a\|\|b\|\cos\theta$. Measures similarity and is the basis of cosine similarity and attention.
- **Matrix multiplication:** $(AB)_{ij} = \sum_k A_{ik}B_{kj}$. Not commutative. Every linear layer computes $y = Wx + b$.
- **Transpose:** $(AB)^T = B^TA^T$.
- **Hadamard (element-wise) product:** $A \odot B$. Used in LSTM gates.
- **Outer product:** $\mathbf{a}\mathbf{b}^T$ gives a rank-1 matrix.
- **Inverse:** $AA^{-1}=I$. Exists only when $A$ is square and non-singular ($\det A \neq 0$).
- **Pseudo-inverse (Moore–Penrose):** $A^+ = (A^TA)^{-1}A^T$. Used to solve least squares.

### 1.3 Norms
| Norm | Formula | Use |
|---|---|---|
| L1 | $\sum\|x_i\|$ | Lasso, sparsity, Manhattan distance |
| L2 | $\sqrt{\sum x_i^2}$ | Ridge, Euclidean distance |
| L∞ | $\max\|x_i\|$ | Adversarial robustness |
| Frobenius | $\sqrt{\sum_{ij}A_{ij}^2}$ | Matrix regularization |
| Nuclear | $\sum \sigma_i$ | Low-rank matrix completion |

### 1.4 Key Concepts
- **Linear independence, span, basis, rank.** The rank is the number of linearly independent columns. A rank-deficient $X$ means features are multicollinear.
- **Orthogonality:** $\mathbf{a}\cdot\mathbf{b}=0$. Orthonormal matrices satisfy $Q^TQ = I$.
- **Determinant:** the factor by which a matrix scales volume. Zero means the matrix is singular.
- **Trace:** the sum of the diagonal, which equals the sum of the eigenvalues.
- **Projection:** the projection of $\mathbf{b}$ onto the column space of $A$ is $A(A^TA)^{-1}A^T\mathbf{b}$. Linear regression is exactly this projection.

### 1.5 Eigendecomposition
$A\mathbf{v} = \lambda \mathbf{v}$. An eigenvector keeps its direction under $A$; the eigenvalue $\lambda$ is how much it gets scaled.
- A symmetric $A$ decomposes as $A = Q\Lambda Q^T$, with real eigenvalues and orthogonal eigenvectors.
- **Positive (semi-)definite** means all $\lambda > 0$ ($\geq 0$). Covariance matrices are always PSD.
- **Uses:** PCA (eigenvectors of the covariance matrix), spectral clustering, PageRank, Hessian analysis (curvature).

### 1.6 Singular Value Decomposition (SVD)
$A = U\Sigma V^T$. It works for **any** matrix, square or not.
- $U$ holds the left singular vectors, $\Sigma$ the singular values (≥ 0, sorted), and $V$ the right singular vectors.
- **Eckart–Young theorem:** keeping the top-$k$ singular values gives the best rank-$k$ approximation.
- **Uses:** PCA (the numerically stable route), LSA/topic models, recommender systems, image compression, pseudo-inverses, low-rank adaptation (LoRA).

### 1.7 Other Decompositions
- **LU:** $A = LU$. Solves linear systems.
- **QR:** $A = QR$. A stable way to solve least squares.
- **Cholesky:** $A = LL^T$ for PD matrices. Used to sample multivariate Gaussians and in Gaussian processes.

---

## 2. Calculus & Optimization

### 2.1 Derivatives
- **Derivative:** the instantaneous rate of change.
- **Partial derivative** $\frac{\partial f}{\partial x_i}$: the change in $f$ when only $x_i$ moves.
- **Gradient** $\nabla f = [\partial f/\partial x_1, \dots]$: points in the direction of steepest ascent.
- **Jacobian** $J_{ij} = \partial f_i / \partial x_j$: the derivative of a vector-valued function.
- **Hessian** $H_{ij} = \partial^2 f / \partial x_i \partial x_j$: curvature. A PD Hessian means a local minimum.
- **Chain rule:** $\frac{dz}{dx} = \frac{dz}{dy}\frac{dy}{dx}$. This is the **foundation of backpropagation**.

### 2.2 Useful Matrix Derivatives
- $\nabla_x (a^Tx) = a$
- $\nabla_x (x^TAx) = (A + A^T)x$
- $\nabla_w \|Xw - y\|^2 = 2X^T(Xw - y)$

### 2.3 Taylor Series
$f(x+\Delta) \approx f(x) + \nabla f^T\Delta + \tfrac12\Delta^T H \Delta$. This expansion is what justifies gradient descent (first order) and Newton's method (second order).

### 2.4 Convexity
- A function is **convex** if $f(\lambda x + (1-\lambda)y) \le \lambda f(x) + (1-\lambda)f(y)$.
- For convex functions, **every local minimum is a global minimum**.
- Convex examples: linear regression with MSE, logistic regression, SVM.
- Non-convex examples: neural networks, k-means.

### 2.5 Optimization Algorithms
| Method | Update | Notes |
|---|---|---|
| Gradient Descent | $w \leftarrow w - \eta \nabla L$ | Uses the full dataset per step; slow on big data |
| Stochastic GD | gradient from one sample | Noisy, but the noise helps escape poor regions |
| Mini-batch GD | gradient from a batch (32–4096) | The standard in practice |
| Newton's Method | $w \leftarrow w - H^{-1}\nabla L$ | Quadratic convergence, but forming $H$ costs $O(n^3)$ |
| Quasi-Newton (BFGS, L-BFGS) | approximates $H^{-1}$ | Good default for small or medium smooth problems |
| Coordinate Descent | one coordinate at a time | Used to fit Lasso |
| Momentum, RMSProp, Adam | see §30 | Deep learning optimizers |

### 2.6 Constrained Optimization
- **Lagrange multipliers:** $\mathcal{L}(x,\lambda) = f(x) + \lambda g(x)$, for equality constraints.
- **KKT conditions:** handle inequality constraints. They underpin the SVM dual.
- **Duality:** the primal and dual problems share the same optimum under strong duality.

### 2.7 Optimization Challenges
- Local minima, **saddle points** (the more common obstacle in high dimensions), plateaus.
- Ill-conditioning: a high ratio of largest to smallest Hessian eigenvalue makes GD zig-zag.
- Learning rate: too high diverges, too low crawls.

---

## 3. Probability Theory

### 3.1 Basics
- **Sample space** $\Omega$, **events**, and **axioms**: $P(A) \ge 0$, $P(\Omega)=1$, and probabilities of disjoint events add.
- **Union:** $P(A\cup B) = P(A)+P(B)-P(A\cap B)$
- **Conditional probability:** $P(A|B) = P(A\cap B)/P(B)$
- **Independence:** $P(A\cap B)=P(A)P(B)$
- **Conditional independence:** $P(A,B|C)=P(A|C)P(B|C)$. This is the Naive Bayes assumption.
- **Law of total probability:** $P(A) = \sum_i P(A|B_i)P(B_i)$

### 3.2 Bayes' Theorem
$$P(H|D) = \frac{P(D|H)\,P(H)}{P(D)} \qquad \text{posterior} = \frac{\text{likelihood} \times \text{prior}}{\text{evidence}}$$
**Classic example:** a disease has 1% prevalence and the test is 99% sensitive with a 5% false-positive rate. Then $P(\text{disease}|+) = \frac{0.99 \cdot 0.01}{0.99\cdot0.01 + 0.05\cdot0.99} \approx 16.7\%$. This is the **base-rate fallacy**: a positive result from a good test can still mean the disease is unlikely.

### 3.3 Random Variables
- **Discrete:** described by a PMF $P(X=x)$. **Continuous:** described by a PDF $f(x)$ with $P(a<X<b)=\int_a^b f(x)\,dx$.
- **CDF:** $F(x) = P(X \le x)$.
- **Expectation:** $E[X] = \sum x P(x)$ or $\int x f(x)\,dx$. It is linear: $E[aX+bY]=aE[X]+bE[Y]$, even without independence.
- **Variance:** $Var(X) = E[(X-\mu)^2] = E[X^2]-E[X]^2$, and $Var(aX+b)=a^2Var(X)$.
- **Covariance:** $Cov(X,Y) = E[XY]-E[X]E[Y]$.
- **Correlation:** $\rho = Cov(X,Y)/(\sigma_X\sigma_Y) \in [-1,1]$. It only measures **linear** association.
- **Variance of a sum:** $Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)$.
- **Moments:** the 1st is the mean, the 2nd variance, the 3rd **skewness**, the 4th **kurtosis**.
- **Moment generating function:** $M_X(t)=E[e^{tX}]$.

### 3.4 Joint, Marginal and Conditional Distributions
- **Joint:** $P(X,Y)$. **Marginal:** $P(X)=\sum_y P(X,y)$. **Conditional:** $P(X|Y)$.
- **Conditional expectation:** $E[Y|X]$. Regression estimates exactly this quantity.
- **Law of total expectation:** $E[Y] = E[E[Y|X]]$.
- **Law of total variance:** $Var(Y) = E[Var(Y|X)] + Var(E[Y|X])$.

### 3.5 Limit Theorems
- **Law of Large Numbers:** the sample mean converges to the true mean as $n\to\infty$.
- **Central Limit Theorem (CLT):** for i.i.d. variables with finite variance, $\bar X \approx \mathcal N(\mu, \sigma^2/n)$ for large $n$, whatever the original distribution. Rule of thumb: $n \ge 30$, or more for heavily skewed data. The CLT is why t-tests and confidence intervals work.

### 3.6 Inequalities
- **Markov:** $P(X\ge a) \le E[X]/a$ for $X\ge0$.
- **Chebyshev:** $P(|X-\mu|\ge k\sigma)\le 1/k^2$.
- **Hoeffding / Chernoff:** exponential concentration bounds. They are the basis of PAC learning.
- **Jensen:** for convex $f$, $f(E[X]) \le E[f(X)]$. Used to derive the ELBO in VAEs and EM.

### 3.7 Combinatorics
- Permutations $nPr = n!/(n-r)!$, combinations $\binom{n}{r} = n!/(r!(n-r)!)$.

### 3.8 Stochastic Processes
- **Markov chain:** $P(X_{t+1}|X_t,\dots,X_0) = P(X_{t+1}|X_t)$. Has a transition matrix and a stationary distribution $\pi = \pi P$.
- **Hidden Markov Model (HMM):** hidden states emit observations. Its algorithms are Forward-Backward (likelihood), Viterbi (most likely path) and Baum-Welch (training via EM).
- **Poisson process:** models arrivals in time. Gaps between arrivals are exponentially distributed.
- **Random walk** and **Brownian motion.**

---

## 4. Probability Distributions

### 4.1 Discrete
| Distribution | PMF / parameters | Mean | Variance | Models |
|---|---|---|---|---|
| Bernoulli(p) | $p^x(1-p)^{1-x}$ | $p$ | $p(1-p)$ | A single yes/no outcome |
| Binomial(n,p) | $\binom nk p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ | Number of successes in n trials |
| Geometric(p) | $(1-p)^{k-1}p$ | $1/p$ | $(1-p)/p^2$ | Trials until the first success |
| Negative Binomial | trials until r successes | $r/p$ | $r(1-p)/p^2$ | Overdispersed counts |
| Poisson(λ) | $\lambda^k e^{-\lambda}/k!$ | $\lambda$ | $\lambda$ | Events per interval |
| Categorical / Multinomial | $\prod p_i^{x_i}$ | $np_i$ | $np_i(1-p_i)$ | Multi-class outcomes, word counts |
| Hypergeometric | sampling without replacement | $nK/N$ | — | Card draws, Fisher's exact test |
| Discrete Uniform | $1/n$ | $(a+b)/2$ | $((b-a+1)^2-1)/12$ | A fair die |

### 4.2 Continuous
| Distribution | Mean | Variance | Models / uses |
|---|---|---|---|
| Uniform(a,b) | $(a+b)/2$ | $(b-a)^2/12$ | Random initialization, priors |
| Normal $\mathcal N(\mu,\sigma^2)$ | $\mu$ | $\sigma^2$ | Measurement error, the CLT |
| Standard Normal Z | 0 | 1 | z-scores |
| Exponential(λ) | $1/\lambda$ | $1/\lambda^2$ | Waiting times; it is memoryless |
| Gamma(α,β) | $\alpha/\beta$ | $\alpha/\beta^2$ | Positive skewed data; conjugate prior for Poisson |
| Beta(α,β) | $\alpha/(\alpha+\beta)$ | — | Probabilities, CTRs; conjugate prior for Bernoulli |
| Chi-square(k) | $k$ | $2k$ | Sum of k squared standard normals; variance tests |
| Student's t(ν) | 0 | $\nu/(\nu-2)$ | Small-sample means; heavier tails than normal |
| F(d1,d2) | — | — | Ratio of variances; ANOVA |
| Log-normal | $e^{\mu+\sigma^2/2}$ | — | Incomes, prices |
| Laplace | $\mu$ | $2b^2$ | The prior behind L1 regularization |
| Weibull | — | — | Survival and failure times |
| Pareto / power law | — | — | Wealth, city sizes, long tails |
| Cauchy | undefined | undefined | Extreme heavy tails; the CLT fails |
| Dirichlet | — | — | Distribution over probability vectors; LDA topic models |
| Multivariate Normal | $\boldsymbol\mu$ | $\Sigma$ | Gaussian processes, GMMs, LDA/QDA |

### 4.3 Key Facts
- **Empirical rule for the normal:** 68% of values fall within 1σ, 95% within 2σ, 99.7% within 3σ.
- **Conjugate priors:** the posterior stays in the prior's family. Beta–Binomial, Gamma–Poisson, Normal–Normal, Dirichlet–Multinomial.
- **Exponential family:** $p(x|\theta) = h(x)\exp(\eta(\theta)^T T(x) - A(\theta))$. It includes the normal, Bernoulli, Poisson, gamma and beta, and it is the foundation of GLMs.
- **Checking normality:** Q-Q plots, Shapiro–Wilk, Kolmogorov–Smirnov, Anderson–Darling.

---

## 5. Information Theory

| Concept | Formula | Meaning / use |
|---|---|---|
| Self-information | $-\log p(x)$ | How surprising an event is |
| Entropy | $H(X) = -\sum p\log p$ | Uncertainty; used for decision-tree splits |
| Joint entropy | $H(X,Y)$ | — |
| Conditional entropy | $H(Y\|X) = H(X,Y)-H(X)$ | Uncertainty left in Y once X is known |
| Mutual information | $I(X;Y)=H(Y)-H(Y\|X)$ | Captures non-linear dependence; feature selection |
| Cross-entropy | $H(p,q) = -\sum p\log q$ | **The classification loss** |
| KL divergence | $D_{KL}(p\|q)=\sum p\log\frac pq$ | Distance between distributions; not symmetric; ≥0. Used in VAEs, distillation, RLHF |
| JS divergence | Symmetric, smoothed KL | The original GAN objective |
| Information gain | $H(\text{parent}) - \text{weighted } H(\text{children})$ | Choosing tree splits |
| Perplexity | $2^{H}$ or $e^{\text{CE}}$ | Language-model quality |

**Key identity:** $H(p,q) = H(p) + D_{KL}(p\|q)$. Minimizing cross-entropy is therefore the same as minimizing KL divergence, which is the same as maximum likelihood.

---

# PART II — STATISTICS

## 6. Descriptive Statistics & Exploratory Data Analysis

### 6.1 Types of Data
- **Nominal:** categories with no order (color). **Ordinal:** ordered categories (ratings). **Interval:** no true zero (°C). **Ratio:** has a true zero (weight, income).
- **Structured** (tables) versus **unstructured** (text, images, audio).
- **Cross-sectional**, **time-series**, **panel/longitudinal**.

### 6.2 Central Tendency
- **Mean:** sensitive to outliers. **Median:** robust. **Mode:** the most frequent value.
- **Trimmed mean**, **weighted mean**, **geometric mean** (for growth rates), **harmonic mean** (for rates; the F1 score is one).
- In a right-skewed distribution: mean > median > mode.

### 6.3 Dispersion
- Range, **variance**, **standard deviation**.
- **Sample variance uses $n-1$** (Bessel's correction), which makes it unbiased.
- **IQR** = Q3 − Q1. **Outlier rule:** below Q1 − 1.5·IQR or above Q3 + 1.5·IQR.
- **MAD** (median absolute deviation) is the robust choice.
- **Coefficient of variation** = σ/μ. Lets you compare variability across units.

### 6.4 Shape
- **Skewness:** positive means a right tail. Fix it with log, sqrt or Box-Cox transforms.
- **Kurtosis:** tail heaviness. A normal distribution has kurtosis 3 (excess kurtosis 0). Leptokurtic means heavy tails.

### 6.5 Relationships Between Variables
| Measure | Variable types | Captures |
|---|---|---|
| Pearson r | continuous–continuous | Linear relationships |
| Spearman ρ | ordinal or continuous | Monotonic relationships (rank-based) |
| Kendall τ | ordinal | Concordance of pairs; robust with small n |
| Point-biserial | binary–continuous | — |
| Cramér's V | categorical–categorical | Based on χ² |
| Mutual information | any | Any kind of dependence |
| Distance correlation | continuous | Equals 0 only under independence |

**Correlation ≠ causation.** Watch for confounders, reverse causality and spurious correlation. **Anscombe's quartet** shows four datasets with the same statistics and very different plots, so always plot your data.

### 6.6 EDA Checklist
1. Shape, dtypes, memory use.
2. Missing values: pattern and proportion.
3. Univariate distributions: histograms, KDE, box plots.
4. Target distribution: class imbalance, skew.
5. Bivariate analysis: scatter, correlation heatmap, pair plots, grouped box plots.
6. Outliers and data-entry errors.
7. Cardinality of categoricals.
8. Time patterns: trend, seasonality.
9. Leakage suspects: features that are too predictive.
10. Duplicates and inconsistent labels.

### 6.7 Paradoxes to Know
- **Simpson's paradox:** a trend in every subgroup reverses once the groups are combined, because of a confounder.
- **Berkson's paradox:** selection bias creates a correlation that isn't there in the population.
- **Survivorship bias:** you only see the cases that survived.
- **Regression to the mean:** extreme values tend to be followed by more ordinary ones.

---

## 7. Sampling & Estimation

### 7.1 Sampling Methods
| Method | Description | When to use |
|---|---|---|
| Simple random | Everyone has the same chance | Baseline |
| Stratified | Sample within each subgroup | Keeping class proportions (stratified train/test split) |
| Cluster | Pick whole groups at random | Cost-effective for geographic data |
| Systematic | Every k-th item | Ordered lists without periodicity |
| Convenience | Whatever is easy to reach | Biased; avoid |
| Reservoir sampling | Uniform sample from a stream | Big or streaming data |
| Importance sampling | Sample from q, reweight by p/q | Monte Carlo, off-policy RL |

### 7.2 Biases
Selection bias, sampling bias, non-response bias, survivorship bias, measurement bias, recall bias, observer bias, and **data leakage** in ML.

### 7.3 Point Estimation
- An **estimator** $\hat\theta$ is a function of the data used to estimate $\theta$.
- **Bias:** $E[\hat\theta]-\theta$. **Variance:** $Var(\hat\theta)$.
- **MSE = Bias² + Variance.** This is the bias-variance tradeoff in its original form.
- **Consistency:** $\hat\theta\to\theta$ as $n\to\infty$. **Efficiency:** lowest variance. The **Cramér–Rao lower bound** says $Var(\hat\theta)\ge 1/I(\theta)$, where $I$ is the Fisher information.
- **Sufficient statistic:** captures all the information about θ that the data contains.

### 7.4 Maximum Likelihood Estimation (MLE)
$$\hat\theta_{MLE} = \arg\max_\theta \prod_i p(x_i|\theta) = \arg\max_\theta \sum_i \log p(x_i|\theta)$$
- MSE loss is MLE under Gaussian noise.
- Cross-entropy loss is MLE for Bernoulli or categorical outcomes.
- MLE is consistent and asymptotically efficient and normal, but it can overfit with small n.

### 7.5 Maximum A Posteriori (MAP)
$$\hat\theta_{MAP} = \arg\max_\theta \left[\log p(D|\theta) + \log p(\theta)\right]$$
- A Gaussian prior gives **L2 regularization (Ridge)**.
- A Laplace prior gives **L1 regularization (Lasso)**.

### 7.6 Method of Moments
Set sample moments equal to theoretical moments and solve. Simple but less efficient than MLE.

### 7.7 Standard Error & Confidence Intervals
- **Standard error of the mean:** $SE = s/\sqrt{n}$.
- **CI for a mean:** $\bar x \pm t_{\alpha/2,n-1}\cdot s/\sqrt n$.
- **CI for a proportion:** $\hat p \pm z\sqrt{\hat p(1-\hat p)/n}$. The Wilson interval is better for small n or extreme p.
- **What a CI means:** if you repeated the experiment many times, 95% of the intervals would contain the true parameter. It does **not** mean there is a 95% probability that the parameter lies in this particular interval; that is the Bayesian credible interval.
- **Prediction intervals** are wider than confidence intervals because they include the noise of an individual observation.

---

## 8. Hypothesis Testing

### 8.1 Framework
1. State $H_0$ (no effect) and $H_1$ (an effect).
2. Choose α (usually 0.05).
3. Compute the test statistic.
4. Compute the p-value: **P(data at least this extreme | H₀ is true)**.
5. If p < α, reject H₀.

### 8.2 Errors and Power
| | H₀ true | H₀ false |
|---|---|---|
| Reject H₀ | **Type I error (α)**, a false positive | Correct (**power = 1−β**) |
| Fail to reject | Correct | **Type II error (β)**, a false negative |

- **Power** rises with sample size, effect size and α, and falls with variance.
- **Effect size:** Cohen's d $= (\mu_1-\mu_2)/s_{pooled}$, where 0.2 is small, 0.5 medium and 0.8 large. Others are η², Cramér's V and odds ratios.
- **Statistical significance is not practical significance.** With a huge n, tiny effects come out "significant".
- **p-value misconceptions:** it is NOT P(H₀ is true), and it is NOT the probability the result is due to chance.

### 8.3 Choosing a Test
| Goal | Parametric | Non-parametric alternative |
|---|---|---|
| One mean vs. a value | One-sample t-test (z-test if σ is known) | Wilcoxon signed-rank |
| Two independent means | Independent t-test (Welch if variances differ) | Mann-Whitney U |
| Two paired means | Paired t-test | Wilcoxon signed-rank |
| 3+ independent means | One-way ANOVA | Kruskal-Wallis |
| 3+ repeated measures | Repeated-measures ANOVA | Friedman |
| Two factors | Two-way ANOVA | — |
| Two categorical variables | Chi-square test of independence | Fisher's exact test (small counts) |
| Observed vs. expected counts | Chi-square goodness of fit | — |
| Two proportions | Two-proportion z-test | Fisher's exact |
| Paired proportions | McNemar's test | — |
| Comparing variances | F-test, Levene's, Bartlett's | — |
| Normality | Shapiro-Wilk, KS, Anderson-Darling | — |
| Correlation | Pearson test | Spearman, Kendall |
| Two distributions | — | Kolmogorov-Smirnov (two-sample) |
| Comparing two classifiers | McNemar's, 5×2 CV paired t-test | — |

### 8.4 ANOVA Details
- $F = \frac{\text{between-group variance}}{\text{within-group variance}}$.
- Assumes normality, homogeneity of variance and independence.
- **Post-hoc tests:** Tukey's HSD, Bonferroni, Scheffé.
- **ANCOVA** adds continuous covariates. **MANOVA** handles multiple dependent variables.

### 8.5 Multiple Testing
Run 20 tests at α = 0.05 and you expect about one false positive.
- **FWER (family-wise error rate):** Bonferroni ($\alpha/m$, conservative) and Holm-Bonferroni (step-down, more power).
- **FDR (false discovery rate):** **Benjamini-Hochberg**. Standard in genomics and large feature screens.
- **p-hacking / garden of forking paths:** pre-register your analysis plan.

### 8.6 Other Frameworks
- **Likelihood ratio test:** $-2\log(L_0/L_1)\sim\chi^2$. Compares nested models.
- **Wald test** and **score (Lagrange multiplier) test.**
- **Equivalence testing (TOST):** shows two things are practically the same.
- **Sequential testing (SPRT):** lets you peek at results validly.

---

## 9. Bayesian Statistics

### 9.1 Philosophy
| | Frequentist | Bayesian |
|---|---|---|
| Probability is | A long-run frequency | A degree of belief |
| Parameters are | Fixed but unknown | Random variables with distributions |
| Output | Point estimate + CI + p-value | A full posterior distribution |
| Prior knowledge | Not formally used | Encoded as a prior |
| Intervals | Confidence interval | Credible interval (a direct probability statement) |

### 9.2 Components
- **Prior** $p(\theta)$: informative, weakly informative or uninformative (flat, Jeffreys).
- **Likelihood** $p(D|\theta)$.
- **Posterior** $p(\theta|D)\propto p(D|\theta)p(\theta)$.
- **Posterior predictive:** $p(\tilde x|D) = \int p(\tilde x|\theta)p(\theta|D)d\theta$.
- **Marginal likelihood / evidence:** $p(D)$, used for model comparison through **Bayes factors**.

### 9.3 Computing the Posterior
- **Analytical:** conjugate priors.
- **MCMC:** Metropolis-Hastings, Gibbs sampling, **Hamiltonian Monte Carlo / NUTS** (in Stan and PyMC). Check convergence with trace plots, $\hat R$ and effective sample size.
- **Variational inference:** approximate the posterior with a simpler $q$ by maximizing the **ELBO**. Faster than MCMC but less exact.
- **Laplace approximation:** a Gaussian centered on the MAP estimate.

### 9.4 Applications
- Bayesian A/B testing: report P(B > A) directly.
- Hierarchical (multilevel) models, which pool information across groups (partial pooling).
- Bayesian optimization for hyperparameter tuning.
- Bayesian neural networks and uncertainty quantification.
- Thompson sampling for bandits.

### 9.5 Model Comparison
AIC $= 2k - 2\ln L$; BIC $= k\ln n - 2\ln L$ (penalizes complexity more heavily); WAIC; LOO-CV; Bayes factors.

---

## 10. Regression Analysis (Statistical View)

### 10.1 Ordinary Least Squares
$y = X\beta + \varepsilon$, with solution $\hat\beta = (X^TX)^{-1}X^Ty$.

**Gauss-Markov assumptions** (under them OLS is the **BLUE**, the best linear unbiased estimator):
1. **Linearity** in the parameters.
2. **Independence** of errors (no autocorrelation; check with Durbin-Watson).
3. **Homoscedasticity:** constant error variance (check with Breusch-Pagan or residual plots).
4. **No perfect multicollinearity** (check VIF; values above 5–10 are a problem).
5. **Exogeneity:** $E[\varepsilon|X]=0$.
6. *(For inference)* **normally distributed errors** (Q-Q plot).

### 10.2 Interpretation
- $\beta_j$ is the change in y for a one-unit increase in $x_j$, **holding the other features constant**.
- Log transforms: in log-log models β is an elasticity; in log-level models, $100\beta$ is the % change in y per unit of x.
- **Interaction terms:** $x_1x_2$, where the effect of one variable depends on the other.
- **Dummy variables:** use k−1 dummies for k categories to avoid the dummy-variable trap.

### 10.3 Goodness of Fit
- $R^2 = 1 - SS_{res}/SS_{tot}$, the fraction of variance explained. It never decreases when you add features.
- **Adjusted R²** penalizes the number of features.
- **F-test:** are all the coefficients zero? **t-test per coefficient:** is $\beta_j = 0$?
- RMSE, MAE, AIC/BIC.

### 10.4 Diagnostics
- Residual vs. fitted plots (look for patterns, which mean non-linearity, and funnel shapes, which mean heteroscedasticity).
- **Leverage** (hat values), **Cook's distance** (influential points), studentized residuals.
- Fixes: transformations, **robust (sandwich) standard errors**, WLS, GLS, adding the missing variables.

### 10.5 Generalized Linear Models (GLMs)
Made of three parts: a random component (an exponential-family distribution), a systematic component ($X\beta$) and a **link function**.
| Model | Distribution | Link | Use |
|---|---|---|---|
| Linear | Normal | Identity | Continuous outcomes |
| Logistic | Bernoulli/Binomial | Logit $\log\frac{p}{1-p}$ | Binary outcomes |
| Probit | Bernoulli | Inverse normal CDF | Binary outcomes |
| Poisson | Poisson | Log | Counts |
| Negative Binomial | NegBin | Log | Overdispersed counts |
| Gamma | Gamma | Inverse or log | Positive skewed values (claim sizes) |
| Multinomial logistic | Categorical | Softmax | Multi-class outcomes |
| Ordinal logistic | — | Cumulative logit | Ordered categories |
| Tweedie | Tweedie | Log | Insurance (zero-inflated continuous) |

**Logistic regression interpretation:** $e^{\beta_j}$ is the **odds ratio**, the multiplicative change in the odds per unit increase of $x_j$.

### 10.6 Other Regression Types
- **Polynomial regression, splines, GAMs** (generalized additive models: $y = \sum f_j(x_j)$, interpretable and non-linear).
- **Quantile regression:** models the median or other quantiles; robust and gives prediction intervals.
- **Robust regression:** Huber loss, RANSAC, Theil-Sen.
- **Mixed-effects (multilevel) models:** random intercepts and slopes for grouped data.
- **Survival analysis:** Kaplan-Meier curves, the log-rank test, **Cox proportional hazards**, AFT models. Handles censored data (churn, time-to-failure).
- **Zero-inflated models** for count data with excess zeros.

---

## 11. Experimental Design & A/B Testing

### 11.1 Principles
**Randomization** (removes confounding), **control**, **replication**, **blocking** (reduces variance).

### 11.2 A/B Testing Workflow
1. **Hypothesis and primary metric** (the OEC, overall evaluation criterion), plus **guardrail metrics** such as latency and revenue.
2. **Randomization unit:** user, session or page view. Choose it to avoid interference.
3. **Sample size / power analysis:** $n \approx \frac{2(z_{\alpha/2}+z_\beta)^2\sigma^2}{\delta^2}$ per group. MDE stands for minimum detectable effect.
4. **Run for full business cycles** (at least one or two weeks) to capture weekly patterns.
5. **Sanity checks:** **Sample Ratio Mismatch (SRM)** via a χ² test on the group sizes, and an A/A test.
6. **Analyze:** t-test or z-test, CIs, segment analysis (beware multiple testing).
7. **Decide:** weigh practical significance, costs and long-term effects.

### 11.3 Pitfalls
- **Peeking**, which inflates the false-positive rate. Use sequential testing (mSPRT, alpha spending) or a Bayesian approach.
- **Novelty and primacy effects.**
- **Network effects / interference (SUTVA violations):** use cluster randomization or switchback tests.
- **Simpson's paradox** in ramp-ups.
- Too many metrics, which is a multiple-comparisons problem.

### 11.4 Variance Reduction
- **CUPED:** uses pre-experiment data as a covariate. Commonly cuts variance by 30–50%.
- Stratification, post-stratification, trimming outliers.

### 11.5 Beyond A/B
- **Multivariate testing** and **factorial designs** ($2^k$).
- **Multi-armed bandits:** ε-greedy, UCB, Thompson sampling. They trade exploration against exploitation and lose less value (lower regret) than a fixed split, but inference is harder.
- **Interleaving** for ranking systems.
- **Quasi-experiments** when you can't randomize (see causal inference).

---

## 12. Causal Inference

### 12.1 Frameworks
- **Potential outcomes (Rubin):** $Y(1), Y(0)$. Individual effect = $Y_i(1)-Y_i(0)$. The **fundamental problem** is that only one of them is ever observed.
- **Estimands:** ATE (average treatment effect), ATT (on the treated), CATE (conditional, i.e. heterogeneous effects).
- **Structural causal models (Pearl):** DAGs and the **do-calculus** $P(Y|do(X))$.

### 12.2 DAG Concepts
- **Confounder** (X ← Z → Y): **control for it**.
- **Mediator** (X → M → Y): don't control for it if you want the total effect.
- **Collider** (X → C ← Y): **don't control for it**, because doing so opens a spurious path.
- **Backdoor criterion:** block every backdoor path from X to Y.

### 12.3 Methods
| Method | Idea | Key assumption |
|---|---|---|
| Randomized experiment | The gold standard | Randomization |
| Regression adjustment | Control for confounders | No unmeasured confounding |
| Propensity score matching / IPW | Balance groups on P(treatment\|X) | Ignorability, overlap |
| Doubly robust (AIPW) | Outcome model + propensity model | Only one of the two needs to be right |
| Difference-in-Differences | Compare changes over time | **Parallel trends** |
| Instrumental variables | An instrument Z affects Y only through X | Relevance, exclusion restriction |
| Regression discontinuity | Compare just above and below a cutoff | No manipulation at the cutoff |
| Synthetic control | A weighted combination of control units | A good pre-treatment fit |
| Causal ML | Double/debiased ML, causal forests, meta-learners (S, T, X, R-learners) | Flexible heterogeneous effects |
| Uplift modeling | Predict the incremental effect of treatment | Targeting marketing |

---

## 13. Time Series Analysis

### 13.1 Components
**Trend, seasonality, cyclic behavior, noise.** Decompose additively ($Y=T+S+R$) or multiplicatively ($Y = T\times S \times R$) with classical decomposition or **STL**.

### 13.2 Stationarity
A series is stationary when its mean, variance and autocovariance don't change over time.
- **Tests:** ADF (H₀: non-stationary) and KPSS (H₀: stationary).
- **Fixes:** differencing, seasonal differencing, log or Box-Cox transforms, detrending.

### 13.3 Autocorrelation
- **ACF:** correlation with lagged values. **PACF:** the same with intermediate lags removed.
- For AR(p) the PACF cuts off after lag p. For MA(q) the ACF cuts off after lag q.
- **Ljung-Box test:** checks whether residuals are white noise.

### 13.4 Classical Models
| Model | Description |
|---|---|
| Naive, seasonal naive, moving average | Baselines; always compare against them |
| Exponential smoothing (SES, Holt, Holt-Winters / ETS) | Weighted averages that decay over time; handle trend and seasonality |
| AR(p) | $y_t = c + \sum \phi_i y_{t-i} + \varepsilon_t$ |
| MA(q) | $y_t = \mu + \varepsilon_t + \sum\theta_i\varepsilon_{t-i}$ |
| ARIMA(p,d,q) | AR + differencing + MA |
| SARIMA | Adds seasonal terms (P,D,Q)m |
| ARIMAX / SARIMAX | Adds exogenous variables |
| VAR | Multivariate autoregression |
| GARCH | Models volatility clustering (finance) |
| State-space / Kalman filter | Latent states; handles missing data |
| Prophet | Trend + seasonality + holidays; easy to use |

### 13.5 ML / DL Forecasting
- **Feature-based GBMs:** lag features, rolling statistics, calendar features. They often win competitions such as the M5.
- **Deep learning:** RNNs/LSTMs, TCNs, N-BEATS, N-HiTS, DeepAR (probabilistic), the Temporal Fusion Transformer, PatchTST.
- **Foundation models** for zero-shot forecasting (TimesFM, Chronos, Moirai and similar).

### 13.6 Evaluation
- **Never shuffle.** Use **time-series cross-validation** (walk-forward, expanding or sliding window).
- Metrics: MAE, RMSE, **MAPE** (breaks when actuals are 0), sMAPE, **MASE** (scale-free), pinball loss for quantile forecasts.
- Other topics: hierarchical forecasting (reconciliation), intermittent demand (Croston's method).

---

## 14. Resampling & Non-parametric Methods
- **Bootstrap:** resample with replacement to estimate a statistic's sampling distribution, then build percentile or BCa confidence intervals. Works for nearly any statistic. The foundation of bagging.
- **Jackknife:** leave one out at a time; estimates bias and variance.
- **Permutation tests:** shuffle labels to build the null distribution. Make almost no assumptions. Also the basis of permutation feature importance.
- **Monte Carlo simulation:** estimate quantities by random sampling.
- **Kernel density estimation:** a smooth estimate of a PDF. The bandwidth choice matters a lot (Silverman's rule of thumb).
- **Non-parametric versus parametric:** fewer assumptions and more robustness, at the price of less power when the parametric assumptions actually hold.


---

# PART III — MACHINE LEARNING FOUNDATIONS

## 15. Core ML Concepts

### 15.1 Types of Learning
| Paradigm | Data | Goal | Examples |
|---|---|---|---|
| Supervised | (X, y) pairs | Learn f: X→y | Classification, regression |
| Unsupervised | X only | Find structure | Clustering, dimensionality reduction |
| Semi-supervised | A little labeled + a lot unlabeled | Use the unlabeled data | Pseudo-labeling |
| Self-supervised | Labels created from the data itself | Learn representations | Masked language modeling, contrastive learning |
| Reinforcement | State, action, reward | Maximize cumulative reward | Games, robotics, RLHF |
| Online / incremental | A stream | Update continuously | Fraud detection, ads |
| Active learning | The model asks for labels | Label efficiently | Expensive annotation |
| Transfer / multi-task / meta-learning | Related tasks | Reuse knowledge | Fine-tuning, few-shot |

### 15.2 Model Types
- **Parametric** (a fixed number of parameters: linear regression, NN) versus **non-parametric** (grows with the data: KNN, trees, GPs).
- **Discriminative** (models $P(y|x)$: logistic regression, SVM) versus **generative** (models $P(x,y)$ or $P(x)$: Naive Bayes, GMM, GANs, VAEs).
- **Linear** versus **non-linear**; **interpretable (white-box)** versus **black-box**.

### 15.3 The Bias-Variance Tradeoff
$$E[(y-\hat f(x))^2] = \underbrace{\text{Bias}^2}_{\text{wrong assumptions}} + \underbrace{\text{Variance}}_{\text{sensitivity to the data}} + \underbrace{\sigma^2}_{\text{irreducible noise}}$$
| | High bias (underfitting) | High variance (overfitting) |
|---|---|---|
| Symptoms | High training error ≈ high validation error | Low training error ≪ high validation error |
| Fixes | More features, a more complex model, less regularization, train longer | More data, regularization, simpler model, dropout, early stopping, ensembling, data augmentation |

**Double descent:** in modern over-parameterized models, test error can fall again after the interpolation threshold, which is part of why huge neural networks generalize.

### 15.4 Generalization Theory
- **Empirical risk minimization:** minimize the average training loss as a stand-in for the true risk.
- **PAC learning**, **VC dimension** (capacity: a line in 2D can shatter 3 points), **Rademacher complexity**.
- **No Free Lunch theorem:** no algorithm is best for every problem. Inductive biases matter.
- **Occam's razor:** prefer simpler models when they perform about as well.
- **Curse of dimensionality:** as dimensions grow, data gets sparse, distances become nearly uniform, and the data needed grows exponentially. It hurts KNN, clustering and density estimation.

### 15.5 Regularization
| Technique | How it works | Effect |
|---|---|---|
| **L2 (Ridge / weight decay)** | $+\lambda\sum w^2$ | Shrinks weights smoothly; handles multicollinearity |
| **L1 (Lasso)** | $+\lambda\sum\|w\|$ | Drives weights to exactly 0: **feature selection** |
| **Elastic Net** | L1 + L2 | Sparse, and stable with correlated features |
| Early stopping | Stop when validation loss rises | Implicit regularization |
| Dropout | Randomly zero neurons | Acts like an ensemble |
| Data augmentation | Transform inputs | Builds in invariances |
| Max-norm, label smoothing, mixup | — | Deep learning |
| Pruning, max_depth | Limit tree complexity | Trees |

**Geometry:** the L1 constraint region is a diamond whose corners lie on the axes, so the solution often lands on a corner, which is a sparse solution. The L2 region is a sphere, so weights shrink without hitting zero.

### 15.6 Loss Functions
| Task | Loss | Formula / notes |
|---|---|---|
| Regression | **MSE (L2)** | $\frac1n\sum(y-\hat y)^2$; punishes large errors; Gaussian MLE |
| Regression | **MAE (L1)** | $\frac1n\sum\|y-\hat y\|$; robust to outliers; predicts the median |
| Regression | **Huber** | MSE near 0, MAE far away; robust and smooth |
| Regression | Log-cosh, quantile (pinball) loss | Smooth robust loss; quantile prediction |
| Binary classification | **Binary cross-entropy / log loss** | $-[y\log p + (1-y)\log(1-p)]$ |
| Multi-class | **Categorical cross-entropy** | $-\sum y_c\log p_c$ with softmax |
| Classification | **Hinge** | $\max(0, 1-y\cdot f(x))$; used by SVMs |
| Imbalanced | **Focal loss** | $-(1-p)^\gamma\log p$; focuses on hard examples |
| Segmentation | Dice / IoU loss | Overlap-based |
| Metric learning | Contrastive, triplet, InfoNCE | Embedding learning |
| Distributions | KL divergence | VAEs, distillation |
| Ranking | Pairwise (RankNet), listwise (LambdaRank, ListNet) | Search and recommendations |

---

## 16. Data Preprocessing & Feature Engineering

> "Garbage in, garbage out." In tabular problems, feature engineering often matters more than which algorithm you pick.

### 16.1 Missing Data
**Mechanisms:**
- **MCAR** (missing completely at random): ignoring it is safe, apart from lost power.
- **MAR** (missing at random): missingness depends on observed data. Impute.
- **MNAR** (missing not at random): missingness depends on the missing value itself. You must model it; the missingness itself carries information.

**Strategies:** drop rows or columns; mean/median/mode imputation; constant plus a **missing-indicator flag**; KNN imputation; **MICE** (iterative / multiple imputation); model-based imputation (MissForest); forward or back fill for time series. Some algorithms handle NaNs natively (XGBoost, LightGBM, HistGradientBoosting).

### 16.2 Outliers
Detect with z-scores, IQR, isolation forest or domain rules. Treat with removal, capping (winsorizing), transformation, robust models, or a separate model. **First ask whether the outlier is an error or a real signal** (fraud is mostly outliers).

### 16.3 Feature Scaling
| Method | Formula | When |
|---|---|---|
| Standardization (z-score) | $(x-\mu)/\sigma$ | The default for linear models, SVM, NN, PCA, KNN |
| Min-max normalization | $(x-\min)/(\max-\min)$ | Bounded ranges (images 0–1) |
| Robust scaling | $(x-\text{median})/IQR$ | Data with outliers |
| Max-abs | $x/\max\|x\|$ | Sparse data |
| L2 normalization | $x/\|x\|$ | Text vectors, cosine similarity |
| Log, Box-Cox, Yeo-Johnson | Power transforms | Skewed data |
| Quantile transform | Map to uniform or normal | Strongly non-normal data |

**Needs scaling:** KNN, SVM, linear/logistic regression with regularization, PCA, k-means, neural networks, gradient-based methods. **Doesn't:** tree-based models.

**⚠️ Fit the scaler on training data only**, then transform validation and test with it. Anything else leaks information.

### 16.4 Categorical Encoding
| Encoding | Description | Good for | Watch out |
|---|---|---|---|
| Label / ordinal | Integers | Ordinal data, tree models | Implies an order |
| One-hot | Binary columns | Nominal, low cardinality | Dimensionality explodes |
| Dummy (k−1) | One-hot minus one column | Linear regression | — |
| **Target / mean encoding** | Mean of the target per category | High cardinality | **Leakage**: use out-of-fold estimates plus smoothing |
| Frequency / count | How often the category appears | High cardinality | Ties |
| Binary / hashing | Compact codes; the hashing trick | Very high cardinality | Collisions |
| Weight of evidence | $\ln(\%\text{good}/\%\text{bad})$ | Credit scoring | — |
| **Embeddings** | Learned dense vectors | Deep learning, high cardinality | Needs data |
| CatBoost ordered encoding | Ordered target statistics | Built into CatBoost | — |

### 16.5 Feature Creation
- **Numeric:** binning (equal width, quantiles), polynomials, interactions, ratios, differences, log transforms.
- **Date/time:** year, month, day of week, hour, is_weekend, is_holiday, time since an event, **cyclical encoding** ($\sin(2\pi t/T), \cos(2\pi t/T)$).
- **Aggregations:** group-by statistics (the mean spend per customer, say), counts, rolling windows, lags.
- **Text:** length, word counts, TF-IDF, embeddings, sentiment.
- **Geospatial:** distances (haversine), clusters, geohashes.
- **Domain features:** often the biggest gains of all (BMI from height and weight, debt-to-income ratio).
- Automated tools: Featuretools (deep feature synthesis), tsfresh.

### 16.6 Feature Selection
| Type | Methods | Pros / cons |
|---|---|---|
| **Filter** | Correlation, χ², ANOVA F, mutual information, variance threshold | Fast and model-agnostic; ignores interactions |
| **Wrapper** | Forward/backward selection, **RFE** (recursive feature elimination) | Takes interactions into account; expensive and can overfit |
| **Embedded** | Lasso, tree importances, regularized models | A good balance |
| Other | Permutation importance, SHAP-based, Boruta, null importance | Robust |

Remove features that are constant, nearly constant, duplicated, highly correlated (|r| > 0.95) or leaky.

### 16.7 Data Leakage ⚠️
Leakage means information is available in training that won't exist at prediction time. It produces results that look fantastic and then fail in production.
- **Target leakage:** a feature derived from the target (like "was_refunded" when predicting churn).
- **Train-test contamination:** scaling, imputing or selecting features before the split.
- **Temporal leakage:** using future data to predict the past.
- **Group leakage:** the same patient in both train and test. Use GroupKFold.
- **Prevention:** sklearn `Pipeline`, a strict time-based split, a sanity check of feature importances, and suspicion of any near-perfect score.

### 16.8 Imbalanced Data
- **Metrics:** never accuracy. Use precision, recall, F1, **PR-AUC**, MCC.
- **Resampling:** random under- or oversampling, **SMOTE**, ADASYN, Tomek links, NearMiss. **Resample only the training data.**
- **Algorithmic:** class weights (`class_weight='balanced'`), focal loss, cost-sensitive learning.
- **Threshold tuning:** move the decision threshold away from 0.5 based on business costs.
- **Ensembles:** balanced random forest, EasyEnsemble.
- Treat extreme imbalance as anomaly detection.

---

## 17. Model Evaluation & Metrics

### 17.1 Data Splitting
- **Train / validation / test** (for example 60/20/20 or 80/10/10). **Touch the test set only once.**
- **Cross-validation:**
  - **K-fold** (k = 5 or 10)
  - **Stratified K-fold:** preserves class ratios. Use it for classification.
  - **Group K-fold:** keeps groups (users, patients) together.
  - **Time-series split:** forward chaining.
  - **Leave-one-out:** low bias, high variance, expensive.
  - **Nested CV:** an inner loop for tuning and an outer loop for an unbiased estimate.
  - **Repeated K-fold:** more stable estimates.

### 17.2 Classification Metrics
**Confusion matrix:**
| | Predicted + | Predicted − |
|---|---|---|
| **Actual +** | TP | FN (Type II) |
| **Actual −** | FP (Type I) | TN |

| Metric | Formula | Use when |
|---|---|---|
| Accuracy | $(TP+TN)/N$ | Classes are balanced and errors cost the same |
| **Precision** | $TP/(TP+FP)$ | **False positives are costly** (spam filters, recommendations) |
| **Recall / sensitivity / TPR** | $TP/(TP+FN)$ | **False negatives are costly** (cancer, fraud) |
| Specificity / TNR | $TN/(TN+FP)$ | Medical tests |
| FPR | $FP/(FP+TN)$ | The ROC x-axis |
| **F1** | $2PR/(P+R)$ | Balance between P and R; imbalance |
| F-beta | $(1+\beta^2)\frac{PR}{\beta^2P+R}$ | β > 1 weights recall more |
| **ROC-AUC** | Area under TPR vs. FPR | Ranking quality; threshold-independent; P(a random positive scores above a random negative) |
| **PR-AUC / average precision** | Area under precision vs. recall | **Heavy imbalance**; more informative than ROC there |
| **Log loss** | Cross-entropy | When probability quality matters |
| Brier score | $\frac1n\sum(p-y)^2$ | Calibration plus accuracy |
| **MCC** | $\frac{TP\cdot TN - FP\cdot FN}{\sqrt{\dots}}$ | A balanced single number for imbalance |
| Cohen's κ | Agreement beyond chance | Annotator agreement |
| Balanced accuracy | Mean recall across classes | Imbalance |
| Top-k accuracy | The true class is in the top k | Many classes (ImageNet) |

**Multi-class averaging:** **macro** (each class counts equally), **micro** (each sample counts equally; equals accuracy for single-label problems), **weighted** (by class support).

**Calibration:** does a predicted 0.7 actually happen 70% of the time? Check reliability diagrams and ECE. Fix with **Platt scaling** (sigmoid), **isotonic regression** or **temperature scaling**. Random forests, SVMs, Naive Bayes and deep networks are often poorly calibrated.

### 17.3 Regression Metrics
| Metric | Notes |
|---|---|
| MAE | Interpretable, robust |
| MSE | Punishes large errors; differentiable |
| RMSE | In the target's units |
| RMSLE | Relative errors; skewed targets; penalizes under-prediction more |
| R² / adjusted R² | Variance explained; can go negative |
| MAPE / sMAPE | Percentage errors; scale-free; breaks near 0 |
| MASE | Scaled against a naive forecast |
| Explained variance, median AE | — |

### 17.4 Ranking / Recommendation Metrics
Precision@k, Recall@k, **MAP** (mean average precision), **MRR** (mean reciprocal rank), **NDCG** (position-weighted gain), Hit Rate, plus coverage, diversity, novelty and serendipity.

### 17.5 Clustering Metrics
- **Internal (no labels):** silhouette score (−1 to 1, higher is better), Davies-Bouldin (lower is better), Calinski-Harabasz (higher is better), inertia/WCSS.
- **External (with labels):** Adjusted Rand Index, NMI, homogeneity, completeness, V-measure, purity.

### 17.6 Diagnostic Curves
- **Learning curves** (score vs. training size): diagnose bias versus variance and tell you whether more data would help.
- **Validation curves** (score vs. a hyperparameter): find the sweet spot.
- ROC, PR, calibration, lift and gain charts, KS statistic (credit scoring).

---

## 18. Model Selection & Hyperparameter Tuning

### 18.1 Parameters vs. Hyperparameters
Parameters are learned from data (weights). Hyperparameters are set before training (learning rate, depth, k).

### 18.2 Search Strategies
| Method | Pros | Cons |
|---|---|---|
| Manual | Uses intuition | Slow |
| Grid search | Exhaustive and simple | Grows exponentially with dimensions |
| **Random search** | Better than grid in high dimensions (Bergstra & Bengio) | Can miss the optimum |
| **Bayesian optimization** (GP, TPE: Optuna, Hyperopt) | Sample-efficient; learns from past trials | Sequential; overhead |
| Hyperband / successive halving / ASHA | Kills bad trials early | Needs a notion of budget |
| BOHB | Bayesian + Hyperband | — |
| Population-based training | Evolves hyperparameters during training | Compute-heavy |
| Evolutionary / genetic | Global search | Expensive |
| AutoML (AutoGluon, H2O, Auto-sklearn, FLAML) | Hands-off | Less control |

### 18.3 Model Comparison
- Use the same CV folds for every model, compare with a **paired** statistical test, and look at variance across folds, not just the mean.
- Weigh accuracy against latency, interpretability, maintenance and cost.

---

# PART IV — CLASSICAL ML ALGORITHMS

## 19. Linear Models

### 19.1 Linear Regression
- **Intuition:** fit the hyperplane that minimizes squared error.
- **Math:** $\hat y = w^Tx + b$. Closed form $w = (X^TX)^{-1}X^Ty$ (cost $O(n^3)$ in the number of features), or gradient descent.
- **Variants:** Ridge (L2), Lasso (L1), Elastic Net, polynomial regression, Bayesian linear regression, SGDRegressor.
- **Strengths:** fast, interpretable, closed-form, statistical inference available, extrapolates.
- **Weaknesses:** assumes linearity; sensitive to outliers and multicollinearity; misses interactions unless you engineer them.
- **Use cases:** baselines, pricing, demand estimation, economics, effect estimation.

### 19.2 Logistic Regression
- **Intuition:** a linear model pushed through a sigmoid to give a probability.
- **Math:** $p = \sigma(w^Tx) = \frac{1}{1+e^{-w^Tx}}$, trained with log loss (convex). The decision boundary is linear. Multi-class uses **softmax** (multinomial) or One-vs-Rest.
- **Hyperparameters:** C (inverse regularization strength), penalty (L1/L2/ElasticNet), solver (liblinear, lbfgs, saga).
- **Strengths:** well-calibrated probabilities, interpretable odds ratios, fast, a strong baseline, works well with high-dimensional sparse data (text).
- **Weaknesses:** linear boundary only; needs feature engineering for non-linear problems; complete separation breaks unregularized fits.
- **Use cases:** credit scoring, churn, click-through rate, medical risk, any baseline.

### 19.3 Other Linear Models
- **Perceptron:** the precursor to neural networks; converges only on linearly separable data.
- **LDA (Linear Discriminant Analysis):** a generative classifier assuming Gaussian classes with a shared covariance, which gives a linear boundary. Also a supervised dimensionality reduction.
- **QDA:** each class gets its own covariance, giving a quadratic boundary.
- **Passive-Aggressive, SGDClassifier:** online learning.
- **Generalized Additive Models (GAMs, EBMs):** interpretable non-linear models.

---

## 20. Instance-Based & Probabilistic Models

### 20.1 k-Nearest Neighbors (KNN)
- **Intuition:** "you are like your neighbors." Prediction is a majority vote (classification) or an average (regression) over the k closest points.
- **Distance metrics:** Euclidean, Manhattan, Minkowski, cosine, Hamming, Mahalanobis.
- **Hyperparameters:** k (small k means high variance; large k means high bias; pick it with CV, often odd), weights (uniform or by distance), metric.
- **Speed-ups:** KD-trees, ball trees, approximate nearest neighbors (FAISS, HNSW, Annoy).
- **Strengths:** no training phase; simple; non-linear; naturally multi-class.
- **Weaknesses:** slow prediction ($O(nd)$ per query); memory-hungry; **curse of dimensionality**; needs scaling; sensitive to irrelevant features.
- **Use cases:** recommendations, imputation, small datasets, similarity search, anomaly detection.

### 20.2 Naive Bayes
- **Intuition:** Bayes' theorem plus the "naive" assumption that features are independent given the class.
- **Math:** $P(y|x) \propto P(y)\prod_i P(x_i|y)$.
- **Variants:** **Gaussian** (continuous features), **Multinomial** (word counts), **Bernoulli** (binary features), **Complement** (imbalanced text), Categorical.
- **Laplace smoothing** (α) handles probabilities that would otherwise be zero.
- **Strengths:** extremely fast, works with little data, handles high dimensions, a great text baseline, supports online learning.
- **Weaknesses:** the independence assumption is usually false; probabilities are poorly calibrated; can't learn interactions.
- **Use cases:** spam filtering, sentiment, document classification, real-time prediction.

### 20.3 Gaussian Processes
- A **distribution over functions** defined by a mean function and a **kernel** (RBF, Matérn, periodic).
- **Strengths:** principled uncertainty estimates; works with little data; kernels encode prior knowledge.
- **Weaknesses:** $O(n^3)$ cost, so impractical beyond roughly 10k points without approximations (sparse GPs).
- **Use cases:** Bayesian optimization, geostatistics (kriging), small scientific datasets.

---

## 21. Support Vector Machines (SVM)

- **Intuition:** find the hyperplane with the **maximum margin** between classes. Only the **support vectors** (the points on the margin) determine it.
- **Hard margin:** $\min \frac12\|w\|^2$ subject to $y_i(w^Tx_i+b)\ge1$.
- **Soft margin:** $\min \frac12\|w\|^2 + C\sum\xi_i$, which is hinge loss plus L2.
  - **Large C:** fewer margin violations, narrow margin, risk of overfitting. **Small C:** wide margin, more regularization.
- **The kernel trick:** replace dot products with $K(x_i,x_j)=\phi(x_i)^T\phi(x_j)$ to work implicitly in high-dimensional feature spaces.
  - Linear: $x^Tz$
  - Polynomial: $(\gamma x^Tz + r)^d$
  - **RBF (Gaussian):** $\exp(-\gamma\|x-z\|^2)$. A large γ gives a wiggly boundary (overfits); a small γ gives a smooth one.
  - Sigmoid.
- **SVR:** regression with an ε-insensitive tube. **One-class SVM:** novelty detection.
- **Strengths:** effective in high dimensions; memory-efficient (only support vectors are kept); strong theory; good on small and medium data; kernels give flexibility.
- **Weaknesses:** training scales from $O(n^2)$ to $O(n^3)$, so it struggles beyond about 100k samples; needs scaling; no native probabilities (Platt scaling adds them); hyperparameters are sensitive; hard to interpret.
- **Use cases:** text classification, image classification before deep learning, bioinformatics, small high-dimensional datasets.

---

## 22. Decision Trees

- **Intuition:** a flowchart of if-then splits. Each split is chosen greedily to maximize purity.
- **Split criteria:**
  - Classification: **Gini impurity** $1-\sum p_i^2$ (CART; fast); **entropy / information gain** (ID3, C4.5); gain ratio (C4.5, corrects the bias toward many-valued features).
  - Regression: MSE / variance reduction, MAE.
- **Algorithms:** ID3, C4.5, **CART** (binary splits; what sklearn uses), CHAID.
- **Hyperparameters:** max_depth, min_samples_split, min_samples_leaf, max_features, max_leaf_nodes, ccp_alpha (cost-complexity pruning).
- **Pruning:** pre-pruning (early stopping) versus post-pruning (cost-complexity).
- **Strengths:** interpretable and visualizable; needs no scaling; handles mixed feature types; captures non-linearity and interactions; fast prediction; gives feature importances.
- **Weaknesses:** **high variance** (small data changes produce a different tree); overfits easily; axis-aligned splits only; can't extrapolate (predicts constants outside the training range); greedy, so not globally optimal; biased toward high-cardinality features.
- **Use cases:** explainable rules, a building block for ensembles, quick insight.

---

## 23. Ensemble Methods

> Ensembles combine many models. **Bagging reduces variance; boosting reduces bias; stacking learns how to combine.**

### 23.1 Bagging (Bootstrap Aggregating)
Train models on bootstrap samples and average or vote. Works best with high-variance base models such as deep trees. About 37% of samples are left out of each bootstrap, and these give a free **out-of-bag (OOB) estimate**.

### 23.2 Random Forest
- **Intuition:** bagging plus **random feature subsets at each split**, which decorrelates the trees.
- **Hyperparameters:** n_estimators (more is better up to diminishing returns; it doesn't overfit), **max_features** (√p for classification, p/3 for regression), max_depth, min_samples_leaf, bootstrap, class_weight.
- **Strengths:** a robust default with little tuning; handles high dimensions and non-linearity; the OOB score; feature importances; resists overfitting; parallelizes.
- **Weaknesses:** less interpretable; large models and slower prediction; can't extrapolate; impurity importance is biased toward high-cardinality features (use permutation importance); usually a bit below tuned GBMs.
- **Extra Trees (Extremely Randomized Trees):** random split thresholds as well. Faster, with even lower variance.
- **Use cases:** tabular baselines, feature importance, bioinformatics, fraud.

### 23.3 Boosting
Train models **sequentially**, each one fixing the errors of the ensemble so far.

**AdaBoost:** reweights misclassified samples. Usually built on stumps. Sensitive to noise and outliers.

**Gradient Boosting (GBM):** each new tree fits the **negative gradient** of the loss (the residuals, for MSE).
$$F_m(x) = F_{m-1}(x) + \eta\cdot h_m(x)$$
- **Key hyperparameters:** learning_rate (η, shrinkage), n_estimators (use early stopping), max_depth (3–8) or num_leaves, subsample (row sampling = stochastic GB), colsample_bytree, min_child_weight, L1/L2 regularization (alpha, lambda).
- A **lower learning rate with more trees** usually generalizes better.

| Library | Key innovations | Notes |
|---|---|---|
| **XGBoost** | Second-order (Newton) gradients, regularized objective, sparsity-aware splits, handles missing values, parallel | The Kaggle classic |
| **LightGBM** | **Leaf-wise growth**, histogram binning, GOSS (gradient-based one-side sampling), EFB (exclusive feature bundling) | Fastest on large data; tune num_leaves and min_data_in_leaf to avoid overfitting |
| **CatBoost** | **Ordered boosting** (fights target leakage), native categorical handling, symmetric (oblivious) trees | Best for many categoricals; good defaults; fast inference |
| HistGradientBoosting (sklearn) | LightGBM-style histograms | Built into sklearn |

- **Strengths of GBMs:** **state of the art on tabular data**; handle mixed types and missing values; flexible losses; feature importance.
- **Weaknesses:** more hyperparameters; sequential (slower to train than RF); can overfit noisy data; less interpretable; can't extrapolate.
- **Use cases:** almost every tabular problem: credit risk, CTR, ranking (LambdaMART), demand forecasting, insurance.

### 23.4 Stacking & Blending
- **Stacking:** a meta-model (often logistic or ridge regression) learns from the **out-of-fold** predictions of diverse base models.
- **Blending:** the same idea using a holdout set. Simpler, but uses less data.
- **Voting:** hard (majority) or soft (average probabilities).
- **Key insight:** ensembles gain the most when the base models are **diverse** and their errors uncorrelated.

### 23.5 Bagging vs. Boosting
| Aspect | Bagging (RF) | Boosting (GBM) |
|---|---|---|
| Training | Parallel | Sequential |
| Reduces | Variance | Bias (and variance) |
| Base learner | Deep trees (low bias) | Shallow trees (weak learners) |
| Overfitting risk | Low | Higher; needs tuning and early stopping |
| Sensitivity to noise | Robust | More sensitive |
| Typical accuracy | Very good | Usually best |

---

## 24. Clustering

### 24.1 K-Means
- **Algorithm:** initialize k centroids, assign points to the nearest one, recompute centroids, repeat until convergence. It minimizes the **within-cluster sum of squares (inertia)**.
- **Initialization:** **k-means++** (spreads out the initial centroids). Use several restarts (n_init).
- **Choosing k:** the elbow method, silhouette score, gap statistic, domain knowledge.
- **Variants:** Mini-batch K-Means (large data), K-Medoids/PAM (robust; any distance metric), K-Modes (categorical data), K-Prototypes (mixed data).
- **Strengths:** simple, fast ($O(nkt)$), scalable, interpretable centroids.
- **Weaknesses:** you must choose k; assumes **spherical, similarly sized** clusters; sensitive to outliers, initialization and scale; finds only a local optimum; only works with Euclidean distance.
- **Use cases:** customer segmentation, image compression (color quantization), vector quantization, preprocessing.

### 24.2 Hierarchical Clustering
- **Agglomerative** (bottom-up merging) or divisive (top-down).
- **Linkage:** single (min distance; makes chains), complete (max distance; compact clusters), average, **Ward** (minimizes the increase in variance; the common default).
- The **dendrogram** shows the hierarchy; cut it at any height to choose the number of clusters.
- **Strengths:** no k needed up front; shows the hierarchy; works with any distance.
- **Weaknesses:** $O(n^2)$ memory and $O(n^3)$ time; merges can't be undone.
- **Use cases:** taxonomies, gene-expression analysis, small datasets.

### 24.3 DBSCAN
- **Density-based:** core points have at least min_samples neighbors within distance ε. Clusters are dense connected regions, and everything else is **noise**.
- **Strengths:** finds **arbitrarily shaped** clusters; robust to outliers (labels them noise); no k needed.
- **Weaknesses:** sensitive to ε and min_samples (use a k-distance plot); struggles when clusters have **different densities**; struggles in high dimensions.
- **HDBSCAN:** a hierarchical version that handles varying densities. **Often the best practical choice.**
- **OPTICS:** orders points by reachability; also copes with varying density.
- **Use cases:** geospatial data, anomaly detection, irregular shapes.

### 24.4 Gaussian Mixture Models (GMM)
- **A probabilistic model:** the data comes from a mixture of k Gaussians. Fit with the **EM algorithm**:
  - **E-step:** compute each point's responsibilities (soft assignments).
  - **M-step:** update the means, covariances and weights.
- Covariance types: full, tied, diagonal, spherical. Choose k with **BIC or AIC**.
- **Strengths:** soft clustering; elliptical clusters; a density model; principled model selection.
- **Weaknesses:** assumes Gaussian components; sensitive to initialization; slower than k-means; singular covariances can break it.
- K-means is a special case of GMM with hard assignments and spherical, equal covariances.

### 24.5 Other Methods
- **Mean Shift:** finds density modes; no k needed; slow.
- **Spectral clustering:** uses eigenvectors of a graph Laplacian; handles non-convex shapes; $O(n^3)$.
- **Affinity propagation**, **BIRCH** (large data), **Self-Organizing Maps**.

### 24.6 Clustering Comparison
| Algorithm | Need k? | Cluster shape | Handles noise | Scalability |
|---|---|---|---|---|
| K-Means | Yes | Spherical | No | Excellent |
| Hierarchical | No | Depends on linkage | No | Poor |
| DBSCAN / HDBSCAN | No | Arbitrary | Yes | Good |
| GMM | Yes | Elliptical | Partly | Moderate |
| Spectral | Yes | Arbitrary | No | Poor |
| Mean Shift | No | Arbitrary | Partly | Poor |

---

## 25. Dimensionality Reduction

### 25.1 Why Reduce Dimensions
To fight the curse of dimensionality, visualize data, cut noise, remove multicollinearity, compress, and speed up training.

### 25.2 Principal Component Analysis (PCA)
- **Intuition:** find orthogonal directions of **maximum variance** and project the data onto the top k of them.
- **Steps:** standardize, compute the covariance matrix, take its eigendecomposition (or the SVD of X), sort by eigenvalue, project.
- **Explained variance ratio:** $\lambda_i/\sum\lambda$. Pick k to keep 90–95% of the variance, or use a scree plot.
- **Variants:** Incremental PCA, **Kernel PCA** (non-linear), Sparse PCA, Randomized PCA, Probabilistic PCA.
- **Strengths:** fast, deterministic, decorrelates features, denoises, reversible.
- **Weaknesses:** linear only; components are hard to interpret; **needs scaling**; sensitive to outliers; maximizing variance may not help the actual task.
- **Use cases:** preprocessing, visualization, compression, eigenfaces, removing multicollinearity.

### 25.3 Other Linear Methods
- **LDA:** a **supervised** method that maximizes class separability; gives at most C−1 components.
- **Truncated SVD:** works on sparse matrices directly. Used for LSA on TF-IDF.
- **ICA (Independent Component Analysis):** finds statistically independent sources (the cocktail-party problem, EEG).
- **NMF (Non-negative Matrix Factorization):** parts-based, interpretable. Used for topic models and images.
- **Factor analysis:** a latent-variable model with per-feature noise. Used in psychometrics.
- **Random projection:** fast, with guarantees from the Johnson-Lindenstrauss lemma.

### 25.4 Non-linear Methods (Manifold Learning)
| Method | Idea | Strengths | Weaknesses |
|---|---|---|---|
| **t-SNE** | Keeps local neighborhoods (KL between neighbor probabilities) | Beautiful cluster visualizations | **Visualization only**; slow; distances between clusters and cluster sizes mean nothing; depends on perplexity; can't embed new points |
| **UMAP** | Fuzzy topological graph | Faster than t-SNE; keeps more global structure; can transform new data | Hyperparameter-sensitive (n_neighbors, min_dist) |
| Isomap | Geodesic distances | Unrolls manifolds | Sensitive to noise |
| LLE | Local linear reconstructions | Manifolds | Fragile |
| MDS | Preserves pairwise distances | Classic | $O(n^2)$ |
| **Autoencoders** | A neural bottleneck | Flexible, non-linear, scalable | Needs data and tuning |

---

## 26. Anomaly Detection

| Approach | Methods | Notes |
|---|---|---|
| Statistical | Z-score, IQR, Grubbs, Mahalanobis distance, Elliptic Envelope | Simple; assume a distribution |
| **Isolation Forest** | Anomalies are isolated by fewer random splits (a short path length) | Fast, scalable; **a strong default** |
| **Local Outlier Factor (LOF)** | Compares local density with the neighbors' | Finds local anomalies |
| One-Class SVM | Learns a boundary around normal data | Sensitive to kernel and ν |
| Clustering-based | DBSCAN noise points, distance to the nearest centroid | — |
| **Autoencoders** | High reconstruction error means an anomaly | Complex data (images, sequences) |
| Time-series | Residuals from a forecast, seasonal-hybrid ESD, change-point detection | — |
| Supervised | A classifier, when labeled anomalies exist | Extreme imbalance |

Point, contextual and collective anomalies differ. Evaluate with precision@k and PR-AUC. **Novelty detection** trains on clean data; **outlier detection** trains on contaminated data.

---

## 27. Association Rules & Recommender Systems

### 27.1 Association Rule Mining (Market Basket Analysis)
- **Support:** $P(A\cap B)$. **Confidence:** $P(B|A)$. **Lift:** $\frac{P(B|A)}{P(B)}$, where > 1 means a positive association.
- **Algorithms:** **Apriori** (prunes using the rule that subsets of frequent itemsets are frequent), **FP-Growth** (faster; no candidate generation), Eclat.
- **Use cases:** retail cross-selling, store layout, web usage patterns.

### 27.2 Recommender Systems
| Approach | How it works | Pros | Cons |
|---|---|---|---|
| Popularity | Recommend top items | Simple baseline | Not personalized |
| **Content-based** | Items similar to ones the user liked (by features) | No cold start for items; transparent | Narrow (filter bubble); needs features |
| **User-based CF** | Similar users liked X | Serendipity | Sparse; scales badly |
| **Item-based CF** | Items co-liked with ones you liked | More stable than user-based | Cold start |
| **Matrix factorization** (SVD, ALS, FunkSVD) | $R \approx UV^T$ latent factors | Scalable; captures latent tastes | Cold start; linear |
| Implicit feedback (ALS, BPR) | Clicks and views, not ratings | Realistic data | Negative sampling is tricky |
| Factorization Machines, Wide & Deep, DeepFM | Feature interactions + memorization | Uses side information | Complex |
| **Two-tower models** | Separate user and item encoders + ANN retrieval | Industry-scale retrieval | Needs a lot of data |
| Sequential (GRU4Rec, SASRec, BERT4Rec) | Next item from the session history | Dynamic interests | — |
| Graph-based (PinSage, LightGCN) | User-item graph | High-order signals | — |
| Hybrid | Combinations | The best of each | Complexity |

- **Industry architecture:** **candidate generation (retrieval) → ranking → re-ranking** (diversity, business rules).
- **Challenges:** cold start, sparsity, popularity bias, feedback loops, scalability, evaluation (offline metrics vs. online A/B).

---

## 28. Semi-supervised, Self-supervised & Other Paradigms
- **Semi-supervised:** self-training / pseudo-labeling, co-training, label propagation, consistency regularization (FixMatch, MixMatch).
- **Self-supervised:** pretext tasks; **contrastive learning** (SimCLR, MoCo, CLIP), non-contrastive methods (BYOL, DINO), masked modeling (BERT, MAE).
- **Active learning:** uncertainty sampling, query-by-committee, expected model change.
- **Weak supervision:** labeling functions (Snorkel), distant supervision.
- **Transfer learning:** pretrain, then fine-tune; domain adaptation.
- **Multi-task learning:** shared representations across several objectives.
- **Meta-learning:** "learning to learn" (MAML, prototypical networks) for few-shot problems.
- **Online learning:** incremental updates, concept drift handling (the River library).
- **Federated learning:** train across devices without centralizing data (FedAvg).
- **Multi-label versus multi-class:** multi-label uses independent sigmoids, binary relevance or classifier chains.


---

# PART V — DEEP LEARNING

## 29. Neural Network Fundamentals

### 29.1 The Neuron and the MLP
- **A neuron:** $a = g(w^Tx + b)$, where $g$ is the activation function.
- **A multi-layer perceptron (MLP)** stacks fully connected (dense) layers: input → hidden layers → output.
- **Universal approximation theorem:** one hidden layer with enough neurons can approximate any continuous function. **Depth** makes that far more efficient, because deep networks build hierarchical features.
- **Parameter count of a dense layer:** $(n_{in}+1)\times n_{out}$.

### 29.2 Activation Functions
| Activation | Formula | Range | Pros | Cons / use |
|---|---|---|---|---|
| Sigmoid | $1/(1+e^{-x})$ | (0,1) | Probability-like | **Vanishing gradients**; not zero-centered. Use for binary outputs and gates |
| Tanh | $\frac{e^x-e^{-x}}{e^x+e^{-x}}$ | (−1,1) | Zero-centered | Vanishing gradients. Used in RNNs |
| **ReLU** | $\max(0,x)$ | [0,∞) | Simple; no saturation for x > 0; sparse | **Dying ReLU**. The default for hidden layers |
| Leaky ReLU / PReLU | $\max(\alpha x, x)$ | ℝ | Fixes dying ReLU | — |
| ELU / SELU | Exponential for x < 0 | — | Smooth; SELU self-normalizes | Slower |
| **GELU** | $x\Phi(x)$ | — | Smooth | **The transformer default** (BERT, GPT) |
| **Swish / SiLU** | $x\sigma(x)$ | — | Smooth, non-monotonic | EfficientNet, LLaMA (in SwiGLU) |
| **Softmax** | $e^{z_i}/\sum e^{z_j}$ | Probability simplex | — | Multi-class output layer |
| Linear | $x$ | ℝ | — | Regression output |

**Output layer cheat sheet:** regression uses linear + MSE; binary uses sigmoid + BCE; multi-class uses softmax + categorical CE; multi-label uses sigmoid per class + BCE.

### 29.3 Forward and Backward Propagation
- **Forward pass:** compute activations layer by layer, then the loss.
- **Backpropagation:** apply the chain rule from the output back to the input. For layer $l$: $\delta^{(l)} = (W^{(l+1)T}\delta^{(l+1)})\odot g'(z^{(l)})$, and $\frac{\partial L}{\partial W^{(l)}} = \delta^{(l)}a^{(l-1)T}$.
- **Automatic differentiation:** frameworks (PyTorch, JAX, TensorFlow) build a computational graph and run **reverse-mode autodiff**.
- **Computational graph:** forward computation is cached so the backward pass can reuse it; this caching is where memory goes during training.

### 29.4 Vanishing and Exploding Gradients
- **Cause:** repeated multiplication of gradients through many layers or time steps.
- **Fixes:** ReLU-family activations, **good initialization**, **batch/layer normalization**, **residual connections**, **gradient clipping** (for exploding gradients), LSTM/GRU gates.

### 29.5 Weight Initialization
- **Zero initialization is bad:** it creates a symmetry no one can break, so every neuron learns the same thing.
- **Xavier/Glorot:** $Var(W) = 2/(n_{in}+n_{out})$, for tanh and sigmoid.
- **He/Kaiming:** $Var(W) = 2/n_{in}$, for **ReLU**.
- Orthogonal initialization for RNNs. Pretrained weights are the best initialization of all.

---

## 30. Training Deep Networks

### 30.1 Optimizers
| Optimizer | Idea | Notes |
|---|---|---|
| SGD | $w \leftarrow w - \eta g$ | Often generalizes best (vision), but slow |
| **SGD + Momentum** | $v = \beta v + g;\ w \leftarrow w - \eta v$ | Speeds through ravines and dampens oscillation |
| Nesterov | Takes the gradient at the look-ahead point | Slightly better momentum |
| AdaGrad | Per-parameter learning rate $\propto 1/\sqrt{\sum g^2}$ | Good for sparse data; the learning rate decays to zero |
| RMSProp | An exponential moving average of $g^2$ | Fixes AdaGrad's decay; good for RNNs |
| **Adam** | Momentum (1st moment) + RMSProp (2nd moment) + bias correction | **The default**; β1 = 0.9, β2 = 0.999, lr ≈ 1e-3 |
| **AdamW** | Adam with **decoupled weight decay** | **The standard for transformers** |
| Others | LAMB/LARS (large batches), Lion, Adafactor (memory-efficient), Shampoo / SOAP / Muon (second-order flavored) | — |

### 30.2 Learning Rate
- The **single most important hyperparameter.** Find a good range with an **LR range test** (LR finder).
- **Schedules:** step decay, exponential decay, **cosine annealing**, **warmup + cosine/linear decay** (the transformer standard), one-cycle policy, cyclical learning rates, reduce-on-plateau.
- **Batch size:** larger batches give smoother gradients and need a higher learning rate (the linear scaling rule), but may generalize worse (sharp minima). Smaller batches are noisier and act as a regularizer.

### 30.3 Normalization
| Type | Normalizes over | Use |
|---|---|---|
| **Batch Norm** | The batch dimension, per channel | CNNs; behaves differently in train and eval; poor with small batches |
| **Layer Norm** | The features of each sample | **Transformers, RNNs**; independent of batch size |
| **RMSNorm** | Like LayerNorm without mean-centering | Modern LLMs (LLaMA); cheaper |
| Instance Norm | Per sample, per channel | Style transfer |
| Group Norm | Groups of channels | Small-batch vision (detection) |
| Weight Norm / Spectral Norm | The weights themselves | GAN stability |

**Pre-norm vs. post-norm:** pre-norm (normalize before attention or MLP) trains more stably in deep transformers.

### 30.4 Regularization in Deep Learning
- **Dropout** (p = 0.1–0.5; switched off at inference with inverted scaling), DropConnect, DropPath / stochastic depth.
- **Weight decay** (L2).
- **Early stopping.**
- **Data augmentation:** flips, crops, rotation, color jitter, **Mixup, CutMix, Cutout**, RandAugment for images; back-translation, synonym replacement and token masking for text; SpecAugment, time-stretching and added noise for audio.
- **Label smoothing:** soft targets such as 0.9/0.1 to prevent over-confidence.
- Gradient noise, ensembling, **knowledge distillation**.

### 30.5 Practical Training Recipe
1. **Overfit a tiny batch first** to prove the pipeline works and the loss can reach about 0.
2. Start from a known architecture and **pretrained weights**.
3. Use Adam/AdamW, an LR finder, warmup and cosine decay.
4. Monitor training and validation loss, gradient norms and activation statistics (TensorBoard, Weights & Biases).
5. Add regularization only once you are overfitting.
6. **Mixed precision** (FP16/BF16) for speed and memory; **gradient accumulation** for larger effective batches; **gradient checkpointing** to save memory.
7. Watch for loss = NaN: lower the learning rate, clip gradients, check the data, check numerics (log of 0).

### 30.6 Distributed Training & Efficiency
- **Data parallelism** (DDP), **model or tensor parallelism**, **pipeline parallelism**, **FSDP / ZeRO** (sharded optimizer states, gradients and parameters).
- **Inference efficiency:** **quantization** (INT8, INT4, GPTQ, AWQ), **pruning** (structured or unstructured), **knowledge distillation**, operator fusion, FlashAttention, KV caching, speculative decoding, ONNX, TensorRT.

---

## 31. Convolutional Neural Networks (CNNs)

### 31.1 Core Ideas
- **Inductive biases:** **local connectivity**, **weight sharing** and **translation equivariance**. These need far fewer parameters than an MLP on images.
- **A convolution layer:** a filter (kernel) slides across the input to produce feature maps.
  - **Output size** $= \lfloor\frac{W - K + 2P}{S}\rfloor + 1$ (W = input size, K = kernel size, P = padding, S = stride).
  - **Parameters** $= (K\times K\times C_{in} + 1)\times C_{out}$.
- **Padding:** 'valid' (none) or 'same' (keeps the size). **Stride:** downsamples.
- **Pooling:** max or average. Downsamples and gives some translation invariance. **Global average pooling** replaces fully connected layers at the end of the network.
- **Receptive field:** the input region that a neuron "sees". It grows with depth.
- **Specialized convolutions:** 1×1 (channel mixing, bottlenecks), **depthwise separable** (MobileNet; about 8–9× cheaper), dilated/atrous (larger receptive field; segmentation), transposed (upsampling), grouped.
- **Feature hierarchy:** early layers detect edges, middle layers textures and parts, late layers objects.

### 31.2 Landmark Architectures
| Model | Year | Key contribution |
|---|---|---|
| LeNet-5 | 1998 | The first practical CNN (digits) |
| **AlexNet** | 2012 | ReLU, dropout, GPUs. Started the deep learning era |
| VGG | 2014 | Deep stacks of simple 3×3 convolutions |
| GoogLeNet / Inception | 2014 | Multi-scale parallel branches, 1×1 bottlenecks |
| **ResNet** | 2015 | **Residual (skip) connections** $y = F(x) + x$, which made 100+ layer networks trainable |
| DenseNet | 2017 | Each layer connects to all earlier layers; feature reuse |
| MobileNet / ShuffleNet | 2017+ | Depthwise separable convolutions for mobile |
| SENet | 2017 | Squeeze-and-excitation channel attention |
| **EfficientNet** | 2019 | **Compound scaling** of depth, width and resolution |
| ConvNeXt | 2022 | A CNN modernized with transformer-era design choices |
| **Vision Transformer (ViT)** | 2020 | Image patches as tokens; wins with lots of data |

### 31.3 CNN vs. ViT
| | CNN | ViT |
|---|---|---|
| Inductive bias | Strong (locality) | Weak |
| Data needs | Fewer | Large (or self-supervised pretraining) |
| Global context | Limited, grows with depth | From the very first layer |
| Compute | Efficient | Quadratic in the number of patches |
| Best for | Small/medium data, edge devices | Large-scale pretraining |

---

## 32. Recurrent Networks & Sequence Models

### 32.1 Vanilla RNN
- $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t + b)$. The same weights are reused at every time step.
- **Backpropagation through time (BPTT):** unroll the network and backpropagate; truncated BPTT for long sequences.
- **Problems:** vanishing or exploding gradients, so it **can't learn long-range dependencies**; sequential processing can't be parallelized.

### 32.2 LSTM (Long Short-Term Memory)
- A **cell state** $c_t$ acts as a "conveyor belt" through time, with additive updates that preserve gradients.
- **Gates** (sigmoid, values 0–1):
  - **Forget gate** $f_t$: what to erase from the cell.
  - **Input gate** $i_t$: what new information to write.
  - **Output gate** $o_t$: what to expose as the hidden state.
- $c_t = f_t\odot c_{t-1} + i_t\odot\tilde c_t$, and $h_t = o_t\odot\tanh(c_t)$.

### 32.3 GRU (Gated Recurrent Unit)
- Two gates (**reset** and **update**) and no separate cell state. Fewer parameters and faster than an LSTM, with similar performance.

### 32.4 Sequence Architectures
- **Many-to-one** (sentiment), **one-to-many** (image captioning), **many-to-many**, aligned (POS tagging) or unaligned (translation).
- **Bidirectional RNNs:** read the sequence both ways. Useful when the whole sequence is available up front (NER).
- **Stacked / deep RNNs.**
- **Seq2Seq (encoder-decoder):** the encoder squeezes the input into a context vector that the decoder generates from. This **bottleneck** is what motivated attention.
- **Teacher forcing:** feed the ground-truth previous token during training. **Exposure bias** is the mismatch this creates at inference time.
- **Decoding:** greedy, **beam search**, sampling (temperature, top-k, top-p/nucleus).
- **Temporal Convolutional Networks (TCNs):** causal dilated convolutions as a parallelizable alternative.
- **State-space models (S4, Mamba):** linear-time sequence models that compete with transformers on long sequences.

---

## 33. Attention & Transformers

### 33.1 Attention
- **The idea:** let each output position look at **every** input position, weighted by relevance.
- **Bahdanau (additive)** and **Luong (multiplicative)** attention were first added to Seq2Seq RNNs.
- **Scaled dot-product attention:**
$$\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
  - **Query** (what I'm looking for), **Key** (what I contain), **Value** (what I return).
  - Dividing by $\sqrt{d_k}$ keeps the softmax from saturating when dot products get large.
- **Self-attention:** Q, K and V all come from the same sequence. **Cross-attention:** Q comes from the decoder, K and V from the encoder.
- **Multi-head attention:** several attention heads in parallel, each learning different relationships (syntax, coreference), then concatenated and projected.
- **Complexity:** $O(n^2 d)$, quadratic in sequence length. This is the main bottleneck.

### 33.2 The Transformer ("Attention Is All You Need", 2017)
**An encoder block:** multi-head self-attention → add & LayerNorm → feed-forward network (two layers with GELU) → add & LayerNorm.
**A decoder block:** **masked (causal)** self-attention → cross-attention to the encoder → FFN.

- **Positional encoding:** attention ignores order on its own, so position must be injected.
  - Sinusoidal (original), learned absolute, relative (T5), **RoPE** (rotary; used by LLaMA and most modern LLMs), ALiBi.
- **Residual connections plus LayerNorm** make deep stacks trainable.
- **Why transformers won:** fully parallel training, long-range dependencies in one step, and they scale extremely well.

### 33.3 Transformer Families
| Type | Architecture | Pretraining | Examples | Best for |
|---|---|---|---|---|
| **Encoder-only** | Bidirectional | Masked language modeling (MLM) | BERT, RoBERTa, DeBERTa, ELECTRA | Classification, NER, embeddings, retrieval |
| **Decoder-only** | Causal | Next-token prediction | GPT family, LLaMA, Claude, Mistral | **Generation, chat, general LLMs** |
| **Encoder-decoder** | Both | Span corruption, denoising | T5, BART | Translation, summarization |

### 33.4 Efficient Attention and Architecture Variants
- Sparse attention (Longformer, BigBird), linear attention (Performer, Linformer), **FlashAttention** (exact attention that is IO-aware: fast and memory-efficient).
- **Multi-Query / Grouped-Query Attention (MQA/GQA):** share keys and values across heads to shrink the KV cache.
- **Mixture of Experts (MoE):** a router sends each token to a few expert FFNs (Mixtral, Switch Transformer), adding parameters without adding compute per token.
- **KV caching:** reuse past keys and values during autoregressive generation.

---

## 34. Large Language Models (LLMs)

### 34.1 Tokenization
- **BPE** (byte-pair encoding: GPT), **WordPiece** (BERT), **SentencePiece/Unigram** (T5, LLaMA), byte-level BPE.
- Subword tokens balance vocabulary size against handling unseen words.

### 34.2 Embeddings
- **Static:** Word2Vec (CBOW, Skip-gram with negative sampling), GloVe (co-occurrence matrix), FastText (character n-grams). The famous "king − man + woman ≈ queen" arithmetic.
- **Contextual:** ELMo, BERT. The same word gets a different vector in each context.
- **Sentence embeddings:** Sentence-BERT and modern embedding models, used for semantic search and RAG.

### 34.3 The LLM Training Pipeline
1. **Pretraining:** next-token prediction over trillions of tokens. **Scaling laws** (Kaplan; Chinchilla) say loss falls predictably as a power law in parameters, data and compute; Chinchilla suggests roughly 20 tokens per parameter for compute-optimal training.
2. **Supervised fine-tuning (SFT) / instruction tuning:** on (instruction, response) pairs.
3. **Preference alignment:**
   - **RLHF:** train a reward model on human preference comparisons, then optimize the policy with **PPO** under a KL penalty to the SFT model.
   - **DPO** (direct preference optimization): no separate reward model; a simpler, stable classification-style loss.
   - Others: RLAIF / Constitutional AI, KTO, ORPO, GRPO.
4. **Reasoning training:** reinforcement learning with verifiable rewards (math, code) to encourage long chains of thought.

### 34.4 Adapting LLMs
| Method | Description | Cost |
|---|---|---|
| **Prompt engineering** | Zero-shot, few-shot (in-context learning), **chain of thought**, role and format instructions | Cheapest |
| **RAG (retrieval-augmented generation)** | Retrieve relevant documents (vector DB + embeddings + optional re-ranker) and put them in the prompt | Low; good for fresh or private knowledge; reduces hallucination |
| **PEFT** | **LoRA** (low-rank adapters $W + BA$), **QLoRA** (LoRA on a 4-bit base model), adapters, prefix/prompt tuning | Moderate |
| Full fine-tuning | Update every weight | Expensive |
| Distillation | Train a small model on a large model's outputs | — |

**When to use what:** prompting first, then RAG for knowledge, then fine-tuning for behavior, style or format.

### 34.5 Decoding Parameters
Temperature (lower is more deterministic), top-k, **top-p (nucleus)**, repetition penalty, beam search (translation), max tokens, stop sequences.

### 34.6 LLM Evaluation & Issues
- **Metrics:** perplexity, BLEU/ROUGE/METEOR (n-gram overlap), BERTScore, exact match and F1 (QA), pass@k (code), benchmarks (MMLU, GSM8K, HumanEval and so on), **LLM-as-judge**, human evaluation, Elo arenas.
- **RAG evaluation:** retrieval recall, context precision, faithfulness/groundedness, answer relevance.
- **Issues:** **hallucination**, bias, prompt injection, jailbreaks, context-length limits ("lost in the middle"), cost and latency, benchmark contamination.

### 34.7 Agents & Tool Use
LLMs that call tools and APIs (function calling), the ReAct pattern (reason → act → observe), planning, memory, multi-agent systems, and the Model Context Protocol (MCP) for connecting tools.

### 34.8 Multimodal Models
**CLIP** (contrastive image-text pretraining; enables zero-shot classification), vision-language models (LLaVA-style: a vision encoder feeding an LLM), speech models (Whisper), text-to-image (diffusion).

---

## 35. Generative Models

### 35.1 Autoencoders (AE)
- **Encoder → bottleneck (latent z) → decoder**, trained on reconstruction loss.
- **Variants:** undercomplete, **denoising**, sparse, contractive.
- **Uses:** dimensionality reduction, **anomaly detection**, denoising, pretraining.
- A plain autoencoder's latent space isn't regular enough to sample new data from.

### 35.2 Variational Autoencoders (VAE)
- The encoder outputs a **distribution** $q(z|x) = \mathcal N(\mu,\sigma^2)$.
- **Loss = reconstruction + KL**$(q(z|x)\|\mathcal N(0,I))$, which is the negative **ELBO**.
- The **reparameterization trick** $z = \mu + \sigma\odot\epsilon$ lets gradients flow through the sampling step.
- **Pros:** a smooth, continuous latent space; you can sample and interpolate; principled. **Cons:** **blurry** samples.
- **Variants:** β-VAE (disentanglement), VQ-VAE (discrete latents; used in many image and audio tokenizers), CVAE.

### 35.3 Generative Adversarial Networks (GANs)
- **A minimax game:** the generator G creates fakes from noise; the discriminator D tries to tell real from fake.
$$\min_G\max_D\ \mathbb E[\log D(x)] + \mathbb E[\log(1-D(G(z)))]$$
- **Problems:** **mode collapse**, training instability, vanishing gradients for G, no explicit likelihood, hard to evaluate.
- **Fixes and variants:** DCGAN (convolutional), **WGAN / WGAN-GP** (Wasserstein distance; more stable), spectral normalization, conditional GANs, Pix2Pix (paired image translation), **CycleGAN** (unpaired), **StyleGAN** (high-quality faces, style control), progressive GAN.
- **Evaluation:** **FID** (Fréchet Inception Distance; lower is better), Inception Score, precision and recall for generative models.

### 35.4 Diffusion Models
- **Forward process:** add Gaussian noise gradually over T steps until only noise remains.
- **Reverse process:** a network (usually a **U-Net** or a **diffusion transformer, DiT**) learns to **predict the noise** at each step and denoise.
- **DDPM** (the original), **DDIM** (faster deterministic sampling), score-based models / SDEs, **flow matching / rectified flow** (straighter paths and fewer steps).
- **Latent diffusion (Stable Diffusion):** run diffusion in a VAE's latent space for efficiency.
- **Conditioning:** text through cross-attention with CLIP or T5 embeddings; **classifier-free guidance** trades diversity for prompt adherence; ControlNet adds spatial control.
- **Pros:** **top sample quality**, stable training, mode coverage. **Cons:** slow sampling, which distillation and consistency models address.
- **Uses:** text-to-image, image editing and inpainting, video, audio, molecule and protein design.

### 35.5 Other Generative Models
- **Normalizing flows** (RealNVP, Glow): invertible transforms that give exact likelihoods.
- **Autoregressive models** (PixelCNN, WaveNet, GPT): exact likelihoods, sequential sampling.
- **Energy-based models.**

### 35.6 Generative Model Comparison
| Model | Sample quality | Diversity | Training stability | Sampling speed | Likelihood |
|---|---|---|---|---|---|
| VAE | Medium (blurry) | High | Stable | Fast | Lower bound |
| GAN | High | Mode collapse risk | **Unstable** | **Fast** | None |
| Diffusion | **Highest** | High | Stable | **Slow** (improving) | Approximate |
| Flow | Medium | High | Stable | Fast | **Exact** |
| Autoregressive | High | High | Stable | Slow (sequential) | **Exact** |

---

## 36. Graph Neural Networks (GNNs)
- **Data:** nodes, edges and their features. Tasks include **node classification**, **link prediction** and **graph classification**.
- **Message passing:** each node aggregates its neighbors' messages and updates its own representation; k layers reach k hops.
- **Models:** **GCN** (normalized neighbor averaging), **GraphSAGE** (neighbor sampling; inductive, works on unseen nodes), **GAT** (attention over neighbors), GIN (as expressive as the WL test), graph transformers.
- **Embeddings:** DeepWalk, node2vec (random walks + skip-gram).
- **Issues:** **over-smoothing** (deep GNNs make all nodes alike), over-squashing, scalability.
- **Use cases:** social networks, fraud rings, molecules and drug discovery, recommendations (PinSage), knowledge graphs, traffic.

---

## 37. Reinforcement Learning (RL)

### 37.1 Framework
- **Markov decision process (MDP):** states S, actions A, transitions P(s'|s,a), reward R, discount γ.
- **Policy** π(a|s); **return** $G_t = \sum\gamma^k r_{t+k}$.
- **Value function** $V^\pi(s)$ and **Q-function** $Q^\pi(s,a)$.
- **Bellman equation:** $Q(s,a) = r + \gamma\,\mathbb E[\max_{a'}Q(s',a')]$.
- **Exploration vs. exploitation:** ε-greedy, UCB, entropy bonuses, curiosity.

### 37.2 Algorithm Taxonomy
| Category | Algorithms | Notes |
|---|---|---|
| Dynamic programming | Value iteration, policy iteration | Need a known model |
| Monte Carlo | Learn from complete episodes | High variance |
| Temporal difference | **Q-learning** (off-policy), **SARSA** (on-policy), TD(λ) | Bootstrapping |
| **Deep Q-Networks (DQN)** | Experience replay, target networks; Double DQN, Dueling, Rainbow | Discrete actions; Atari |
| **Policy gradient** | REINFORCE; $\nabla J = \mathbb E[\nabla\log\pi(a|s)\cdot A]$ | Continuous actions; high variance |
| **Actor-critic** | A2C/A3C, **PPO** (clipped objective; the workhorse, also in RLHF), TRPO, **SAC** (max-entropy, off-policy), DDPG, TD3 | Continuous control |
| Model-based | Dyna, MuZero, Dreamer, world models | Sample-efficient |
| Offline RL | CQL, IQL, Decision Transformer | Learns from a fixed dataset |
| Imitation | Behavior cloning, inverse RL, GAIL | Learns from demonstrations |
| Multi-armed bandits | ε-greedy, UCB, Thompson sampling, contextual (LinUCB) | Single-step RL; ads, recommendations |

- **On-policy vs. off-policy:** on-policy learns from the current policy's own data; off-policy can reuse old data.
- **Challenges:** sample inefficiency, reward hacking, credit assignment, the sim-to-real gap, instability.
- **Use cases:** games (AlphaGo), robotics, recommendations, ad bidding, resource scheduling, **LLM alignment (RLHF)**, chip design, trading.


---

# PART VI — APPLIED DATA SCIENCE

## 38. NLP Pipeline

### 38.1 Text Preprocessing
Lowercasing, tokenization, stop-word removal, **stemming** (Porter; crude chopping) versus **lemmatization** (dictionary-based base forms), punctuation and HTML cleanup, handling emojis and URLs, normalization. **Modern transformers need little of this**, because their tokenizers handle raw text.

### 38.2 Text Representation
| Method | Description | Pros | Cons |
|---|---|---|---|
| Bag of Words | Word counts | Simple | Ignores order; sparse |
| N-grams | Word sequences | Some local order | Explodes in size |
| **TF-IDF** | $tf \times \log(N/df)$ | Downweights common words; strong baseline | No semantics |
| Word2Vec / GloVe / FastText | Static dense vectors | Semantics | One vector per word, regardless of context |
| **Transformer embeddings** | Contextual | State of the art | Compute |

### 38.3 NLP Tasks
- Text classification (sentiment, intent, topic), **NER**, POS tagging, dependency parsing.
- Question answering (extractive or generative), summarization (extractive or abstractive), machine translation.
- Topic modeling: **LDA (Latent Dirichlet Allocation)**, NMF, BERTopic.
- Semantic similarity and search, information retrieval (BM25 plus dense retrieval, hybrid search), coreference resolution, text generation.

---

## 39. Computer Vision Tasks
| Task | Output | Key models | Metric |
|---|---|---|---|
| Image classification | A label | ResNet, EfficientNet, ViT | Accuracy, top-5 |
| **Object detection** | Boxes + labels | **Two-stage:** R-CNN → Fast → **Faster R-CNN**; **one-stage:** **YOLO** family, SSD, RetinaNet (focal loss); **transformer:** DETR | **mAP**, IoU |
| Semantic segmentation | A class per pixel | **U-Net**, FCN, DeepLab | mIoU, Dice |
| Instance segmentation | A mask per object | Mask R-CNN, SAM (Segment Anything) | Mask AP |
| Pose estimation | Keypoints | OpenPose, HRNet | OKS / PCK |
| Tracking | Identities over frames | SORT, DeepSORT, ByteTrack | MOTA |
| OCR | Text | CRNN, TrOCR | Character error rate |
| Image generation | Images | Diffusion, GANs | FID |
| Face recognition | Identity | FaceNet (triplet loss), ArcFace | Verification accuracy |
| Depth estimation, 3D | Depth maps, point clouds, NeRF, Gaussian splatting | — | — |

**Key concepts:** **IoU** = intersection/union of boxes; **non-max suppression (NMS)** removes duplicate boxes; anchor boxes; feature pyramid networks; **transfer learning** from ImageNet or a foundation model.

---

## 40. Interpretability & Explainability

### 40.1 Global vs. Local
- **Global:** how the model behaves overall. **Local:** why it made *this one* prediction.

### 40.2 Methods
| Method | Scope | Description | Notes |
|---|---|---|---|
| Intrinsic models | Global | Linear coefficients, tree rules, GAMs/EBMs | Interpretable by design |
| Impurity feature importance | Global | Split gain in trees | Biased toward high-cardinality features |
| **Permutation importance** | Global | The drop in score when a feature is shuffled | Model-agnostic; misleads when features are correlated |
| **Partial dependence plots (PDP)** | Global | The average prediction as one feature varies | Assumes feature independence |
| ICE plots | Local | PDP for each individual sample | Shows heterogeneity |
| ALE plots | Global | Accumulated local effects | Handles correlated features |
| **SHAP** | Both | **Shapley values** from game theory: each feature's fair contribution; consistent and additive | TreeSHAP is fast; KernelSHAP is slow. **The industry standard** |
| **LIME** | Local | Fits a simple surrogate around one point | Can be unstable |
| Counterfactuals | Local | "What change would flip the prediction?" | Actionable recourse |
| Anchors | Local | Rules that are sufficient for the prediction | — |
| Global surrogate | Global | A simple model that mimics the black box | — |
| **Deep learning:** saliency maps, **Grad-CAM**, Integrated Gradients, attention visualization, probing, mechanistic interpretability | Local/Global | — | Attention weights are not necessarily explanations |

---

## 41. Fairness, Ethics & Privacy

### 41.1 Sources of Bias
Historical bias, representation (sampling) bias, measurement bias, aggregation bias, evaluation bias, deployment bias, feedback loops.

### 41.2 Fairness Metrics (often mutually incompatible)
- **Demographic parity:** equal positive rates across groups.
- **Equal opportunity:** equal TPR across groups.
- **Equalized odds:** equal TPR **and** FPR across groups.
- **Predictive parity / calibration:** equal precision, or equal calibration, across groups.
- **Individual fairness:** similar individuals get similar outcomes.
- **Impossibility theorem:** calibration and equalized odds can't both hold when base rates differ.
- **Mitigation:** pre-processing (reweighing), in-processing (fairness constraints, adversarial debiasing), post-processing (group-specific thresholds).

### 41.3 Privacy & Security
- **Differential privacy** (ε budget; DP-SGD), **federated learning**, k-anonymity, homomorphic encryption, secure multi-party computation.
- **Attacks:** adversarial examples (FGSM, PGD), data poisoning, model inversion, membership inference, model stealing, prompt injection.
- **Regulation:** GDPR (including a right to explanation), the EU AI Act, HIPAA, model cards and datasheets for datasets.

---

## 42. MLOps & Production ML

### 42.1 The ML Lifecycle
Problem framing → data collection and labeling → EDA → feature engineering → modeling → evaluation → deployment → monitoring → retraining.

**Problem framing comes first:** define the business metric, ask whether ML is needed at all, build a simple rule-based baseline, and translate the business objective into an ML objective and an evaluation metric.

### 42.2 Components
| Area | Concepts | Tools (examples) |
|---|---|---|
| Version control | Code, data and model versioning | Git, DVC, lakeFS |
| Experiment tracking | Parameters, metrics, artifacts | MLflow, Weights & Biases, Neptune |
| Feature store | Consistent features online and offline; prevents **training-serving skew** | Feast, Tecton |
| Pipelines / orchestration | Reproducible DAGs | Airflow, Kubeflow, Prefect, Dagster |
| Model registry | Staging → production promotion | MLflow Registry |
| Serving | **Batch** vs. **real-time** (REST/gRPC) vs. **streaming** vs. edge | FastAPI, BentoML, TorchServe, Triton, vLLM, SageMaker, Vertex AI |
| Containers | Reproducible environments | Docker, Kubernetes |
| CI/CD/CT | Tests for data, code and models; continuous training | GitHub Actions, Jenkins |
| Monitoring | Performance, drift, data quality, latency | Evidently, WhyLabs, Arize, Prometheus |

### 42.3 Deployment Strategies
Shadow deployment (runs in parallel with no effect), **canary release** (a small slice of traffic), blue-green, A/B testing, multi-armed bandits, rollback plans.

### 42.4 Drift
- **Data (covariate) drift:** $P(X)$ changes. Detect with PSI, KS tests, KL/JS divergence.
- **Concept drift:** $P(y|X)$ changes, so the relationship itself has shifted.
- **Label (prior) drift:** $P(y)$ changes.
- **Response:** monitor, alert, retrain on a schedule or when triggered, use online learning.
- **Population stability index (PSI):** under 0.1 is stable, 0.1–0.25 is moderate, over 0.25 is significant.

### 42.5 Testing ML Systems
Data validation (schema, ranges, nulls: Great Expectations, Pandera), unit tests for feature code, model performance thresholds, invariance and directional tests, fairness checks, load and latency tests.

### 42.6 Data Engineering Essentials for Data Scientists
- **SQL** (joins, window functions, CTEs, aggregations): essential.
- Data warehouses versus lakes versus lakehouses; ETL versus ELT; batch (Spark) versus streaming (Kafka, Flink).
- Python: pandas, NumPy, Polars; scikit-learn; PyTorch / TensorFlow / JAX; Hugging Face.
- Big data: Spark (PySpark), Dask, Ray.
- Formats: Parquet (columnar), Avro, JSON, CSV.

---

# PART VII — REFERENCE

## 43. Algorithm Selection Cheat Sheet

```
START
 │
 ├─ Do you have labels?
 │   ├─ YES → Supervised
 │   │    ├─ Target is continuous → REGRESSION
 │   │    │    ├─ Need interpretability / small data → Linear/Ridge/Lasso, GAM
 │   │    │    ├─ Tabular, best accuracy           → LightGBM / XGBoost / CatBoost
 │   │    │    └─ Images/text/audio                → Deep learning (pretrained)
 │   │    └─ Target is categorical → CLASSIFICATION
 │   │         ├─ Baseline / interpretable          → Logistic Regression, Decision Tree
 │   │         ├─ Text, small data                   → Naive Bayes, Linear SVM + TF-IDF
 │   │         ├─ Small/medium high-dimensional data → SVM (RBF)
 │   │         ├─ Tabular                            → Random Forest → Gradient Boosting
 │   │         └─ Unstructured                       → CNN / ViT / Transformer (fine-tune)
 │   └─ NO → Unsupervised
 │        ├─ Find groups  → K-Means (spherical), HDBSCAN (arbitrary shapes/noise), GMM (soft)
 │        ├─ Reduce dims  → PCA (linear), UMAP/t-SNE (visualize), Autoencoder
 │        ├─ Find outliers→ Isolation Forest, LOF, Autoencoder
 │        └─ Find rules   → Apriori / FP-Growth
 ├─ Sequential decisions with rewards → Reinforcement Learning / Bandits
 ├─ Time-ordered data → Baselines → ETS/ARIMA → GBM with lags → Deep forecasting models
 ├─ Generate new data → VAE / GAN / Diffusion / LLM
 └─ Causal question ("what if we do X?") → A/B test or causal inference, NOT plain prediction
```

### Rules of Thumb
1. **Always start with a simple baseline** (mean, majority class, logistic or linear regression).
2. **Tabular data → gradient boosting** is usually the strongest choice.
3. **Unstructured data → deep learning with transfer learning.**
4. **Little data → simpler models, strong priors, pretrained models, augmentation.**
5. When **interpretability is required**, use linear models, GAMs or shallow trees, plus SHAP.
6. When **latency is critical**, use linear models, small trees or distilled or quantized networks.

---

## 44. Master Tradeoff Tables

### 44.1 Supervised Algorithms
| Algorithm | Accuracy (tabular) | Interpretability | Training speed | Prediction speed | Needs scaling | Handles non-linearity | Missing values | Outlier robustness | Data size |
|---|---|---|---|---|---|---|---|---|---|
| Linear/Logistic Reg | ★★ | ★★★★★ | ★★★★★ | ★★★★★ | Yes | No (needs features) | No | Low | Any |
| KNN | ★★ | ★★★ | ★★★★★ (none) | ★ | **Yes** | Yes | No | Low | Small |
| Naive Bayes | ★★ | ★★★★ | ★★★★★ | ★★★★★ | No | Partly | Partly | Medium | Any |
| SVM (RBF) | ★★★ | ★ | ★★ | ★★★ | **Yes** | Yes | No | Medium | Small–medium |
| Decision Tree | ★★ | ★★★★★ | ★★★★ | ★★★★★ | No | Yes | Some impls | High | Any |
| Random Forest | ★★★★ | ★★ | ★★★ | ★★★ | No | Yes | Some impls | High | Any |
| Gradient Boosting | ★★★★★ | ★★ | ★★★ | ★★★★ | No | Yes | **Yes** (XGB/LGBM) | Medium | Medium–large |
| Neural Network | ★★★ (★★★★★ unstructured) | ★ | ★ | ★★★ | **Yes** | Yes | No | Low | **Large** |

### 44.2 Deep Learning Architectures
| Architecture | Data type | Strength | Weakness |
|---|---|---|---|
| MLP | Tabular, embeddings | Simple, universal | No structure bias; usually beaten by GBMs on tabular data |
| CNN | Images, audio, local patterns | Efficient, translation-equivariant | Limited global context |
| RNN/LSTM/GRU | Sequences | Constant memory per step, streaming | Sequential; long-range trouble |
| Transformer | Text, images, anything tokenized | Parallel, long-range, scales | $O(n^2)$; data-hungry |
| GNN | Graphs | Relational structure | Over-smoothing; scaling |
| Autoencoder / VAE | Any | Representations, anomalies | Blurry generations |
| GAN | Images | Sharp, fast sampling | Unstable training |
| Diffusion | Images, audio, video | Best quality | Slow sampling |
| SSM (Mamba) | Long sequences | Linear time | Newer ecosystem |

### 44.3 Key Conceptual Tradeoffs
| Tradeoff | One side | Other side |
|---|---|---|
| Bias ↔ Variance | Simple models underfit | Complex models overfit |
| Precision ↔ Recall | High threshold | Low threshold |
| Interpretability ↔ Accuracy | Linear models, trees | Ensembles, deep networks |
| Exploration ↔ Exploitation | Learn more | Use what you know |
| Batch size | Small: noisy, generalizes better | Large: fast, stable, may generalize worse |
| Learning rate | Low: slow, stable | High: fast, unstable |
| Model size ↔ Latency/cost | Bigger is more accurate | Smaller is cheaper and faster |
| Type I ↔ Type II errors | Lower α | Higher power |
| Online ↔ batch learning | Adapts quickly | Stable, reproducible |
| Parametric ↔ non-parametric | Efficient, assumption-heavy | Flexible, data-hungry |

---

## 45. Common Pitfalls
1. **Data leakage:** preprocessing before the split, target leakage, future information.
2. Using **accuracy on imbalanced data**.
3. **Random splits on time series** or grouped data.
4. Tuning on the test set (overfitting to it).
5. Not checking for **train-serving skew**.
6. Ignoring **calibration** when probabilities feed decisions.
7. Confusing **correlation with causation**.
8. **Multiple comparisons** and p-hacking; peeking at A/B tests.
9. Forgetting to scale features for distance- or gradient-based models.
10. Over-engineering: skipping the simple baseline.
11. Interpreting t-SNE cluster sizes or distances as meaningful.
12. Trusting impurity-based feature importances with high-cardinality features.
13. Ignoring the business cost of different errors.
14. Not monitoring models after deployment (drift).
15. Optimizing a proxy metric that doesn't move the business metric.

---

## 46. Interview Question Bank

### Statistics
1. Explain p-values to a non-technical person. What are common misinterpretations?
2. What is the Central Limit Theorem and why does it matter?
3. Type I vs. Type II errors: which is worse for cancer screening? For spam?
4. How do you compute sample size for an A/B test?
5. Confidence interval vs. credible interval?
6. When do you use a t-test, chi-square, ANOVA or Mann-Whitney?
7. What is Simpson's paradox? Give an example.
8. How do you handle multiple hypothesis testing?
9. MLE vs. MAP: how do they relate to regularization?
10. What is the bias-variance decomposition of MSE?
11. Explain Bayes' theorem with the medical-test example.
12. What are the OLS assumptions, and what happens when each is violated?
13. How would you detect and handle heteroscedasticity or multicollinearity?
14. What is a confounder? How do you estimate causal effects without an experiment?
15. What is CUPED? What is sample ratio mismatch?

### Machine Learning
16. Explain the bias-variance tradeoff with an example.
17. L1 vs. L2 regularization: why does L1 produce sparsity?
18. How does a random forest differ from gradient boosting?
19. XGBoost vs. LightGBM vs. CatBoost?
20. How does logistic regression work? Why not use linear regression for classification?
21. Explain the SVM kernel trick.
22. How do you handle imbalanced datasets?
23. ROC-AUC vs. PR-AUC: when should you use each?
24. Precision vs. recall: give business examples for each.
25. How does k-means work? What are its limitations? How do you choose k?
26. PCA: what does it do and when shouldn't you use it?
27. What is data leakage? Give three examples.
28. How do you do cross-validation for time series?
29. Explain how a decision tree chooses splits (Gini vs. entropy).
30. Why can't tree models extrapolate?
31. How does SHAP work?
32. Bagging vs. boosting vs. stacking?
33. What is the curse of dimensionality?
34. How do you choose an evaluation metric for a business problem?
35. Generative vs. discriminative models?

### Deep Learning
36. Explain backpropagation.
37. Why does ReLU help with vanishing gradients? What is dying ReLU?
38. Batch norm vs. layer norm: why do transformers use layer norm?
39. Adam vs. SGD: when would you prefer SGD?
40. What problem do residual connections solve?
41. Explain self-attention and why we scale by √d_k.
42. Why did transformers replace RNNs?
43. How do LSTMs solve vanishing gradients?
44. BERT vs. GPT: architecture and pretraining differences?
45. What is RLHF? How does DPO differ?
46. What is LoRA and why does it work?
47. RAG vs. fine-tuning: when would you use each?
48. VAE vs. GAN vs. diffusion?
49. What is dropout? How does it behave at inference?
50. How do you debug a network that won't train?

### Case Studies / System Design
51. Design a fraud detection system.
52. Design a recommendation system for an e-commerce site.
53. Design a search ranking system.
54. How would you predict customer churn end to end?
55. A metric dropped 10% overnight. How do you investigate?
56. How would you build a RAG chatbot over company documents and evaluate it?
57. How do you detect and handle model drift in production?

---

## 47. Learning Roadmap & Resources

### 47.1 Roadmap (≈ 9–12 months, part-time)
| Phase | Duration | Topics | Practice |
|---|---|---|---|
| **1. Foundations** | 4–6 weeks | Python, NumPy, pandas, SQL, linear algebra, calculus, probability | Solve SQL problems; implement matrix operations |
| **2. Statistics** | 4–6 weeks | Parts I–II: distributions, inference, testing, regression, A/B testing | Analyze real datasets; run simulated A/B tests |
| **3. Classical ML** | 8–10 weeks | Parts III–IV; scikit-learn | **Implement linear/logistic regression, a decision tree and k-means from scratch**; Kaggle tabular competitions |
| **4. Deep Learning** | 8–10 weeks | §29–33, PyTorch | Build an MLP, CNN, LSTM and a transformer from scratch; fine-tune a pretrained model |
| **5. Specialization** | 6–8 weeks | Pick one: NLP/LLMs, CV, time series, RecSys, RL, causal inference | 2–3 end-to-end portfolio projects |
| **6. Production** | 4 weeks | §42 MLOps | Deploy a model with an API, Docker, monitoring |
| **7. Interview prep** | Ongoing | §46 + case studies | Mock interviews, explaining concepts out loud |

### 47.2 Recommended Books
- **Statistics:** *Think Stats* (Downey); *Practical Statistics for Data Scientists* (Bruce & Bruce); *Statistical Rethinking* (McElreath, Bayesian); *All of Statistics* (Wasserman).
- **ML:** ***An Introduction to Statistical Learning (ISLR/ISLP)*** (free); *The Elements of Statistical Learning* (advanced, free); *Hands-On Machine Learning* (Géron); *Pattern Recognition and Machine Learning* (Bishop); *Probabilistic Machine Learning* (Murphy).
- **Deep learning:** *Deep Learning* (Goodfellow, Bengio, Courville); ***Dive into Deep Learning*** (d2l.ai, free, interactive); *Understanding Deep Learning* (Prince, free).
- **Causal inference:** *Causal Inference: The Mixtape* (Cunningham); *The Book of Why* (Pearl); *Causal Inference for the Brave and True* (free online).
- **A/B testing:** *Trustworthy Online Controlled Experiments* (Kohavi, Tang, Xu).
- **Math:** *Mathematics for Machine Learning* (Deisenroth et al., free).
- **Production:** *Designing Machine Learning Systems* (Chip Huyen).
- **RL:** *Reinforcement Learning: An Introduction* (Sutton & Barto, free).

### 47.3 Courses & Practice
- Andrew Ng's Machine Learning Specialization and Deep Learning Specialization.
- Stanford CS229 (ML), **CS231n** (vision), **CS224n** (NLP), CS236 (generative models).
- fast.ai *Practical Deep Learning for Coders*.
- Andrej Karpathy's *Neural Networks: Zero to Hero* (build GPT from scratch).
- StatQuest (Josh Starmer) for intuitive statistics and ML videos; 3Blue1Brown for linear algebra, calculus and neural networks.
- Hugging Face courses (NLP, diffusion, RL).
- Practice on Kaggle, the UCI ML Repository and Papers with Code.

### 47.4 Landmark Papers to Read
1. *Attention Is All You Need* (Vaswani et al., 2017)
2. *Deep Residual Learning* (ResNet, He et al., 2015)
3. *ImageNet Classification with Deep CNNs* (AlexNet, 2012)
4. *BERT* (Devlin et al., 2018) and *GPT-3: Language Models are Few-Shot Learners* (2020)
5. *XGBoost: A Scalable Tree Boosting System* (Chen & Guestrin, 2016)
6. *Adam: A Method for Stochastic Optimization* (Kingma & Ba, 2014)
7. *Dropout* (Srivastava et al., 2014) and *Batch Normalization* (Ioffe & Szegedy, 2015)
8. *Generative Adversarial Nets* (Goodfellow, 2014) and *Auto-Encoding Variational Bayes* (Kingma & Welling, 2013)
9. *Denoising Diffusion Probabilistic Models* (Ho et al., 2020)
10. *Playing Atari with Deep RL* (DQN, 2013) and *Proximal Policy Optimization* (2017)
11. *Training Language Models to Follow Instructions with Human Feedback* (InstructGPT, 2022)
12. *LoRA* (Hu et al., 2021) and *Direct Preference Optimization* (2023)
13. *A Unified Approach to Interpreting Model Predictions* (SHAP, 2017)
14. *Scaling Laws for Neural Language Models* (2020) and *Chinchilla* (2022)
15. *Retrieval-Augmented Generation* (Lewis et al., 2020)

---

### ✅ Mastery Self-Check
You've reached expert level when you can:
- [ ] Derive linear regression (closed form and gradient descent) and logistic regression's gradient by hand.
- [ ] Explain every metric in §17 and choose the right one for a business problem.
- [ ] Design, size, run and correctly analyze an A/B test, including the pitfalls.
- [ ] Say when correlation can and can't be read causally, and name the right causal method.
- [ ] Implement k-means, a decision tree, an MLP with backprop, and self-attention from scratch.
- [ ] Explain why gradient boosting dominates tabular data and transformers dominate unstructured data.
- [ ] Spot data leakage in someone else's pipeline.
- [ ] Take a problem from framing to a monitored production deployment.
- [ ] Explain any concept in this guide to a non-technical stakeholder in two minutes.

*Keep learning: the field moves fast, but these foundations stay the same.* 🚀
