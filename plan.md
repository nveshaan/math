## Phase 0: Diagnostic Gate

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
- Matrix calculus: gradients of `a^Tx`, `x^T A x`, `||Ax - b||^2`, `log det X`, `tr(AXB)`, trace identities
- Computational graphs, forward vs reverse mode, vector-Jacobian products
- Backpropagation derived for MLPs, then for softmax + cross-entropy
- Vanishing/exploding gradients as products of Jacobians (spectral radius, singular values, Lyapunov exponents)
- Implicit function theorem and implicit differentiation (deep equilibrium models, bilevel optimization, MAML, influence functions)
- Lagrange multipliers, equality and inequality constraints
- Basic ODEs (for neural ODEs and diffusion later)
- Optional: calculus of variations and functional derivatives (optimal posteriors in VI, gradient flows over distributions)

**Resources**

- Edelman & Johnson, _Matrix Calculus for ML_ (MIT 18.S096, free notes)
- Karpathy, _micrograd_ video
- Baydin et al., _Automatic Differentiation in ML: a Survey_
- MIT 18.02 or Khan Academy Multivariable Calculus for gaps

**Projects**

- Build micrograd, then an MLP with manual backprop in NumPy
- Gradient-check with finite differences
- Hand-derive softmax + cross-entropy gradient and verify

---

## Phase 2: Linear Algebra

- Norms: L1, L2, Frobenius, spectral, nuclear; induced norms
- Optional: Lipschitz continuity and sensitivity (layer Lipschitz bounds via spectral norm, spectral normalization)
- Inner product spaces, Gram-Schmidt, QR decomposition
- Positive (semi)definite matrices, Cholesky, Schur complement
- Spectral theorem and Rayleigh quotient
- Non-symmetric eigenproblems: spectral radius, Gershgorin circles, Perron-Frobenius (stochastic matrices); non-normal matrices and transient growth
- Representation analysis: SVD/PCA of activations, effective rank, CCA/CKA, Procrustes, subspace angles
- Pseudoinverse, least squares, ridge regression via SVD
- Low-rank approximation (Eckart-Young)
- Condition number and perturbation (links to Phase 5)
- Tensors, einsum, Kronecker products
- Block matrices, matrix inversion lemma (Woodbury)
- Matrix functions: exp, log, square root

**Resources**

- Strang, MIT 18.065 _Matrix Methods in Data Analysis and ML_
- Boyd & Vandenberghe, _VMLS_ (free)
- fast.ai _Computational Linear Algebra_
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
- Markov chains, stationary distributions (deeper treatment)

### Estimation and inference

- Maximum likelihood (MLE), MAP, Fisher information, Cramér-Rao bound
- Bayesian inference, conjugate priors (Beta-Binomial, Gaussian)
- Bias-variance decomposition
- Regularization as a prior (L2 = Gaussian, L1 = Laplace)
- Statistics for experiments: confidence intervals, bootstrap, paired tests across seeds, multiple comparisons, calibration
- Expectation-Maximization (EM), Gaussian mixture models

### Sampling

- Monte Carlo, importance sampling, rejection sampling
- MCMC: Metropolis-Hastings, Gibbs; intro to Hamiltonian MC
- Reparameterization trick (preview of VAEs)
- Gradient estimators for stochastic and discrete nodes: score-function (REINFORCE), Gumbel-softmax, straight-through, control variates

### Information theory

- Entropy, cross-entropy, KL divergence, mutual information
- Why cross-entropy loss = MLE
- Jensen's inequality, the ELBO, f-divergences (intro)
- Optional: mutual-information bounds (InfoNCE, variational bounds)

**Resources**

- Murphy, _Probabilistic ML: An Introduction_ (free PDF)
- Wasserman, _All of Statistics_
- Blitzstein & Hwang, _Introduction to Probability_ (for rigor gaps)
- Cover & Thomas, _Elements of Information Theory_ (selected chapters)
- Bishop, _Pattern Recognition and ML_ (Chapters 1-2, 9-11)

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
- Curvature tools: Hessian-vector products, Lanczos, Hutchinson trace estimator, Fisher vs Gauss-Newton
- Optional, about 1 week: Riemannian optimization primer (tangent spaces, Riemannian metrics, exp/log maps, Riemannian gradient descent with retractions); full treatment in 8d
- Preconditioning and modern optimizers: natural gradient, K-FAC, Shampoo, Muon
- Gradient clipping, learning rate warmup and decay

