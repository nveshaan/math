**Assumed base:** GATE DA Linear Algebra, Probability & Statistics, and single-variable Calculus & Optimization.

**Goal:** be able to read DL/ML papers and derive things yourself.
**Pace:** about 10 hours/week gives roughly 6-7 months.

**Rules**
1. Code every topic in NumPy/PyTorch. If you can't simulate it, you don't own it.
2. Derive on paper first, then verify numerically.
3. One-page cheat sheet per phase.
4. After each phase, read and annotate one real paper that uses it.

---

## Phase 0:

- [ ] Compute an SVD by hand for a 2x2 matrix and explain it geometrically
- [ ] Explain eigendecomposition vs SVD, and when each applies
- [ ] Derive the variance of a sum of dependent random variables
- [ ] State Bayes' theorem and the CLT precisely, with conditions
- [ ] Write the Taylor expansion of a single-variable function and use it to classify a minimum

---

## Phase 1: Multivariable Calculus, Matrix Calculus, Autodiff

- Partial derivatives, gradient, directional derivative
- Jacobian and Hessian
- Multivariable chain rule
- Multivariable Taylor expansion (basis of Newton's method and loss-landscape analysis)
- Multiple integrals and change of variables (needed for probability densities)
- Matrix calculus: gradients of  `a^Tx`, `x^T A x`, `||Ax - b||^2`, `log det X`, `tr(AXB)`, trace identities
- Computational graphs, forward vs reverse mode, vector-Jacobian products
- Backpropagation derived for MLPs, then for softmax + cross-entropy
- Lagrange multipliers, equality and inequality constraints
- Basic ODEs (for neural ODEs and diffusion later)

**Resources**
- Edelman & Johnson, *Matrix Calculus for ML* (MIT 18.S096, free notes)
- Karpathy, *micrograd* video
- Baydin et al., *Automatic Differentiation in ML: a Survey*
- MIT 18.02 or Khan Academy Multivariable Calculus for gaps

**Projects**
- Build micrograd, then an MLP with manual backprop in NumPy
- Gradient-check with finite differences
- Hand-derive softmax + cross-entropy gradient and verify

---

## Phase 2: Linear Algebra

- Norms: L1, L2, Frobenius, spectral, nuclear; induced norms
- Inner product spaces, Gram-Schmidt, QR decomposition
- Positive (semi)definite matrices, Cholesky, Schur complement
- Spectral theorem and Rayleigh quotient
- Pseudoinverse, least squares, ridge regression via SVD
- Low-rank approximation (Eckart-Young)
- Condition number and perturbation (links to Phase 5)
- Matrix functions: exp, square root
- Tensors, einsum, Kronecker products
- Block matrices, matrix inversion lemma (Woodbury)

**Resources**
- Strang, MIT 18.065 *Matrix Methods in Data Analysis and ML*
- Boyd & Vandenberghe, *VMLS* (free)
- fast.ai *Computational Linear Algebra*
- Trefethen & Bau (later, selected chapters)

**Projects**
- PCA via SVD on MNIST; compare with eigendecomposition of covariance
- Least squares via normal equations vs QR vs SVD; show the numerical differences
- Image compression with truncated SVD
- LoRA-style low-rank adaptation of a small matrix

---

## Phase 3: Probability and Statistics

### Multivariate Probability
- Multivariate Gaussian: marginals, conditionals, Mahalanobis distance
- Concentration inequalities: Markov, Chebyshev, Chernoff, Hoeffding
- Law of large numbers (rigorous), modes of convergence (intro)
- Moment generating functions, transformations of random variables
- Exponential family and sufficient statistics
- Markov chains, stationary distributions

### Estimation and inference
- Maximum likelihood (MLE), MAP, Fisher information
- Bayesian inference, conjugate priors (Beta-Binomial, Gaussian)
- Bias-variance decomposition
- Regularization as a prior (L2 = Gaussian, L1 = Laplace)
- Expectation-Maximization (EM), Gaussian mixture models

### Sampling
- Monte Carlo, importance sampling, rejection sampling
- MCMC: Metropolis-Hastings, Gibbs; intro to Hamiltonian MC
- Reparameterization trick (preview of VAEs)

### Information theory
- Entropy, cross-entropy, KL divergence, mutual information
- Why cross-entropy loss = MLE
- Jensen's inequality, the ELBO, f-divergences (intro)

**Resources**
- Murphy, *Probabilistic ML: An Introduction* (free PDF)
- Wasserman, *All of Statistics*
- Blitzstein & Hwang, *Introduction to Probability* (for rigor gaps)
- Cover & Thomas, *Elements of Information Theory* (selected chapters)
- Bishop, *Pattern Recognition and ML* (Chapters 1-2, 9-11)

**Projects**
- MLE and MAP for Gaussian and logistic regression
- GMM with EM from scratch
- Metropolis-Hastings sampler
- Derive the ELBO and verify numerically on a toy model

---

## Phase 4: Optimization

- Convex sets/functions, first- and second-order conditions
- Gradient descent: convergence for smooth, strongly convex functions
- Condition number and why GD zigzags
- Momentum and Nesterov acceleration
- SGD: noise, minibatches, step-size schedules, convergence rates
- Adaptive methods: AdaGrad, RMSProp, Adam, AdamW
- Newton and quasi-Newton (BFGS, L-BFGS), conjugate gradient
- Duality, KKT conditions, SVM as a QP
- L1 regularization, proximal gradient (ISTA)
- Non-convex landscapes: saddle points, sharpness, flat minima
- Preconditioning and modern optimizers: natural gradient, K-FAC, Shampoo, Muon
- Gradient clipping, learning rate warmup and decay

**Resources**
- Boyd & Vandenberghe, *Convex Optimization* + Stanford EE364A videos
- Goh, "Why Momentum Really Works" (Distill)
- Bottou, Curtis, Nocedal, *Optimization Methods for Large-Scale ML*
- Bubeck, *Convex Optimization: Algorithms and Complexity*
- Ruder, "An overview of gradient descent optimization algorithms"

**Projects**
- GD, momentum, Adam on ill-conditioned quadratics and Rosenbrock
- Linear SVM via QP and via SGD
- Lasso via ISTA
- Loss-landscape visualization for a small network

---

## Phase 5: Numerical Analysis

- Floating point, roundoff, numerical overflow/underflow, catastrophic cancellation, stable softmax/log-sum-exp
- Root finding: Newton-Raphson, secant, fixed-point iteration
- Iterative solvers: Jacobi, Gauss-Seidel, conjugate gradient
- Power method, Inverse iteration, QR algorithm for spectrum calculation
- ODE solvers: IVPs, Euler, Runge-Kutta, stability (ResNets, neural ODEs, diffusion)
- Interpolation, splines, quadrature

**Resources:** Heath *Scientific Computing*; Rackauckas SciML course; MIT 18.335 notes.
**Project:** integrate a Neural ODE with your own RK4 solver.

---

## Phase 6: ML and DL Theory

### 6a. Core learning theory
- ERM, PAC learning, VC dimension, Rademacher complexity
- Bias-variance, double descent
- Kernels, RKHS, SVMs, Gaussian processes
- *Resources:* Shalev-Shwartz & Ben-David *Understanding ML*; Hastie et al. *ESL*

### 6b. Deep learning theory
- Universal approximation, depth vs width, Barron's theorem
- Initialization and signal propagation (Xavier, He), normalization
- Neural tangent kernel, infinite-width limits, muP
- Scaling laws
- *Resources:* Goodfellow *Deep Learning*; Prince *Understanding Deep Learning* (free); Roberts & Yaida *Principles of Deep Learning Theory*

### 6c. Generative models
- VAEs, GANs, normalizing flows
- Diffusion: SDEs, score matching, flow matching
- Optimal transport basics (Wasserstein)
- *Resources:* Lilian Weng's blog; Yang Song's score-based modeling tutorial

### 6d. Sequence models and transformers
- Attention as kernel smoothing, positional encodings (RoPE)
- State-space models (S4, Mamba) from linear systems
- *Resources:* Vaswani et al.; Gu et al. (S4); Karpathy's nanoGPT

### 6e. Reinforcement learning
- MDPs, Bellman equations, dynamic programming, policy gradients
- *Resources:* Sutton & Barto (free)

---

## Phase 7: Advanced Foundations

- **Real analysis and measure theory:** needed for rigorous probability and SDEs
- **Stochastic calculus:** Brownian motion, Ito's lemma (diffusion models)
- **Information geometry and group theory:** natural gradient, equivariant networks
- **Random matrix theory and statistical physics:** weight spectra, loss landscapes
- **Spectral graph theory:** GNNs
- **Compressed sensing and sparse coding:** sparse autoencoders

---

## Progress Checklist

**Calculus and Autodiff**
- [ ] Hand-derive backprop for a 2-layer MLP
- [ ] Compute a Jacobian-vector and vector-Jacobian product
- [ ] Gradient of `log det X` and `tr(AXB)`

**Linear Algebra**
- [ ] Derive PCA from scratch
- [ ] Prove Eckart-Young (or sketch it)
- [ ] Explain condition number and why it slows GD

**Probability and Statistics**
- [ ] Derive MLE for Gaussian and logistic regression
- [ ] Explain why cross-entropy = negative log-likelihood
- [ ] Derive the ELBO and the EM updates

**Optimization**
- [ ] Prove GD convergence for a smooth convex function
- [ ] Derive KKT conditions for an SVM
- [ ] Explain why Adam beats SGD on some problems and not others

**Capstone**
- [ ] Implement a small transformer or diffusion model from scratch and explain the math of every component
