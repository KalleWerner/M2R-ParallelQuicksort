# Parallel Quicksort: experiments done and statistical analysis plan

*Draft by Alice for the group meeting*

## 1. Experiments performed so far

Each experiment changes **one factor at a time** (one-factor-at-a-time design). In every run the
program sorts the same random array with three algorithms: custom sequential quicksort, custom
parallel quicksort and libc `qsort` (built-in). The response variable is always the
**execution time** (seconds). From it we derive the **speedup** = mean sequential time / mean parallel time.

| # | Experiment | Variable studied (levels) | Fixed variables | Repetitions | Who / machine | Data |
|---|---|---|---|---|---|---|
| E1 | Array size (baseline) | Array size: 100, 200, 500, 1k, 2k, 5k, 10k, 20k, 50k, 100k, 200k, 400k, 600k, 800k, 1M | `-O0`, thread depth 10, all CPUs available, sizes run in increasing order | 5 per size | Abdel (HP ProBook, i7-1165G7, 4 cores / 8 threads), Karl (Dell Latitude E7450), Alice | `array_size_O0` (Abdel), `karl-Latitude-E7450_*` (Karl), `measurements_17:04` (Alice) |
| E2 | Compiler optimization | Optimization level: `-O0` vs `-O2` (× the 15 sizes of E1) | Source code, thread depth 10, all CPUs, sizes, run order | 5 per size and level | Abdel, Karl, Alice | `optimization_level_O2` (Abdel), `*_o2_long_format.csv` (Karl), `measurements_17:11` (Alice) |
| E3 | Thread depth | `THREAD_LEVEL`: 0, 1, 2, 3, 4, 6, 8, 10 (× the 15 sizes) | `-O0`, all CPUs, sizes, run order | 5 per size and depth | Abdel only | `depth_*` (branch `abdel-experiments`) |
| E4 | Number of cores | CPUs allowed with `taskset`: 1, 2, 4, 8 (× the 15 sizes) | `-O0`, thread depth 10, sizes, run order | 5 per size and core count | Abdel only | `cores_N` (branch `abdel-experiments`) |
| E5 | Number of cores, large inputs | CPUs: 1, 2, 4, 8 × size: 1M, 2M, 4M | `-O0`, thread depth 10 | 5 per combination | Abdel only | `cores_N_big` (branch `abdel-experiments`) |

