# Readiness Check: Results

Took 2 hours, not 1, and you looked up a lot of formulas. The final is closed book and runs 2 hours with a longer test. **Speed comes from memorizing formulas, not from understanding more.**

## Topic status

| Status | Topic | Lecture files | Evidence |
|---|---|---|---|
| 🟢 | Study design, confounders | 01–02 | A1 full marks |
| 🟢 | Normal curve, percentiles | 04–05 | A2a, A2b right |
| 🟡 | Chebyshev / Markov | 05 | A2c right, but you looked it up |
| 🔴 | Regression | 07–09 | A3b slope sign and intercept wrong. A3c and A3d blank |
| 🟡 | Bayes | 10–11 | A4a, A4b right. A4c (second test) wrong |
| 🔴 | Binomial / hypergeometric + R | 12–13 | A5a computed P(7) not P(8). Wrong `pbinom` and `dhyper` arguments |
| 🟡 | Box models, EV/SE, simulation | 13–15 | Method right. Arithmetic slip. `sample()` arguments reversed |
| 🟡 | CLT | 16 | Close. Missing "whatever the box looks like" |
| 🟡 | Surveys | 17–18 | B1c good. B1a and B1b missed the key idea |
| 🔴 | **SD vs SE** (root problem) | 15, 18–19 | B3a used SD where SE belongs. A3 note shows the same confusion |
| 🟡 | CI for a percentage | 18–19 | Right numbers, but looked up. B2c reasoning wrong |
| 🔴 | Gauss model / CI for an average | 19 | B3a wrong. B3b shift went the wrong way |
| 🔴 | One-sample z-test | 20–22 | Hypotheses stated about the sample, not the box. Two-sided P wrong. t-test missed |
| 🔴 | Two-sample z, experiments, Bonferroni | 21–22 | B5 blank |
| 🟡 | χ² goodness of fit | 23–24 | Math right. "Die is fair" overclaims. No R command |
| 🔴 | χ² independence | 23–24 | Expected counts wrong, so χ² wrong (16, should be 3.11) |
| 🔴 | Reading P-values and significance | 20–22, Ch 26/29 | B8c, B8d, B8e wrong. B8b and B8h reasoning off |

## Corrections

**A1a.** Right answer, but the reason is off. There *is* a comparison group. It's observational because the subjects chose whether to take vitamins. Nobody assigned them.

**A3.** Your "SD instead of SE" note is backwards: regression uses **SDs**. You were right.
- **(b)** r = +0.6, so the slope is **+0.75**. The line passes through the point of averages (3.4, 3.0): ŷ = 3.0 + 0.75(x − 3.4) = **0.75x + 0.45**.
- **(c)** The vertical strip's center is 3.375. Its spread is the rms error = √(1 − r²)·SD_y = 0.8 × 0.5 = **0.4**. z = (3.6 − 3.375)/0.4 = 0.56, so about **29%** are above 3.6.
- **(d)** Regress the other way. The 90th percentile is z = 1.28. Predicted z for HS GPA = 0.6 × 1.28 = 0.77, about the **78th percentile**. Don't invert the line.

**A4c.** Don't square the posterior. Update again: the 10.7% from (b) becomes the new prior.
P = (0.107 × 0.95) / (0.107 × 0.95 + 0.893 × 0.08) ≈ **59%**. Odds form (lecture11): prior odds × 0.95/0.08, applied twice.

**A5.**
- **(a)** P(8 makes) = C(10,8) × 0.7⁸ × 0.3² = **0.233**. You calculated 7 makes.
- **(b)** `pbinom(8, …)` is P(X ≤ 8). You want `1 - pbinom(7, 10, 0.7)`.
- **(c)** `dhyper(x, #red, #blue, #draws)` = `dhyper(2, 7, 5, 4)`. The third argument is the *other* color, not the total. By hand: C(7,2) × C(5,2) / C(12,4) = 210/495 = **0.424**.

**A6.**
- **(a)** 5 − 1.6 = 3.4, not 3.5. SD = √3.64 = **1.91**.
- **(b)** It's `sample(box, 100, replace = TRUE)`: the box first, then the number of draws. You reversed them, so you kept getting 0.
- **(c)** Method right. Call the 19.1 the SE of the sum, not an SD.

**B1.**
- **(a)** Quota sample: the *interviewer* picks who fills each quota. That human choice brings bias. Stratified: random selection inside each stratum.
- **(b)** Both give each person an equal chance. Cluster sampling is less precise because people in a cluster are alike, so each extra person adds less new information.

**B2c.** False is right, but the reason is wrong. The population percent is fixed: it's in the interval or it isn't. "95%" describes the procedure. About 95% of intervals built this way cover the truth.

