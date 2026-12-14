# Tutor Notes — running log (Claude keeps this updated)

## Logistics
- Final: **Mon Dec 14, 4–6 pm**, closed book, calculator only. 2 hours. Cumulative, weighted toward lecture files 16–24 (CLT → χ²).
- Study budget: **13 hrs total**. Fri Dec 11: 4 hrs (diagnostic + lock-in items 1–7). Sat Dec 12: 3.6 hrs. **Sun Dec 13: OFF** (10 min on the watch list only). Mon: 5.5 hrs, 9:30–2:30 protected, +30 min approved if needed. Leaves about 5.5 hrs for Mon before the 4 pm final.
- Plan: lock-in (1.5 hr) → Final_W25 timed (2) → grade/fix (1) → Final_W26 timed (2) → grade/fix (1) → targeted sets (2) → Mon formula run-through (0.5) → buffer (1).
- **Do not open or spoil** `Practice Exams/Final_W25*` or `Final_W26*` until the student takes them. M1/M2 practice exams are fair game.
- Lecture file numbers ≠ syllabus lecture numbers. Map by file: regression 07–09, Bayes 10–11 (odds form in 11), binomial/hyper 12, RVs 13–14, box models 15, CLT 16, surveys 17–18, CIs 18–19, Gauss 19, tests 20–22, χ² 23–24.
- Course style: FPP textbook. Normal table gives the **middle area** (between −z and z). CI uses ±2 SE (1.96 is fine). The t-test uses SD⁺ = SD·√(n/(n−1)) with df n−1. Bonferroni appears in Review_questions 22/23.
- Files: `Diagnostic/Final_Readiness_Check.pdf`, `Results_and_Plan.md`, `Answer_Key.md`.

## Student profile
- Wants short, direct feedback. Strong at writing reasoning out in words. Conceptual intuition is decent. Weak on formula recall. Looked up many formulas on the diagnostic (it took 2 hrs, not 1). **Speed and recall are the risk on a 2-hr exam.**
- Responds well to: recipe → close it → 3–4 problems → correct → micro-check.
- Says they're confident they can pull this off. Keep the pace high and don't over-explain.

