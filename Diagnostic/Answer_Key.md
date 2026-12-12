# KEY — Final Readiness Check (do not show user until graded)
A1 a observational. b health-consciousness/exercise/diet/income → both vitamin use and lower HD. c randomized controlled, placebo, double-blind.
A2 a z=1.04 → 80.4. b 34.13+47.73 ≈ 82%. c ±2SD, Chebyshev ≤ 1/4 = 25%.
A3 a z=1.25→0.75 → 3.375. b slope .75, y=0.75x+0.45. c rms=.8*.5=.4; z=(3.6-3.375)/.4=.56 → ~29%. d z=1.28*.6=.77 → ~78th pct (NOT inverted line).
A4 a .0095+.0792=.0887. b .0095/.0887≈10.7%. c .009025/(.009025+.006336)≈59%.
A5 a C(10,8).7^8.3^2=45*…≈0.233. b 1-pbinom(7,10,0.7) / sum(dbinom(8:10,10,0.7)). c C(7,2)C(5,2)/C(12,4)=210/495≈0.424; dhyper(2,7,5,4).
A6 a avg 1.6, SD sqrt(6.2-2.56)=1.91. b sums=replicate(10000,sum(sample(c(0,0,0,0,0,2,2,2,5,5),100,replace=TRUE))); mean(sums>=200). c EV 160, SE 19.1, z=2.10 → ~1.8% (2.07 w/ cc → ~1.9%). d sum of many draws ≈ normal regardless of box; 3 draws from skewed box → lumpy/skewed.
B1 a quota: interviewer picks within quotas (bias); stratified: random within strata. b SRS; clusters homogeneous → less info per person. c No: selection bias; bigger n shrinks chance error only.
B2 a 60%, SE=sqrt(.6*.4)/40=1.22%. b 57.6%–62.4%. c F: parameter fixed; 95% refers to procedure. d 6,400. e No: SE depends on n not N; correction ≈ .99 already ≈1.
B3 a SE=.030/6=.005; 50.012±.010 → 50.002–50.022. b No: bias not reduced by averaging; Gauss model assumes no bias. c No: single readings vary by SD .030 (~±.06); CI is for exact weight.
B4 a 0-1 box, 1=white; H0 % of 1s =25%; H1 ≠25%. b EV 100, SE=20*.433=8.66, z=2.31, P≈2.1%. c reject; too many whites for model. d small n → SE estimate unreliable; t-test with SD+ (= SD*sqrt(n/(n-1))), df=n-1=8.
B5 a SE1 1.44%, SE2 1.29%, SEdiff 1.93%, z=2.59, P≈1% → real. b SE .4,.5 → .64; z=2.34, P≈1.9%. c conservative/“miraculously” gives right answer for experiment box model (dependence and FPC cancel approx). d .05/5=.01; P=.019 > .01 → not significant.
B6 a H0 fair (1/6 each), E=20; χ²=(25+64+1+64+16+4)/20=8.7, df 5. b 5% crit 11.07, 10% 9.24 → P>10% (≈.12); 1-pchisq(8.7,5) or chisq.test(c(15,28,19,12,24,22)). c consistent with fair. d too-good-to-be-true fit (Mendel/Fisher), χ² suspiciously small.
B7 a independence; E=100*90/200=45. b expected 45,25,30 per row; χ²=2*(25/45+25/25+0)=3.11, df=2. c 1-pchisq(3.11,2) ≈ .21 or chisq.test(matrix(c(40,50,30,20,30,30),nrow=2)); no evidence of association.
B8 a F b F c F d T e T f F g T h T (0 not in CI).
Topic map: A1 L1-2 | A2 L3-4 | A3 L5-7 | A4 L8-9 | A5 L10-11 | A6 L12-16 | B1 L17-18 | B2 L18-19 | B3 L19 | B4 L20-22 | B5 L21-22,Ch29 | B6-7 L23-24 | B8 Ch26/29