**B3.**
- **(a)** **SE of the average = SD/√n** = 0.030/6 = 0.005. CI = 50.012 ± 2(0.005) = **50.002 to 50.022**. You used the SD of single readings.
- **(b)** The interval only covers chance error. Averaging doesn't shrink bias. A scale that reads heavy means the true weight is **lower**, so shift the interval down, not up.
- **(c)** Correct.

**B4.**
- **(a)** Hypotheses are about the **box**, not the sample. Null: the box is 25% ones. Alternative: it isn't (two-sided, as asked).
- **(b)** z = 2.31 is right. The table gives about 97.9% between −2.31 and 2.31, so the two-sided P = **2.1%**. You gave the one-sided value (about 1.05%) and labeled it two-sided.
- **(c)** Put the conclusion in plain words: "120 white flowers is too many to explain by chance if the model were right. The data contradict the 25% model."
- **(d)** With only 9 measurements, the SD estimate is unreliable. Use a **t-test**: SD⁺ = SD × √(n/(n−1)), and 8 degrees of freedom.

**B5.** (blank)
- **(a)** SE₁ = √(0.54 × 0.46/1200) = 1.44%. SE₂ = √(0.49 × 0.51/1500) = 1.29%. SE_diff = √(1.44² + 1.29²) = 1.93%. z = 5/1.93 = 2.59, so P ≈ 1%. The drop is real.
- **(b)** SE_T = 4/10 = 0.4. SE_C = 5/10 = 0.5. SE_diff = 0.64. z = 1.5/0.64 = 2.34, so P ≈ 1.9%.
- **(c)** FPP Ch 27: for an experiment, the two-box formula happens to give the right answer for the one-box model. The dependence and the correction factor roughly cancel.
- **(d)** 0.05/5 = 0.01. Since 0.019 > 0.01, the result is **not** significant after the adjustment.

**B6.**
- **(b)** Exact P: `1 - pchisq(8.7, 5)` ≈ 0.12, or `chisq.test(c(15,28,19,12,24,22))`.
- **(c)** Don't say "the die is fair." Say "the data are consistent with a fair die." You never prove the null.
- **(d)** Use the left tail when the fit is *too good*. Fisher used it to check Mendel's data.

**B7.** Expected count = **row total × column total / N**. It is not equal across all cells.
- Expected counts are 45, 25, 30 in each row. χ² = 2 × (25/45 + 25/25 + 0) = **3.11**, with df = (2−1)(3−1) = 2.
- `1 - pchisq(3.11, 2)` ≈ 0.21, or `chisq.test(matrix(c(40,50,30,20,30,30), nrow=2))`. No evidence of an association.

**B8.**
- **(b)** You never "accept" the null. You fail to reject it.
- **(c)** **False.** Significant means "hard to explain by chance." It says nothing about size or importance.
- **(d)** **True.** A bigger n means a smaller SE, so even a tiny difference gives a big z.
- **(e)** **True.** "At the 5% level" means you reject when P < 0.05. If every null is true, each test has a 5% chance of a false alarm: 40 × 0.05 = 2.
- **(h)** True, but "significant" doesn't mean "meaningful." Same lesson as (c).

## Plan (final: Mon Dec 14, 4–6 pm) — REVISED, 13 hrs total

**Used:** Fri Dec 11: 4 hrs (diagnostic + lock-in items 1–7). Sat Dec 12: 3.6 hrs.

**Sat (3.6 hrs) — DONE.** W25 ≈ 169/250. See `W25_Grade.md`.

**Sun: OFF stats.** 10 min on the watch list (bottom of `Tutor_Notes.md`) only.

*Saturday as planned:*
| Block | Time |
|---|---|
| Warm-up: items 8/9 (R args, binomial/hyper, Chebyshev/Markov, Bayes odds) | 15 min |
| **Final_W25**, timed, no lookups (write "?") | 2 hrs |
| Claude grades against the official solutions | — |
| Review corrections, redo misses closed-book | ~1 hr |

**Mon (5.5 hrs, 9:30–2:30 protected, +30 min to 3:00 approved if needed)**
| Block | Time |
|---|---|
| **Final_W26**, timed, start by ~9:30 | 2 hrs |
| Grade + fix | 1 hr |
| Targeted set (Claude writes it, aimed at whatever is still weak) | 1.5 hrs |
| Formula run-through | 30 min |

**Exam-day traps:** one reading → SD, a number computed from draws → SE · hypotheses about the box · check the z-table row · keep the sign on z · "consistent with H₀," never "accept" · χ² E = row × col / N, each cell over its own E · bias: true = measured − bias.