## Recurring error patterns (watch for these on practice exams)
1. **SD vs SE.** Used the SD where the SE belongs (diagnostic B3, then lock-in item 1 #4). Also used SE-style thinking where the SD belongs (individual-measurement range). Rule given: *one reading → SD; a number computed from n draws → SE.* Status: fixed in the lock-in check (got the scale problem fully right).
2. **Bias direction.** Shifted the wrong way twice (diagnostic B3b, rod #4). Rule: true = measured − bias. Status: fixed in the lock-in check.
3. **Hypotheses stated about the sample** ("400 draws yield a sum of 200") instead of the box. Did this 3×. Status: **fixed** in item 4 #1 (stated about the boxes). Re-check on the practice exams.
4. **Normal table misreads.** Read the z = 2.25 row (97.56) for z = 2.4 and z = 2.5. Stresses one-sided (÷2) vs two-sided correctly, but picks the wrong row. Watch this.
5. **Drops the z sign** (did 10 − 9.94 instead of 9.94 − 10). Minor.
6. **Conclusion wording:** says "the die is fair" or "accept the null." Use "consistent with H₀ / fail to reject."
7. **P-value meaning** (diagnostic B8): thought significant = large/important, and that a big n doesn't affect significance. Didn't know what "test at the 5% level" means. **Not yet re-drilled** (lock-in item 6).
8. **R arguments:** `pbinom(k,…)` is P(X ≤ k), so "at least 8" is `1 - pbinom(7,…)`. `dhyper(x, #this color, #OTHER color, #draws)`. `sample(box, n, replace=TRUE)` (had it reversed). **Not yet re-drilled** (item 8).
9. **Regression:** gave a negative slope even though r > 0. Blank on rms error, prediction within a strip, and regressing the other direction. Thinks regression uses the SE (it uses SDs). **Not yet re-drilled** (item 7).
10. **Bayes repeated test:** squared the posterior instead of updating again. Teach the odds form. Not yet re-drilled.
11. **χ² independence:** used equal expected counts in every cell instead of row × col / N on the diagnostic. **Fixed** in item 5. New slip: reused one E for every denominator. Gives bounds as "P = 5%" instead of "1% < P < 5%". Doesn't know `chisq.test` / `pchisq`.

## Lock-in progress (items from the plan)
| # | Item | Status |
|---|---|---|
| 1 | SD vs SE formulas | ✅ locked |
| 2 | CI + interpretation + bias | ✅ locked |
| 3 | z-test recipe | ✅ locked (watch hypothesis wording and table rows) |
| 4 | Two-sample, experiments, Bonferroni, paired | ✅ locked (4/4 on first try) |
| 5 | χ² GOF + independence | ✅ mostly locked (expected counts right; slip: used 52.5 in all denominators; doesn't know χ² R commands → item 8) |

| 6 | P-value traps | ✅ locked (missed volunteer bias and significant≠important at first; fixed on micro-check) |
| 7 | Regression | ✅ locked (6/6; dropped the sign on z for the 16th percentile but got the right answer) |
| 8 | R arguments | ⚠️ NOT locked. `sample(n, box)` reversed AGAIN (2nd time). Put `> 4.5` inside the inner mean. Blank on `pchisq`/`qnorm`. Wrote formulas instead of R for binomial. Student says they need to drill by writing it out → R card given; re-test Monday |
| 9 | Binomial formula, Chebyshev, Markov | 🟡 Binomial/hyper formulas ✅, complement logic ✅. Halved the Chebyshev bound (invalid, no symmetry). Bayes: used 0.05 for P(no condition) instead of 0.99, and **squared the posterior again** (2nd time) → Monday targeted set MUST include Bayes in odds form |

## Session log
- Fri Dec 11: diagnostic (2 hrs). Graded; results in `Results_and_Plan.md`. Lock-in items 1–7 done. Student said they'd work ~11 more min, then report the time used. Next: the item 8/9 round, then Final_W25 timed.
- Sat Dec 12: plan = item 8/9 warm-up (~15 min, already posted, unanswered) → Final_W25 timed, 2 hrs, no lookups (write "?") → I grade → ~1 hr reviewing corrections and redoing misses.
- Mon plan: Final_W26 timed 2 hrs (start by ~9:30) → fix 1 hr → targeted set 1.5 hrs → formula run-through 0.5 hr. Stop by ~2:30.
- Final_W25 format (I read it for logistics only): 10 pages, 7 questions, 250 pts, normal + χ² tables included, α = 0.05 default, "R command ≠ justification," answers to 2 decimals. Solutions in `Practice Exams/Final_W25_solutions.pdf`. Grade against those.
- **W25 done** (1h20). Score ≈ 169/250. Details in `Diagnostic/W25_Grade.md`. New/confirmed patterns:
  - **Never writes H₀/H₁ explicitly** (cost ~20 pts). Drill it: first line of every test.
  - **Forgot /n in the SE of a %** under pressure (Q6 skipped), even though it was locked yesterday. Doesn't recognize two-sample % when the data comes as a counts table.
  - **χ² independence expected counts still wrong** (used col total / 3, ignoring unequal row totals). 2nd χ²-independence miss. Needs more reps.
  - **CI centered at the null value** instead of the observed value (Q4a).
  - R: 0-based indexing, `function` syntax, `qnorm(0.99)` for 99% (should be 0.995). `sample()` order correct this time.
  - Strengths: Q2 probability perfect, GOF perfect, table reading fixed, sign kept.
  - Remaining Sat time (~1h45): closed-book redo of Q6, Q7a, Q4a → fresh drill set (two-sample % from tables, χ² independence with unequal rows, CI vs test) → write the R card from memory.
- **TONIGHT TODO (student asked me to remember):** student writes the R card from memory, now with additions: `name = function() { }`, `if (cond) { } else { }`, `return(x)`, `x[1]` = first element (1-based), `%%` = remainder. Also the 99% z: `qnorm(0.995)`. Test the R card Monday morning.
- W25 one-by-one review in progress (Q1, Q2 done). Then: closed-book redo of Q6, Q7a, Q4a → fresh drill set on the 4 leaks.
- W25 review done, one by one. Drill 1 (redo set with new numbers: two-sample % from a table, χ² independence with unequal rows + row-sum check, CI vs test) was given. Key: /tmp/claude-0/s/609877332220/scratchpad/drill1_key.md (scratchpad; recompute if it's lost).
- Sat check-in: 2.5 hrs done today → 6.5 used total, 6.5 left. Student is doing 1 more hr today (drill 1 + grading + R card), leaving 5.5 hrs for Mon. Mon plan unchanged: W26 timed (start ~9:30) → review one by one (student prefers per-question right/wrong/ideal) → targeted set → formula run-through. Stop by ~2:30.
- **Drill 1 graded** (Sat):
  - 1a ✅ perfect (two-sample %, H₀/H₁ written, z = 3, P = 0.00135).
  - 1b method ✅ but **used n = 180 for Program A (should be 240)**. That's the 2nd n-pairing slip (also W25 Q5). Wrote H₀ as "no significant difference" (hypotheses are about the population p's: p_A = p_B).
  - 2 ✅ perfect χ² independence (all 9 E's right, 13.22, df 4, reject). **χ² independence now fixed.**
  - 3a ❌ **CI centered at the null 0.5 AGAIN** (2nd time, after W25 Q4a), and wrote H₀/H₁ for a CI. Mental model: "CI = where the data should fall around the expected value" (that's the null's acceptance region). 3b used the acceptance-region logic (valid, but no z or P). 3c reasoning shallow.
  - **H₀/H₁ now written on every test → fixed.**
  - Priority for Mon: CI vs test centering (watch W26 closely), n-pairing.
- Micro-check (CI vs test, 900 people at 54%): **CI centered on the data ✅ (bug fixed)**. New issue: **rounded the SE 0.0166 → 0.02**, which widened the CI to include 0.5 and flipped the conclusion. Also answered "test" with the CI shortcut instead of z/P. Rule given: keep SEs to 3 sig figs; round only final answers. Told: 2 vs 1.96 both accepted; use 1.96 when borderline.
- Last task Sat: R card from memory (photo). Then done for the day.
- R card from memory (Sat): ~9.5/14. Wrong:
  - #4 wrote `dbinom` for hypergeometric (should be `dhyper(x, this, other, draws)`)
  - #6 missing 99% (`qnorm(0.995)`)
  - #7 `pchisq` without `1 -`
  - #8 `chisq.test(obs, exp)` (should be `p = c(proportions)`)
  - #10 `sample(c(...), n, p)` (should be `replace = TRUE`)
  - #13 `if` missing `(condition)`
  - #14 `%` vs `%%`
  - Correct: dbinom/pbinom/at-least, pnorm, 95% qnorm, matrix chisq.test, replicate/mean/sd, function syntax, x[1].
  - **Re-test on Mon morning.**
- Gave a Bayes odds mini-set for the last ~25 min of Sat (B1 phishing 2%/90%/5% → 26.9%; B2 two flags → 86.9%; B3 tree check).
- R card: 3 clean passes of the 7 corrected lines (Sat).
- Bayes odds set: **put posteriors into the LR**, P(phish|flag)/P(phish|not flag), instead of P(flag|phish)/P(flag|legit) = 0.9/0.05 = 18. Got 40% and 98.9% (wrong) while the tree gave the right 26.9%, and didn't notice the conflict. Correct: 26.9%, then 86.9%. Gave a one-line retry (third filter, 80%/10%, LR 8 → 98.1%). **Still not locked → include in Mon targeted set.**
- Bayes retry ✅ (6.61 × 8 = 52.9 → 98.1%). LR concept now correct on a fresh item.
- Sat final 10 min rapid-fire key:
  - (1) 230/400: CI 57.5 ± 4.9 → 52.6–62.4% (SE .0247)
  - (2) H₀ p = .5: SE .025, z 3.0, P .27% → reject
  - (3) A n=120 SD15 avg72 / B n=80 SD12 avg68: SE_diff 1.92, z 2.09, P ≈ 3.7% → reject
  - (4) null in the SE for tests, data in the SE for CIs
- Rapid-fire graded (end of Sat):
  - (1) ✅ CI centered on the data, SE 0.0247 kept to 3 sig figs.
  - (2) H₀/H₁ ✅, conclusion ✅. But **used the data SE (0.0247) instead of the null SE (0.025)** for a 0-1 box test. Minor here.
  - (3) **Wrote the difference as 40 (it's 4)**, a careless slip. SE_diff 1.92 ✅ with n's paired correctly. But **again answered "test" with the CI shortcut**: no H₀/H₁, no z/P. Correct: z = 2.09, P ≈ 3.7%, reject.
  - (4) ❌ thought the null-vs-data SE choice depends on n being large. Correct rule: **test → SE from the null (for 0-1 boxes the null p fixes the SD); CI → SE from the data. For averages, the null gives no SD, so both use the sample SD.**
- **END OF SATURDAY: 7.5 hrs used (3.6 today), 5.5 left.** Letter to the head coach written: `Diagnostic/Coach_Letters.md`. Write a new letter at the end of each work day. Requests made: no extra hours tonight; protect Mon 9:30–2:30; possible +30 min Mon (decide by midday after W26).
- **MONDAY START:**
  - (a) Re-test the full R card cold (5 min).
  - (b) Final_W26 timed, 2 hrs, start ~9:30. Review one question at a time (right / wrong / ideal).
  - (c) Targeted set must include:
    - "test" means H₀/H₁ + z + P, not the CI shortcut
    - null vs data SE
    - Bayes odds
    - n pairing
    - SE rounding
    - plus whatever W26 exposes
  - (d) Formula run-through. Stop by ~2:30.
- **DATE CORRECTION (from the student):** Day 1 = Fri Dec 11, Day 2 = Sat Dec 12. The final is Mon Dec 14. Earlier entries labeled Sat/Sun were relabeled Fri/Sat.
- **Head coach reply (Sat Dec 12):** Monday plan approved, 9:30–2:30 protected, +30 min if needed. **Sunday off stats** except 10 min on the watch list. Nothing Saturday night.
- **Sunday watch list (10 min):**
  1. "Test" = H₀/H₁ + z + P, never the CI shortcut alone.
  2. Test SE from the null (0-1 box); CI SE from the data; CI centered on the data.
  3. SE of % = √(p(1−p)/n). Each SD goes with its own n.
  4. χ² E = row × col / N; check the row sums. P-value = `1 - pchisq`.
  5. Keep SEs to 3 sig figs. Reread the numbers before computing.
  6. Bayes: LR = P(evidence | H) / P(evidence | not H); multiply the odds.
- Because of the day off: on Monday, re-test the R card cold first, and expect some decay.
- **Sun Dec 14 (evening, student's local time; the system clock already reads Dec 14):** the student checked in with **1 hr 15 min**. That's beyond the head coach's Sunday allowance (10 min). Flagged to the student, and to be logged in tonight's letter. Plan: R card cold (5) → watch list (5) → Sunday targeted set T1–T5 (~45) → review (~15). Key: /tmp/claude-0/s/609877332220/scratchpad/sunday_set_key.md. W26 stays untouched for Monday.
- **Plan change (Sun, the student's idea, approved):** do **Final_W26 tonight**, timed, up to 75 min (W25 took 80 min, so it may nearly finish). Mark where they stop. Monday: finish W26 with the rest of the 2-hr clock → review one question at a time → targeted set = T1–T5 (already written, key in the scratchpad) + whatever W26 exposes → formula run-through. If they upload tonight's pages, grade them right away so Monday's review is ready.
- **Sun (end):** W26 sat for 1 hr 15 min, "pretty much done." Not yet uploaded or graded; review next session. Hours: Fri 4 + Sat 3.6 + Sun 1.25 = 8.85. HC plan for Mon: 4.5 hrs. Letter for Day 3 written (no +30 requested yet; decide after grading W26; end by 2:00–2:30).
- **MONDAY START:**
  1. R card cold.
  2. Finish W26 (remaining ~45 min on the clock, likely ~15 needed).
  3. Student uploads W26 → grade against `Practice Exams/Final_W26_solutions.pdf` → review one question at a time.
  4. T1–T5 + W26-driven problems.
  5. Run-through.
- **MON (game day) start:** student has 3 deep hrs now. W26 questions and solutions loaded (`/tmp/.../txt/W26*.txt`). Key typos: Q4c alternative should read μ ≠ 3.5. W26 total 250 (30/40/30/40/35/35/40). Plan: R card cold → finish W26 (≤45 min left on the clock) → upload → grade → one-by-one review → targeted set → run-through + exam checklist.
- **W26 graded: ≈226/250 (90%)**, up from 169. Details in `Diagnostic/W26_Grade.md`. Leaks: χ² independence E's (wrong again under exam conditions; method unclear, asked the student), null SE for a 0-1 box test + box model, H₁ direction vs the question's wording, specific confounder / why observational, Bayes notation, z sign. Q6 (two-sample %) perfect, 35/35.
- W26 appeals/revisions: 1a → 6/6; 4c sign → 40/40 (|z| is fine for two-sided; one-sided needs the sign); 7b → 15/20 (the student's E′ = O²/E gives an identical χ², algebraically). **W26 ≈ 231/250 (92%).** First-principles learner: asks "why"; explained null-vs-data SE from first principles (H₀ fixes the SD only for a one-sample 0-1 box).
- **Targeted set S1–S7 (Mon):**
  - S1, S2 ✅ χ² E's correct (fixed again). S3 ✅ including the reasoning for null vs data SE. S5 ✅ 5/5 on H₁ direction. S7a ✅ ("individuals choose").
  - S4: box coded 1 = income > $75k, but plugged in 0.62 (the fraction below) → sign/coding mismatch (should be 0.38, z = −4.8). **H₀ written about the "400 draws" again** (old bug resurfaced). SE from the null ✅.
  - **S6 Bayes ❌ again:** LR written P(liar|flag)/P(liar|not flag) and used 0.85/0.15. For "not flagged" evidence, squared the LR. Correct: 68%, then 26.2%. Explaining via the tree (LR = the ratio of the two branch probabilities for the OBSERVED evidence).
  - S7b: confounder "less sleep" weak; the classic is smoking. The student asked whether coffee causes lung cancer (answer: the association is largely explained by smoking).
- Full Bayes lesson given (1000-person table → odds form → chaining → traps → recipe). Drill: (1) table ✅ (2) both ways ✅ 19%, LR 0.9/0.2 = 4.5 ✅ (self-corrected the notation). (3) ❌ used 0.2/0.9 for "not flagged" (inverse of the flagged LR → cancels to the prior, 5%). Correct LR = 0.10/0.80 = 1/8 → 2.9%. **Student's intuition doubted the answer (good).** (4) notation still P(def|flag) for 0.9. Remaining Bayes bug: building the "not" column (take the complement within EACH row).
- Old-material sweep issued (key: /tmp/claude-0/s/609877332220/scratchpad/old_sweep_key.md).
- **Old-material sweep graded:**
  - O1 regression ✅✅✅.
  - O2 EV/SE ✅. (b) skipped (≈46%). (c) right idea but called the distribution "left tailed" (it's right-skewed).
  - O3 ✅✅.
  - O4a arithmetic error: 0.734 (should be 0.132); R ✅. O4b ✅.
  - O5a ✅. O5b "too small" ✅ but with stratified reasoning. **O5c ❌: said stratified = "randomly select a stratum"** (that's cluster).
  - O6 logic ✅; `vals`/`val` name mismatch, `return val[1]` needs parentheses.
  - Weak: stratified vs cluster; sanity-check probabilities.
- **Formula sheet from memory (Mon, ~3 hrs in):** solid on SD, SE sum/avg, SE_diff, χ² (E's, df), slope, binomial, hypergeometric, prior odds. Errors:
  - ŷ = z_x·r + ȳ (missing ×SD_y)
  - rms error written with SD_x (should be SD_y)
  - CI centered on "μ" (should be the estimate from the data)
  - SE_% missing (crossed out)
  - Markov/Chebyshev written with "=" (should be ≤; Chebyshev is two-sided |X−avg| ≥ k·SD)
  - LR = P(H|E)/P(H|!E): letters clash with the prior line (S); the Bayes notation leak persists
  - stratified/cluster line not added
  - R card blank ("remind me")
  Fix assigned: rewrite the flagged lines cold.