**Main observations so far (Abdel's machine, 1M elements):**

- **E1:** parallel is much slower for small arrays. It roughly breaks even at 1M (speedup ≈ 1.03).
- **E2:** `-O2` halves the sequential time but barely helps the parallel one, so the speedup drops to ≈ 0.6.
- **E3:** the best depth is 3–4 (speedup ≈ 1.28). Depth 10 (1024 threads) is slower than sequential.
- **E4:** speedup is 0.74 with 1 CPU, 1.10 with 2, 1.11 with 4 and 0.92 with 8. The machine has 4 physical cores and 8 hardware threads.
- **E5:** speedup grows with size, up to 1.44 with 4 cores at 4M. With 8 cores it gets worse and much more variable.

**Known limitations of the current data:**

- Only 5 repetitions per configuration.
- Sizes are always run in increasing order.
- The seed is `time(NULL)`, so runs started within the same second sort the same array.
- The sequential time drifts between files (0.149 → 0.184 s at 1M) although its code never changes. This points to an uncontrolled factor such as temperature, turbo or background load.
- E3–E5 exist on only one machine.

---

## 2. Proposed statistical analysis

The "More data needed?" column says whether the existing measurements are enough or new runs are required.

### Step 1 — Descriptive statistics for each experiment (E1–E5)

| Analysis | Purpose | More data needed? |
|---|---|---|
| Mean and median time per (configuration, size, algorithm) | Typical execution time; the median is robust to a single slow run | No |
| Variance, standard deviation, coefficient of variation (CV = sd / mean) | Stability of the measurements; the CV lets us compare sizes with very different times | No, but with n = 5 the variance estimate itself is imprecise |
| Plots: time vs size on log–log axes with all points, boxplots, speedup vs size | Visual comparison; spot outliers and non-linear behaviour | No |
| Time vs run order within each file | Detect drift, warm-up effects and temperature effects (the sequential drift above) | No |
| Sanity check: sequential and built-in times must not depend on depth or cores | Validates the measurement process (negative control) | No |

### Step 2 — Uncertainty: confidence intervals for each experiment

| Analysis | Purpose | More data needed? |
|---|---|---|
| 95 % t-based confidence interval for the mean time | Are the differences larger than the noise? | Usable now, but intervals with n = 5 are wide |
| Bootstrap CI for the median and for the **speedup** (a ratio of means, so no simple formula) | Tell whether a speedup is really above 1 (e.g. 1.03 at 1M) | Usable now; bootstrap is unreliable with only 5 values, so **≥ 20–30 repetitions** are recommended |
| Sample-size study: CI width vs number of repetitions; required n = (t · s / (0.05 · mean))² for a ±5 % precision target | Justify how many repetitions we need (Abdel's research question 4) | **Yes:** a pilot of 30 repetitions at 3 sizes (e.g. 10k, 100k, 1M) |

### Step 3 — Pairwise comparisons inside each experiment

| Analysis | Purpose | More data needed? |
|---|---|---|
| Paired t-test on log(sequential) − log(parallel), plus Wilcoxon signed-rank as a non-parametric check (paired because the three algorithms sort the same array in the same run) | Is parallel faster than sequential at a given size or configuration? | No for a first pass; more repetitions increase power |
| Normality (Q–Q plot, Shapiro–Wilk) and homogeneity of variance (Levene) | Check the assumptions of t-tests and ANOVA; decide whether to work on log(time) | **Yes:** both are almost meaningless with n = 5; the 30-repetition pilot is needed |
| Multiple-testing correction (Holm / Bonferroni) | We test 15 sizes × several configurations | No |
| Effect sizes (difference of means, ratio, Cohen's d) with CIs | Report how large an effect is, not only whether it is "significant" | No |

### Step 4 — Regression on one factor at a time

| Analysis | Purpose | More data needed? |
|---|---|---|
| Linear regression `log(time) ~ log(size)` for each algorithm (E1, E2) | Growth rate: a slope ≈ 1 is consistent with n·log n | No |
| Overhead model `T_par = a + b · n·log(n)`, then solve `T_par = T_seq` (E1) | Estimate the **crossover size** where parallel becomes faster, with a bootstrap CI | Partly: **a finer grid of sizes around the crossover (200k–4M)** would make it precise |
| Non-linear regression of Amdahl's law `S(p) = 1 / ((1 − f) + f/p)` on E4/E5 | Estimate the parallel fraction f; discuss why 8 hyper-threads break the model | No for a first fit; repetitions at 4M would help |
| Residual diagnostics (residuals vs fitted, heteroscedasticity) | Validate the models; motivates the log transform | No |

### Step 5 — Several factors at the same time: ANOVA, interactions, covariance

| Analysis | Purpose | More data needed? |
|---|---|---|
| One-way ANOVA per experiment: time ~ depth (E3), time ~ cores (E4), at fixed size; Tukey HSD post-hoc | Does the factor have an effect, and which levels differ? | No |
| Two-way ANOVA with interaction: `log(time) ~ depth * size`, `~ cores * size`, `~ opt * size` | Does the effect of depth, cores or optimization **depend on the size**? | No, because each experiment already crosses its factor with size |
| ANCOVA: size as a continuous covariate, factor as a categorical variable (`log(time) ~ log(size) + depth`) | Compare factor levels while adjusting for size | No |
| Covariance / correlation between sequential and parallel times of the same run | If positive, part of the noise is shared, e.g. the machine state. That justifies paired analysis and shows the confounding from drift | No |
| **Mixed sensitivity analysis / factorial ANOVA** on several factors together (e.g. depth × cores × opt × size) | Main effects and **interactions between factors** (e.g. does the best depth change with `-O2` or with fewer cores?) | **Yes:** current data vary one factor at a time, so factors are never crossed. Needs a full factorial or a 2^k fractional factorial design (each factor at 2 levels) with **randomized run order** |
| Mixed-effects model `log(time) ~ factors + (1 | machine) + (1 | session)` | How much variance comes from the machine or the session, and whether conclusions generalize | **Yes:** E3–E5 on all 3 machines and ideally 2 sessions (days) per machine |
| Variance decomposition: between machines, between sessions, between repetitions | Which source of noise dominates | **Yes:** same as above |

### Step 6 — Summary of new measurements required

| New data | Needed for | Priority |
|---|---|---|
| Run E3–E5 on Alice's and Karl's machines (same protocol as Abdel) | Mixed model, generalization across machines | High |
| Pilot with 30 repetitions at 3 sizes | Sample size, normality checks, reliable bootstrap | High |
| Randomized run order, seed passed as an argument and recorded, one long CSV per run (`machine, session, order, size, depth, cores, opt, type, time`) | Remove drift and order confounding; independent repetitions | High |
| Second session on another day | Session effect, variance decomposition | Medium |
| Finer size grid between 200k and 4M | Precise crossover estimate | Medium |
| Factorial design (e.g. 2^4: size, depth, cores, opt at 2 levels each) | Interactions between factors | Medium / optional |

**Tools:** R inside the existing `parallelQuicksort.Rmd`:

| Package or function | Used for |
|---|---|
| `ggplot2` | Plots |
| `t.test`, `wilcox.test`, `p.adjust` | Tests and multiple-testing correction |
| `boot` | Bootstrap |
| `lm`, `aov`, `TukeyHSD` | Regression and ANOVA |
| `nls` | Amdahl fit |
| `lme4`, `emmeans` | Mixed models |