**Resources**

- Boyd & Vandenberghe, _Convex Optimization_ + Stanford EE364A videos
- Goh, "Why Momentum Really Works" (Distill)
- Bottou, Curtis, Nocedal, _Optimization Methods for Large-Scale ML_
- Bubeck, _Convex Optimization: Algorithms and Complexity_
- Ruder, "An overview of gradient descent optimization algorithms"
- Boumal, _An Introduction to Optimization on Smooth Manifolds_ (free; first chapters, for the Riemannian primer)

**Projects**

- GD, momentum, Adam on ill-conditioned quadratics and Rosenbrock
- Linear SVM via QP and via SGD
- Lasso via ISTA
- Loss-landscape visualization for a small network

---

## Phase 5: Numerical Analysis

**Core**

- Floating point, roundoff, overflow/underflow, catastrophic cancellation, stable softmax/log-sum-exp
- ODE solvers: IVPs, Euler, Runge-Kutta, stability (ResNets, neural ODEs, diffusion)
- Root finding: Newton-Raphson, fixed-point iteration
- Stability of iterations and linear dynamical systems: fixed points, eigenvalues vs the unit disk, Lyapunov functions

**Optional**

- Secant method
- Iterative solvers: Jacobi, Gauss-Seidel, conjugate gradient
- Power method, inverse iteration, QR algorithm for spectrum calculation
- Interpolation, splines, quadrature
- Quantization error and low-precision formats (bf16, fp8)

**Resources:** Heath, _Scientific Computing_; Rackauckas SciML course; MIT 18.335 notes.

**Project:** integrate a Neural ODE with your own RK4 solver.

---

## Phase 6: Fourier Analysis and Convolution

**Refresher first (1-2 hours):** the spectral theorem and orthogonal/unitary matrices from Phase 2. The DFT is a change of basis, so these ideas come back immediately.

- Complex exponentials, orthogonality, Fourier series
- Fourier transform and its properties: shift, scaling, differentiation, Parseval
- Convolution and the convolution theorem; convolution as the response of a linear time-invariant system
- Convolution vs cross-correlation (what CNN layers actually compute)
- DFT and FFT as a unitary change of basis; circulant matrices are diagonalized by the DFT (a direct link to the spectral theorem)
- Sampling, aliasing, Nyquist
- Windowing, STFT, wavelets (intro)
- Spectral bias and Fourier features (why networks learn low frequencies first; NTK link)
- Positional encodings: sinusoidal and RoPE as rotations in the complex plane
- Linear systems: impulse response, transfer function, z-transform; long convolutions via FFT (bridge to S4/Mamba in 7d)
- Graph Fourier transform (bridge to spectral GNNs in 8d)

**Resources**

- Osgood, _The Fourier Transform and Its Applications_ (Stanford EE261, free)
- Brunton & Kutz, _Data-Driven Science and Engineering_ (Fourier chapter, free)
- Smith, _Mathematics of the DFT_ (free)
- 3Blue1Brown, "But what is the Fourier transform?" (for intuition first)

**Projects**

- Write an FFT from scratch and check it against `numpy.fft`
- Convolution by direct sum vs FFT: verify equality, time both, and compare roundoff error (uses Phase 5)
- Plot a trained CNN filter's frequency response
- Random Fourier features approximating an RBF kernel
- Implement sinusoidal and RoPE encodings and visualize them as rotations

**Reading:** Tancik et al., "Fourier Features Let Networks Learn High Frequency Functions"; Rahaman et al., "On the Spectral Bias of Neural Networks"

---

## Phase 7: ML and DL Theory

### 7a. Core learning theory

- ERM, PAC learning, VC dimension, Rademacher complexity
- Bias-variance, double descent
- Kernels, RKHS, SVMs, Gaussian processes
- Optional: PAC-Bayes, compression bounds, information-theoretic generalization bounds
- _Resources:_ Shalev-Shwartz & Ben-David, _Understanding ML_; Hastie et al., _ESL_

### 7b. Deep learning theory

