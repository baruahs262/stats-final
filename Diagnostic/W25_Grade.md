# Final_W25 — graded (Sat Dec 12). Time: 1 hr 20 min of 2 hrs.

**Score ≈ 169 / 250 (68%)**: Claude's grading against the official solutions, strict about required steps.

| Q | Score | Notes |
|---|---|---|
| 1 | 29/30 | 1b: say both links. Alcohol is associated with smoking *and* causes liver cancer. |
| 2 | 37/40 | (a), (b) perfect. (c) R: indexing starts at 1 (`tickets[1]`, not `[0]`). Odd test is `tickets[1] %% 2 == 1`. Syntax is `simZ = function() { if (...) {...} else {...} }`. `sample(box, 2, replace=FALSE)` was correct this time. |
| 3 | 25/30 | (a) right. For 99%, z = `qnorm(0.995)` = 2.58, not `qnorm(0.99)`. (b) **No H₀/H₁ written** (−4). Don't mix `pnorm` with "middle area"; cite the table. |
| 4 | 18/30 | (a) **CI centered at 510 (the null)**. A CI is centered at the **observed** 700, with SE from the observed p = 0.07: 700 ± 3.29·25.5 = 616–784 (−8). (b) Right method (null p for the SE), z = 8.64 ✓. **No explicit H₀/H₁** (−4). |
| 5 | 30/40 | (a) z, P ✓. n's swapped (21 goes with 250). Invented α = 0.0001; the default is 0.05. **No H₀/H₁; one-sided alternative** (−6). (b) Graders blind ✓. Also: subjects can't easily be blinded because Sugar Pops taste sweet. (c) The key flaw is that **the control isn't neutral**. Sugar Pops might *hurt* scores. Use a control cereal that tastes the same. |
| 6 | 5/40 | **Skipped.** Had 0.67, 0.51, diff 0.16. Forgot **SE of % = √(p(1−p)/n)** (wrote √(p(1−p)) with no n). Didn't recognize it as the same two-sample % test from lock-in item 4 #1 (got that 4/4 yesterday). |
| 7 | 25/40 | (a) **Expected counts = col total / 3.** This ignores row totals (230/180/230). Must be row × col / N (White-Low = 230·285/640 = 102.4). χ² wrong; df 4 ✓; conclusion survived by luck. No H₀/H₁. (b) Excellent: dropped the 6 unknowns (N = 519), χ² 157.6, df 3. |

## Biggest point leaks (ranked by points recoverable)
1. **Q6: two-sample % from a counts table** (~35 pts). Turn counts into %s → SE each = √(p(1−p)/n) → SE_diff → z.
2. **No written H₀/H₁** (~20 pts across Q3b, Q4b, Q5a, Q7). The exam requires them. Make it the first line of every test.
3. **χ² independence expected counts** (~13). E = row × col / N, every cell.
4. **CI vs test centering** (~8). CI: center = observed, SE from data. Test: EV and SE from the null.
5. Design critique (~3): ask whether the control is a fair comparison.

## Strengths
- Probability distribution and EV/SE (Q2) flawless. GOF (Q7b) flawless. z-mechanics and table reading now right. Conclusions worded well.
- Speed: done with 40 min to spare. **Use spare time to retry skipped questions from first principles.**
