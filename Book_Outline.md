# Nonlinear Dynamics and the Analysis of Real Time Series
### A Sceptic's Toolkit: From Deterministic Chaos to Probabilistic Forecast Evaluation

*Proposed outline for an online book based on the lecture course by Hailiang Du.*

---

## How this outline is organised

The book is **not** structured lecture-by-lecture. Instead it follows the intellectual arc that runs through the course — from idealised mathematical systems, through the confrontation with imperfect real data, to the modelling, prediction, and ultimately the *evaluation* of forecasts made with models we know to be wrong.

Three editorial decisions shape the reorganisation:

1. **Consolidation of repeated material.** Several themes recur across lectures (the Fibonacci/rabbit map, the definition of chaos, recurrence, the Lorenz '63 system, the ensemble-mean cautionary tale). Each is given a single authoritative home and referenced elsewhere as a running example.
2. **Theory before its first serious use.** Hypothesis testing, stationarity, and linear algebra are pulled forward so they are available when forecast diagnostics, model-class decisions, and uncertainty-growth analysis need them.
3. **"Expand:" notes.** Because the goal is a *book* (far more detailed than slides), each chapter flags the theorems, derivations, and worked examples that should be developed in full — including proofs and intermediate algebra that the slides only gesture at.

A source-lecture map appears at the end so nothing from the slides is lost.

---

## Front Matter

- **Preface** — the aims of the course; intended audience (graduate students with some statistics/coding); the "two houses" framing (Mathematics: *"the truth is out there"* vs Physics/Statistics: *"there is no spoon"*); how to read the book; the role of the computer labs.
- **Notation and Conventions** — state vectors, maps vs flows, the Jacobian, norms, probability densities, scoring-rule sign convention ("smaller is better").
- **Prerequisites and How to Use This Book** — minimal linear algebra, probability, and programming assumed; pointers to the appendices.

---

# Part I — Orientation: Systems, Data, Models, and the Limits of Knowledge

### Chapter 1. What This Book Is About
- 1.1 The modeller's predicament: *"All theorems are true, all models are wrong, all data are inaccurate — what are we to do?"*
- 1.2 The two houses: mathematics vs physics/statistics; the statistician's freedom to move between them.
- 1.3 Four aims of analysing real time series: to **understand**, to **model**, to **forecast**, and to **support decisions** — and why these need different tools.
- 1.4 What the reader should take away: a geometric view of nonlinear time series; an expanded toolkit; a focus on **information content** and **model inadequacy**.
- 1.5 **The Modeller's Mantra.** *Expand:* turn the slide's list of seductive one-liners ("this is better than nothing", "normality is always a good first approximation", "we are following the science", …) into a short critical commentary on each fallacy.

### Chapter 2. Time Series, Systems, and Observations
- 2.1 What is — and is not — a time series; data indexed in time order; the ubiquity of time series (observations, model simulations, or both for the same "time").
- 2.2 The central distinction: **system** vs **time series** vs **model** vs **model-generated series**. *Expand:* a worked diagram and concrete example clarifying each object.
- 2.3 Measurement and uncertainty: why an observation is never exact, and what "the true value" means.
- 2.4 Deterministic vs stochastic dynamics: "how would I play dice?"; AR(1) `x_{i+1}=0.7x_i+ε_i` vs the population map `x_{i+1}=4x_i(1−x_i)`; "random?" vs "unpredictable?".
- 2.5 What "nonlinear" means: the "non-elephant" problem; why statisticians love linear systems (under linear dynamics, Gaussian uncertainty stays Gaussian). *Expand:* prove the Gaussian-preservation claim for linear maps.

---

# Part II — Deterministic Nonlinear Dynamical Systems

### Chapter 3. The Language of Dynamical Systems
- 3.1 State, state space, dynamics, and the initial condition.
- 3.2 Maps (discrete time, `x_t = F^t(x_0)`, `t ∈ ℤ`) and flows (continuous time, `dx/dt = F(x)`, `t ∈ ℝ`).
- 3.3 Orbits and trajectories; fixed points `F(x*) = x*`; periodic orbits of period *p*; aperiodic orbits. *Expand:* formal definitions of iterates `F^p`, periodic vs aperiodic, with examples.
- 3.4 Basins of attraction; attractors (an attractor exists if `f(R) ⊂ R` for some region *R*). *Expand:* precise definitions and small examples.
- 3.5 Observation functions `s_t = x_t + ε_t`; **observational noise** (affects observations only) vs **dynamical noise** `x_t = F^t(x_0, δ_t)` (affects states too); why a noise-free model is a fiction.
- 3.6 A caution: a digital computer is a finite-state machine, so every iterated map is *asymptotically periodic*.

### Chapter 4. One-Dimensional Maps and the Route to Chaos
- 4.1 The rabbit/Fibonacci map (Leonardo of Pisa, 1202): mature/young bookkeeping, the sequence 1,1,2,3,5,8,…, "two is not enough information", and the golden mean `α = (1+√5)/2`. *Expand:* write the map as a 2×2 linear system and derive the growth rate from its eigenvalues.
- 4.2 From unbounded growth to finite resources: deriving the logistic map `x_{i+1} = a x_i (1−x_i)`.
- 4.3 Fixed points and linear stability. *Expand:* Taylor expansion about `x*`, the stability criterion `|F'(x*)| < 1`, full derivation; how stability changes as *a* runs from 2 to 4.
- 4.4 Cobweb analysis and the second-iterate map `F^2`. *Expand:* derive the period-2 points and their stability for the logistic map.
- 4.5 The **bifurcation diagram**: period doubling, periodic windows, the special case `a = 4`; reading the diagram as an "unconditional distribution / climatology" (with a nod to climate change).
- 4.6 A small zoo of maps: the **Moran–Ricker map** `F(x) = x e^{a(1−x)}` (note its similarity to the logistic map), the **tent map**, and the **doubling (shift) map** `F(x) = 2x mod 1`. *Expand:* binary representation and symbolic dynamics of the shift map; where error growth comes from.
- 4.7 **Topological conjugacy**: relating the logistic (`a=4`), tent, and doubling maps via `x = sin²(θ)`. *Expand:* the full change of variables and what conjugacy preserves (and does not).
- 4.8 Finding **unstable** periodic orbits: why naive iteration reveals only stable ones, and how to locate the rest.

### Chapter 5. Two-Dimensional Maps, Attractors, and Fractals
- 5.1 The **Hénon map** (`a = 1.4`, `b = 0.3`).
- 5.2 Decomposition into a sequence of simple maps (bend, contract, reflect); geometric intuition for **stretching and folding**.
- 5.3 The **Jacobian matrix**; the map is one-to-one with an inverse; it is the most general quadratic map with constant `det(J) = −b`. *Expand:* derive the Jacobian and the fixed points of the Hénon map.
- 5.4 Evolution of a square/cloud of points into the **strange attractor**; self-similarity and **fractals**.
- 5.5 Local linearisation near a fixed point: `(ε', γ') = J(x*, y*)(ε, γ)`; why trajectories never converge to the fixed point — a signature of chaos.

### Chapter 6. Flows and Their Relation to Maps
- 6.1 Continuous-time dynamics `dx/dt = F(x)`; the **Lorenz '63** system as a model of atmospheric convection. *Expand:* the three ODEs, parameters `σ, ρ, β`, and what "deterministic nonperiodic flow" means.
- 6.2 More flows: the **double pendulum** and the **Moore–Spiegel system**; how behaviour shifts (small / moderate-chaotic / large parameter regimes); periodic vs aperiodic vs recurrent.
- 6.3 From flows to maps: time-*T* maps and **Poincaré sections (surfaces of section)**. *Expand:* the construction, and how a Poincaré map reduces dimension while exposing structure.

---

# Part III — Predictability and the Growth of Uncertainty

### Chapter 7. Defining Chaos
- 7.1 The three ingredients: **determinism**, **sensitive dependence on initial conditions (SDIC)**, and **recurrence**. The paradox: chaotic systems look random yet are fully determined by system + initial condition.
- 7.2 SDIC. *Expand:* the formal definition (`∀x ∃δ>0` such that `∀ε>0 ∃y, n>0` with `|x−y|<ε` but `|F^n(x)−F^n(y)|>δ`); `δ` is independent of *x*; "with or without the butterfly".
- 7.3 The butterfly effect: causation vs explanation; "for want of a nail…" (Benjamin Franklin); the idea in popular culture; does forecasting a hurricane really require every butterfly?
- 7.4 Recurrence. *Expand:* the formal definition (`∀ε>0 ∃τ>0` with `|x_0 − F^τ(x_0)| < ε`); recurrent vs periodic; "history doesn't repeat, but it rhymes".
- 7.5 Synthesis: chaos = bounded, recurrent, deterministic, sensitively dependent — and, crucially, what chaos is **not** (neither randomness nor blanket unpredictability).

### Chapter 8. Quantifying Error Growth: Lyapunov Exponents and Doubling Times
- 8.1 Effective exponential growth, revisited with the rabbit map. *Expand:* the "effective exponential" bookkeeping and what an *average* growth rate hides.
- 8.2 The **Lyapunov exponent**. *Expand:* `ε(Δt) ∝ e^{λΔt}`; why `λ(x_0, Δt)` is itself a function of `Δt`; the global limit `Λ_1` as `Δt → ∞`; a positive `Λ_1` as a **necessary (not sufficient)** condition for chaos; pitfalls when growth is actually linear or polynomial.
- 8.3 **q-pling and doubling times**. *Expand:* the full definition `τ_q(x_0, ε_0) = min{t>0 : ‖F^t(x_0+ε_0) − F^t(x_0)‖ ≥ q‖ε_0‖}`; averaging over the attractor `⟨τ_q⟩_x`; the doubling time as the `q=2` case.
- 8.4 Worked exponents for the doubling map and the tent map. *Expand:* explicit calculation of `λ` and the doubling time.
- 8.5 The **Baker's map** and the **Baker's Apprentice map(s)**. *Expand:* the full piecewise definitions; constructing maps with arbitrarily long doubling time yet large Lyapunov exponent (`τ_doubling → 2^{N−1}`); the `N → ∞` limit.
- 8.6 Which system is "more predictable"? Largest Lyapunov exponent vs largest doubling time — the **race analogy** (high average speed but a slow finish); why any single scalar misleads.

### Chapter 9. The Linear Algebra of Uncertainty Growth
- 9.1 Linearising the error map: `ε_{i+1} ≈ J(x_i) ε_i`. *Expand:* the full Taylor expansion, the `o(ε)` term, when linearisation holds (`ε ≈ 0`) and where it breaks down.
- 9.2 The **linear propagator** `M(k) = J(x_{k−1})·J(x_{k−2})···J(x_0)`, with `ε_k ≈ M(k)ε_0`. *Expand:* derivation and the three things to remember — validity of linearisation, **non-commutativity** of matrix products, and **model error** (`F_model ≠ F_system`).
- 9.3 **Singular value decomposition** of `M`: rotation–stretch–rotation via `U`, `Σ`, `V`. *Expand:* the geometric picture; `M u_i = σ_i v_i`; orthogonality of singular vectors; rank ordering `σ_i ≥ σ_j`; the consequence `σ_1 < 1 ⇒ no uncertainty can grow`.
- 9.4 From singular values to **finite-time Lyapunov exponents**: `λ(k) = (1/k) log σ_1^{(k)}`, with `ε_k ≈ σ_1^{(k)} α_1 v_1`. *Expand:* the full derivation; contrast the constant-`J` (linear) case with the trajectory-dependent (Hénon) case.
- 9.5 **Oseledec's Multiplicative Ergodic Theorem.** *Expand:* statement and meaning; why it is remarkable that `Λ` depends on the *orientation* of `ε_0` but not on `x_0`, given non-commutativity; the link to the global Lyapunov exponent.
- 9.6 **Distributions of finite-time Lyapunov exponents**; growth differs with time and location (localized Lyapunov exponents).

### Chapter 10. Predictability in Practice: State-Dependence and Worked Systems
- 10.1 "Exponential-on-average is not exponential": predictability varies from day to day.
- 10.2 **Local doubling times on Lorenz '63** (the colour-coded attractor); good vs bad days to forecast — and how would we ever know in advance?
- 10.3 Regions where `σ_1 < 1` (the **Ikeda map**): locally *contracting* uncertainty.
- 10.4 Doubling times in different directions (Moore–Spiegel; uncertainty dynamics across the attractor).
- 10.5 Toward ensembles: quantifying day-to-day variations in predictability and the scientific basis for ensemble prediction.

---

# Part IV — Confronting Real Data: Foundations of Time Series Analysis

### Chapter 11. The Nature of Data
- 11.1 Data are numbers (almost always integers); they have only the properties numbers have — a sample mean, a sample variance if `N > 1`.
- 11.2 **"Data cannot be stationary."** A *process* may be stationary; the *data* cannot — and you never know in practice. Never.
- 11.3 Trust no one: never believe a data source; "data is only out-of-sample once."
- 11.4 Don't confuse the shortcomings of the data set with the shortcomings of your toolbox.

### Chapter 12. Initial Data Analysis (IDA)
- 12.1 Plot the data and zoom in until you can see individual points.
- 12.2 Count values and symbols: distinct/total values; the frequency of every symbol (`E, e, D, d, '.', ','`); per-column counts to catch scanner/font errors.
- 12.3 Summary statistics **with and without "outliers"**: histograms; min/max/mean/median/mode; variance, skewness, kurtosis.
- 12.4 Run every sanity check you know — computers are dumb but fast.

### Chapter 13. Stationarity and Hypothesis Testing
- 13.1 Stationarity: the intuition (statistical properties unchanged over time). *Expand:* formal definitions of **strict** and **weak (covariance)** stationarity.
- 13.2 Stationarity is a property of the **process**, not the realisation; what a typical realisation of a non-stationary process looks like.
- 13.3 Hypothesis testing: the null `H_0`, the alternative `H_1`/`H_a`, and the test statistic computed under the null. *Expand:* the full logic and the sampling distribution under `H_0`.
- 13.4 **Type I vs Type II errors**; which error to prioritise; how to choose the null (easy-to-identify test statistic; aim to reject a *false* null). *Expand:* significance, power, and the trade-offs.
- 13.5 Worked example: testing the logistic series — why "looking random" is not the same as being random.

### Chapter 14. Linear Time Series Models
- 14.1 The **autoregressive** model AR(*p*): `x_t = φ_1 x_{t−1} + … + φ_p x_{t−p} + ε_t`. *Expand:* AR as a linear-regression problem; stationarity conditions; the Yule–Walker equations.
- 14.2 The **moving-average** model MA(*q*): `x_t = ε_t + θ_1 ε_{t−1} + … + θ_q ε_{t−q}`. *Expand:* definition and invertibility.
- 14.3 **Integration (I)**: differencing to achieve stationarity; the full **ARIMA(*p,d,q*)**. *Expand:* when and why to difference.
- 14.4 Assumptions of linear regression; the role — and the **non-necessity** — of the normality assumption. *Expand:* Gauss–Markov vs normality, and what each assumption actually buys you.
- 14.5 The **autocorrelation function (ACF)** and its **failure to measure (nonlinear) information content**. *Expand:* why the ACF misses the determinism in the logistic map.

---

# Part V — Reconstructing and Modelling Nonlinear Time Series

### Chapter 15. Looking for Structure: Diagnostics in Time and Frequency
- 15.1 What different trajectories look like (periodic / recurrent-nonperiodic / non-stationary drifting) and how the picture starts to decide the **model class**.
- 15.2 The **space–time separation plot**. *Expand:* construction (separation in space vs separation in time for pairs of points) and how to read dynamical hypotheses off it.
- 15.3 **Mutual information**: a measure of both **linear and nonlinear** dependence. *Expand:* definition via entropy and the contrast with the ACF.
- 15.4 **Fourier analysis and frequency space**. *Expand:* the Fourier series, amplitude/phase representation, the power spectrum, and "coloured" noise (red / white / blue); low- vs high-frequency content.

### Chapter 16. State-Space Reconstruction and Takens' Theorem
- 16.1 We rarely observe the full state; scalar observations and the (often insufficient) observation space.
- 16.2 Reconstruction functions `y_i = H(s_1, s_2, …, s_N, i)`; using a segment of observations whose length reflects assumed system complexity.
- 16.3 **Delay reconstruction** (delay coordinates) as the most popular choice. *Expand:* the construction and the choice of delay and window length.
- 16.4 **Takens' embedding theorem**. *Expand:* the precise statement; the embedding-dimension condition; genericity; what it guarantees — and what it does not.
- 16.5 Reconstruction in examples: recovering the Hénon attractor from `x` or `y` alone; the Ikeda map.

### Chapter 17. Choosing the Embedding Dimension: PCA
- 17.1 The practical question: given a scalar series, how many delays / how large a model dimension?
- 17.2 **Principal Component Analysis**. *Expand:* PCs as orthogonal linear combinations rank-ordered by explained variance; the covariance/SVD derivation; dimension reduction.
- 17.3 PCA/SVD as a diagnostic for model dimension, and its limitations.

### Chapter 18. Time Series Models: Deterministic and Empirical
- 18.1 Prediction as **interpolation in state space**; why this requires recurrent trajectories.
- 18.2 The **analogue (nearest-neighbour) model**. *Expand:* nearest-neighbour image vs forward-first-difference prediction.
- 18.3 The **local linear model**. *Expand:* least-squares fit on *k* neighbours; the bias–variance trade-off; choosing the neighbourhood size.
- 18.4 **Global empirical models: radial basis functions**. *Expand:* the RBF expansion, choice of centres, and fitting.

### Chapter 19. Nonlinear Stochastic Models and Surrogate Testing
- 19.1 **Threshold autoregressive (TAR)** models. *Expand:* regime switching and time irreversibility.
- 19.2 **(T-)GARCH** and volatility models. *Expand:* conditional-variance dynamics.
- 19.3 Modelling real and simulated data (IBM returns; sunspot numbers); what the comparisons reveal.
- 19.4 **Surrogate-data tests**. *Expand:* the null hypotheses, how surrogates are generated, what a rejection means, and how surrogates "stop you over-interpreting".
- 19.5 **Time reversibility**; natural vs contrived properties (Hénon fractal vs middle-thirds IFS; sunspot simulation vs TAR).
- 19.6 Are the residuals **IID**? Testing the randomness of residuals and the limits of "proving" independence.
- 19.7 A cautionary tale: stay away from the financial markets.

---

# Part VI — Uncertainty Quantification and Model Inadequacy

### Chapter 20. Sources of Uncertainty and the Ensemble Idea
- 20.1 The three uncertainties: **initial-condition**, **parameter**, and **model-structure**.
- 20.2 Ensembles vs PDFs — why sample states rather than propagate a density directly?

### Chapter 21. The Shadowing Picture of State Estimation
- 21.1 Visualising the modelling of a dynamical system; a true trajectory sampled in time (one state suffices in the perfect-model case).
- 21.2 Observational noise yields a **PDF for the observations**; the single realisation is all we ever get.
- 21.3 **Shadowing trajectories**; observations as *targets* in model state space; truth as a mere hypothesis we have no access to.
- 21.4 The probability of the observations given a shadowing trajectory; if one shadow exists there are many — and if the model is imperfect there may be **none**.
- 21.5 The ensemble as the coherent goal of state estimation; ensemble forecasts arising naturally.

### Chapter 22. Perfect Ensembles and Their Construction
- 22.1 The **perfect ensemble**: members consistent with both the observational noise and the dynamics, each lying on the system's attractor. *Expand:* definition and rationale.
- 22.2 Perfect ensembles for the Ikeda map with one vs several observations; the role of bounded noise.

### Chapter 23. Recognising Model Discrepancy
- 23.1 Ensemble types in practice: initial-condition, perturbed-parameter, and multi-model ensembles; **multi-model cross-pollination in time**.
- 23.2 The **consistency test / Consistent Nonlinear Dynamics (CND)**. *Expand:* the method, the meaning of "no model trajectory is consistent with the observational uncertainty", and how it identifies model inadequacy.
- 23.3 CND and **embedding failure**: detecting where the embedding/model breaks down (pre-images).
- 23.4 How large a local region for local linear models? The contrasting failure modes of RBF vs local-linear models (one fails just before, the other just after, the collapse).
- 23.5 A physical illustration: the rotating-annulus experiment.

---

# Part VII — Forecast Interpretation and Evaluation

### Chapter 24. From Point Forecasts to Probabilistic Forecasts
- 24.1 **Point / deterministic** forecasts: discrete outcomes (a coin toss) vs continuous outcomes (Sunday's maximum temperature); why a point forecast of a continuous variable is "almost always wrong".
- 24.2 Why a point forecast cannot explore any of the uncertainties.
- 24.3 **Ensemble forecasts** matched to each type of uncertainty.
- 24.4 The danger of the **ensemble mean**: the **Parable of the Three Statisticians**. *Expand:* how averaging destroys an informative forecast.
- 24.5 **From ensembles to predictive distributions: kernel dressing**. *Expand:* the kernel `K`, the bandwidth `σ`, "members in, distributions out"; blending with a climatological component.
- 24.6 Probabilistic forecasts cannot be "shown wrong" on finite data; the temptation (and limits) of hypothesis testing here.

### Chapter 25. Diagnostic Tools for Forecast Evaluation
- 25.1 The aim is **not** right/wrong but *which system is better, and by how much*.
- 25.2 The **rank histogram (Talagrand diagram)**. *Expand:* the assumption tested (truth drawn from the same distribution as the ensemble); construction; reading "too narrow" vs "too dispersive"; **flatness ≠ skill**.
- 25.3 Multivariate generalisation: the **minimum spanning tree**.
- 25.4 The **reliability diagram (calibration graph)**. *Expand:* observed frequency vs forecast probability; the diagonal; binary-only applicability; consistency bars.
- 25.5 Why these diagnostics are hypothesis tests whose aim is to *reject* — and why a "better" diagram need not mean a better score.

### Chapter 26. Scoring Rules and Properness
- 26.1 What is a **score**? `S(p(x), X)`; the convention that smaller is better; the **referee** analogy (a licensed referee gives the top mark only to the real champion).
- 26.2 **Properness and strict properness**. *Expand:* the formal definition via expected score; only the true distribution scores best; why properness prevents hedging or manipulating the forecast.
- 26.3 Improper scores to avoid: the **naïve linear score** and **mean square error**. *Expand:* worked counterexamples showing why each is improper.
- 26.4 **Proper but not strictly proper**: the error in the mean. *Expand:* the consequences for parameter estimation (failing to locate the correct parameter).

### Chapter 27. The Proper Scores and Their Families
- 27.1 The **Continuous Ranked Probability Score (CRPS)**. *Expand:* the definition `∫(F(x)−G(x))² dx`; its relation to the Brier score; membership in the **energy-score family**; optimality at the median.
- 27.2 The **Proper Linear Score**. *Expand:* definition and the **power-score family**.
- 27.3 The **Spherical Score**. *Expand:* definition and the **pseudo-spherical family**.
- 27.4 The **Ignorance (logarithmic) score** `−log p(X)`. *Expand:* properness via the **Kullback–Leibler inequality**.

### Chapter 28. Choosing a Score: Locality, Implausibility, and Interpretation
- 28.1 **Beyond properness**: when the true system is *not* among the candidates, even strictly proper scores can disagree. *Expand:* the example with verifications drawn from `N(0,1)`.
- 28.2 **Locality**. *Expand:* local vs non-local scores; non-local scores depend on "events that never happen"; ignorance is the **unique** proper *local* score for continuous variables.
- 28.3 **Implausibility of non-local scores**. *Expand:* where should the verification land if Model A is better than Model B? The Proper Linear Score and CRPS give counter-intuitive ("implausible") rankings.
- 28.4 **Scores under transformation**. *Expand:* the variable of interest vs the observed variable (wind speed `V` → wind power `∝ V³`); ignorance is invariant under smooth transformation, non-local scores are not.
- 28.5 **Interpreting ignorance**. *Expand:* relative probability mass assigned by competing models; Shannon information/entropy; Kelly betting and the growth rate of wealth; an effective interest rate; skill relative to climatology and to persistence.
- 28.6 Communicating skill — and, given that our models are imperfect, whether we should interpret these predictive distributions as PDFs at all.

---

# Part VIII — Synthesis, Applications, and Outlook

### Chapter 29. Putting the Toolkit to Work
- 29.1 Recap: the geometric view of time series; information content and model inadequacy.
- 29.2 **Predictability of seasonal forecasts** (ENSO / Niño 3.4; the ENSEMBLES project); ignorance relative to climatology and to persistence. *Expand:* how to read skill-vs-lead-time curves and what "zero ignorance" means.
- 29.3 **Predicting extremes**. *Expand:* noisy observations of Lorenz '63 `Z`; how lead time changes the forecast; the base-2 log of the forecast pdf divided by the climatological pdf; rare-event thresholds (e.g. 1/200).
- 29.4 **Data assimilation**: improving predictability still further (a forward look).

### Chapter 30. Connections to Machine Learning and Decision Support
- 30.1 What "successful" machine learning requires: sufficient data, sufficient compute, performance metrics, and the right algorithm.
- 30.2 How ML might help model time series from nonlinear dynamical systems — and how it inherits the same model-error problems.
- 30.3 Why all of this matters for **decision support**.
- 30.4 The red pill: giving coherent real-world statistical advice while knowing that all models are wrong.

---

# Appendices

- **A. Linear Algebra Toolkit** — eigenvalues and eigenvectors; the Jacobian; matrix norms; the SVD; orthogonality. (Support for Parts II–III and Chapter 17.)
- **B. Probability and Information** — distributions; expectation; entropy and KL divergence; background for proper scoring rules. (Support for Parts IV and VII.)
- **C. Numerical and Computational Notes** — floating-point arithmetic; finite-state machines and spurious periodicity; integrating ODEs; cobweb plots and bifurcation diagrams. (Support for Parts II–III.)
- **D. Datasets and Laboratory Exercises** — logistic / Hénon / Ikeda / Lorenz labs; generating surrogate data; implementing scoring rules. (Mirrors the course's computer-lab component.)
- **E. Annotated Reading List and Bibliography** — Chatfield; Ott et al.; Kantz & Schreiber; L. A. Smith; Tsay; and the key papers cited in the course (Lorenz 1963; Oseledec; Takens; Ziehmann, Smith & Kurths 2000; McSharry & Smith 2004; Smith & Hansen 2004; Bröcker & Smith 2007, 2008; Gneiting & Raftery 2007; Smith, Du et al. 2014; Du & Smith 2017; Du 2021).

---

## Appendix: Source-lecture map (for cross-checking against the slides)

| Book Part | Chapters | Drawn mainly from |
|---|---|---|
| I — Orientation | 1–2 | Lecture 1 |
| II — Deterministic Nonlinear Systems | 3–6 | Lectures 2, 4 (flows/Poincaré) |
| III — Predictability & Uncertainty Growth | 7–10 | Lectures 3, 4 |
| IV — Foundations of Time Series Analysis | 11–14 | Lectures 5, 6 |
| V — Reconstructing & Modelling | 15–19 | Lectures 6, 7 |
| VI — Uncertainty Quantification | 20–23 | Lecture 8 |
| VII — Forecast Interpretation & Evaluation | 24–28 | Lecture 9 |
| VIII — Synthesis & Outlook | 29–30 | Lecture 10 |

*Note on relocations:* the formal definition of chaos (Lecture 4) opens Part III; the predictability machinery (Lyapunov exponents, the linear propagator, SVD — Lecture 3) is grouped with it; hypothesis testing and stationarity (Lecture 5) are pulled into the data-foundations part so they are available before the forecast-evaluation diagnostics (Lecture 9) that depend on them.