- Universal approximation, depth vs width, Barron's theorem
- Initialization and signal propagation (Xavier, He), normalization
- Jacobian spectra and dynamical isometry at initialization
- Neural tangent kernel, infinite-width limits, muP
- Scaling laws
- Optional: scaling analysis (power-law fitting, dimensional analysis, Laplace-method asymptotics)
- _Resources:_ Goodfellow, _Deep Learning_; Prince, _Understanding Deep Learning_ (free); Roberts & Yaida, _Principles of Deep Learning Theory_

### 7c. Generative models

- VAEs, GANs, normalizing flows
- Diffusion: SDEs, score matching, flow matching
- Optimal transport basics (Wasserstein)
- _Prerequisite note:_ if diffusion is your direction, do the stochastic calculus items in Phase 8a before the diffusion material here.
- _Resources:_ Lilian Weng's blog; Yang Song's score-based modeling tutorial

### 7d. Sequence models and transformers

- Attention as kernel smoothing, positional encodings (RoPE)
- State-space models (S4, Mamba) from linear systems (uses Phase 6)
- _Resources:_ Vaswani et al.; Gu et al. (S4); Karpathy's nanoGPT

### 7e. Reinforcement learning (introductory)

- MDPs, Bellman equations, dynamic programming, policy gradients
- _Resources:_ Sutton & Barto (free)
- For depth, continue with Phase 8c.

---

## Phase 8: Specialization Tracks

### 8a. Generative models / diffusion

- Measure theory basics: sigma-algebras, Radon-Nikodym, conditional expectation
- Brownian motion, martingales, Ito integral and Ito's lemma
- SDEs: OU process, Fokker-Planck equation, reverse-time SDE (Anderson)
- Girsanov and change of measure
- Score matching, denoising score matching, Tweedie's formula
- Langevin dynamics (bridges to 8e)
- Optimal transport: Kantorovich, Wasserstein, Sinkhorn, Benamou-Brenier
- Continuous normalizing flows, flow matching, Schrodinger bridges
- Optional: calculus of variations and gradient flows over distributions (Wasserstein gradient flows)
- _Resources:_ Oksendal, _Stochastic Differential Equations_; Sarkka & Solin, _Applied SDEs_ (free); Morters & Peres, _Brownian Motion_ (free); Peyre & Cuturi, _Computational Optimal Transport_ (free); Yang Song's blog
- _Papers:_ DDPM; Song et al. (score SDE); Lipman et al. (flow matching); Karras et al. (EDM)
- _Project:_ DDPM, then re-derive it as an SDE; flow matching on 2D data with a plotted vector field

### 8b. Theory of deep learning

- Real analysis: metric spaces, compactness, function spaces, RKHS
- Concentration: sub-Gaussian and sub-exponential variables, McDiarmid, matrix concentration
- Covering numbers, chaining
- High-dimensional probability and geometry
- Random matrix theory: Wishart, Marchenko-Pastur, semicircle law
- NTK, mean-field and feature-learning limits, muP
- Implicit bias, benign overfitting, double descent
- Statistical-physics methods (optional)
- Compressed sensing and sparse coding (sparse autoencoders): restricted isometry, L1 recovery, dictionary learning
- Optional: Lipschitz bounds and robustness (spectral norm control, Wasserstein-GAN constraints)
- Optional: piecewise-linear geometry of ReLU networks (counting linear regions)
- _Resources:_ Vershynin, _High-Dimensional Probability_ (free); Wainwright, _High-Dimensional Statistics_; Bach, _Learning Theory from First Principles_ (free); Roberts, Yaida & Hanin
- _Papers:_ Zhang et al. (rethinking generalization); Jacot et al. (NTK); Belkin et al. (double descent); Bartlett et al. (benign overfitting)
- _Project:_ Rademacher bound for a norm-bounded class; reproduce double descent in random-features regression and match the theory

### 8c. Reinforcement learning

- MDPs, Bellman operators as contractions (Banach fixed point)
- Value and policy iteration, approximate DP
- TD(lambda), eligibility traces, importance sampling
- Stochastic approximation (Robbins-Monro, ODE method)
- The deadly triad and function approximation theory
- Policy gradient theorem, natural gradients, TRPO and PPO derivations
- Bandits: regret, UCB, Thompson sampling
- Offline RL and distribution shift
- _Resources:_ Sutton & Barto (free); Agarwal et al., _RL: Theory and Algorithms_ (free); Lattimore & Szepesvari, _Bandit Algorithms_ (free); Bertsekas; Borkar
- _Papers:_ DQN, PPO, SAC, AlphaZero
- _Project:_ tabular Q-learning with a convergence argument, then PPO from scratch with the clipped objective derived

### 8d. Geometric deep learning

- Spectral graph theory: Laplacian, Cheeger inequality
- Message passing, Weisfeiler-Leman expressivity, oversmoothing
- Group theory, representation theory, Schur's lemma
- Equivariance: G-CNNs, steerable networks
- Lie groups and algebras (SO(3), SE(3)), spherical harmonics
- Smooth manifolds: charts, atlases, tangent spaces, Riemannian metrics
- Geodesics, exp/log maps, injectivity radius, normal coordinates, curvature
- Riemannian gradient and optimization on manifolds (retractions, Riemannian gradient descent); Karcher/Frechet means
- Homogeneous spaces and matrix manifolds: Grassmann, Stiefel, SPD matrices (affine-invariant and log-Euclidean metrics)
- Information geometry: Fisher metric on statistical manifolds, natural gradient, dual connections, exponential families as flat structures, KL divergence as a Bregman divergence
- _Resources:_ Bronstein et al., _Geometric Deep Learning_ (free); Hamilton, _Graph Representation Learning_ (free); Hall, _Lie Groups, Lie Algebras, and Representations_; Serre, _Linear Representations of Finite Groups_; Absil et al., _Optimization Algorithms on Matrix Manifolds_; Boumal, _An Introduction to Optimization on Smooth Manifolds_ (free); Lee, _Introduction to Riemannian Manifolds_; do Carmo, _Riemannian Geometry_; Amari, _Information Geometry and Its Applications_; Nielsen, "An Elementary Introduction to Information Geometry" (free, arXiv); Martens, "New Insights and Perspectives on the Natural Gradient Method"
- _Papers:_ Kipf & Welling; Gilmer et al.; Xu et al. (GIN); Cohen & Welling; Fuchs et al. (SE(3)-Transformers)
- _Project:_ GCN with filters tied to the Laplacian spectrum; a rotation-equivariant network with equivariance verified numerically; Riemannian gradient descent on the sphere and on SO(3) or a Grassmannian (Pymanopt or Geomstats), compared with a constrained Euclidean approach

### 8e. Bayesian / probabilistic ML

- Hierarchical models, exponential-family duality
- MCMC theory: ergodicity, detailed balance, mixing; HMC and Langevin
- Variational inference in depth: mean-field, SVI, reparameterization, flow posteriors
- Gaussian processes: kernels, sparse approximations, link to infinite-width networks
- Bayesian nonparametrics: Dirichlet and Chinese restaurant processes
- Approximate Bayes for deep nets: Laplace, SWAG, deep ensembles, SGMCMC
- _Resources:_ Gelman et al., _BDA3_ (free); Murphy, _Probabilistic ML: Advanced Topics_ (free); Rasmussen & Williams (free); Wainwright & Jordan (free); Betancourt's HMC paper
- _Papers:_ Kingma & Welling (VAE); Hoffman et al. (SVI); Welling & Teh (SGLD)
- _Project:_ HMC from scratch vs Metropolis-Hastings on a correlated Gaussian; a VAE with the ELBO derived by hand

### 8f. Optimization research

- Convex analysis: subgradients, Fenchel duality, proximal operators
- First-order theory: lower bounds, acceleration via Lyapunov and estimate sequences
- Mirror descent and Bregman geometry
- Variance reduction (SVRG, SAGA)
- Nonconvex analysis: PL and KL conditions, saddle escape
- Adaptive and second-order methods: Adam convergence issues, Shampoo, K-FAC, Muon
- Online learning: regret, FTRL, online-to-batch
- Continuous-time views: gradient flow, SDE models of SGD, edge of stability
- Game theory and minimax: extragradient, GAN training dynamics
- Optional: heavy-tailed gradient noise and extreme-value statistics
- _Resources:_ Nesterov; Bubeck (free); Beck, _First-Order Methods in Optimization_; Hazan, _Online Convex Optimization_ (free); Cesa-Bianchi & Lugosi
- _Papers:_ Reddi et al. (Adam convergence); Jin et al. (saddle escape); Cohen et al. (edge of stability); Daskalakis et al. (optimism in GANs)
- _Project:_ prove O(1/k^2) for Nesterov, then run controlled Adam vs SGD vs Shampoo-style experiments and compare with the theory