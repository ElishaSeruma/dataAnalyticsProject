# Evaluation

**Association results.** RB and WR yard correlations were weak across the recorded drills: the largest absolute values were 0.180 for RB broad jump (n=180) and −0.131 for WR dash time (n=290). TEs showed clearer patterns: dash time correlated with yards at −0.392 (n=110), broad jump at 0.385 (n=93), and vertical jump at 0.256 (n=96). TE dash and broad-jump correlations with touchdowns were −0.314 and 0.272. Faster times and longer jumps accompanied higher production in these TE samples. These exploratory correlations do not establish causation or statistical significance; the different sample sizes also limit cross-drill comparisons.

**Participation results.** DNP differences varied by drill and position. RB broad-jump DNP records had median production of 2,624 yards (n=29), versus 1,196.5 for recorded scores (n=180). Among drafted RBs in these groups, median overall picks were 73 and 124.5 respectively, so the groups differed in draft position as well as participation. In the dash comparison, RB mean yards favoured recorded scores while median yards favoured DNP, showing why both summaries matter.

TE recorded-score groups had higher median yards across all six drills. For dash, medians were 546.5 yards for recorded scores (n=110) and 126 for DNP (n=16). WR differences were mixed: shuttle mean yards were about 1,486 for recorded scores (n=213) and 1,496 for DNP (n=103). There is no consistent participation advantage across positions and drills. Reasons for DNP are unknown, and group differences are descriptive rather than causal or statistically significant.

### Answer to the objective

Recorded athletic drills had weak linear associations with production for RBs and WRs, with clearer associations for some TE drills. Drill participation differences were mixed. Combine testing therefore adds descriptive information in this selected sample, but these results do not support using drill scores or DNP alone to judge future NFL success.

### Regression evidence and success criteria

The reference criterion was improvement over the training-mean baseline on identical held-out players, considered alongside train/test error and interpretability. No numerical stakeholder threshold for acceptable yard or touchdown error was agreed beforehand, so practical success cannot be declared from a positive R² alone.

MAE is average absolute error in yards or touchdowns. RMSE is in the same units but penalises large errors more strongly. R² measures performance relative to the held-out target mean; negative values are possible. The explicit fitted baseline instead uses the training mean.

| Target | Mean test RMSE | Six-drill linear RMSE | Forest RMSE | Test n |
|---|---:|---:|---:|---:|
| RB yards | 1,948.57 | 1,857.53 | 1,842.32 | 18 |
| RB touchdowns | 14.03 | 13.28 | 11.15 | 18 |
| WR yards | 1,786.27 | 1,863.79 | 2,100.49 | 32 |
| WR touchdowns | 12.24 | 12.95 | 13.66 | 32 |
| TE yards | 1,214.39 | 1,260.21 | 1,238.55 | 11 |
| TE touchdowns | 7.89 | 7.61 | 8.74 | 11 |

The forest improved baseline RMSE for RB outcomes only. Its RB touchdown test MAE was 8.68 touchdowns, compared with 10.18 for the baseline. That is still a substantial error over five seasons. Linear regression had lower RB yard MAE than the forest (1,350 versus 1,374 yards), despite slightly worse RMSE. TE yard MAE favoured the forest over the baseline (937 versus 961 yards), while RMSE favoured the baseline. There is no universal winning model across metrics. These comparisons concern the named six-drill models and baseline, not every separate single-drill fit.

### Reliability, errors and assumptions

Forest training R² exceeded 0.80 in every fit, but four of six test scores and five of six OOB scores were negative. This is evidence of overfitting and unstable generalisation. Small complete-case test groups, especially 11 TEs, make metrics sensitive to individual players. Full-sample correlations use larger drill-specific groups and should not be equated with held-out predictive ability. Linear models may miss nonlinear patterns; forest results show that greater flexibility did not consistently solve the prediction problem.

Residual plots are saved as diagnostic evidence. The evaluation does not claim a verified normal-error or constant-variance assumption from their presence alone. Large errors, production skew and sensitivity to exceptional careers remain concerns. A mean baseline can be hard to beat when drill information is limited; weak models are not evidence that athleticism never matters.

No production outcomes were imputed. Splits were by player, preventing the same player's seasons from appearing on both sides. Baseline means and coefficients were fitted on training records. However, test results were inspected before adding the forest, so this is an exploratory comparison rather than an untouched final confirmation. Further test-driven tuning would not provide independent validation.

### Representation and scope

Only 651 of 985 prospects had accepted identities and qualifying production. Coverage was 91.1% for drafted prospects and 31.0% for undrafted prospects, and retained players had faster average dash times than excluded players in each position. Missing outcomes were not treated as zero. Complete-case regression selected still fewer players, and random splits do not establish performance for future draft classes.

DNP reasons, injuries, playing opportunities and other influences on production were not measured. College labels, reference IDs and rookie-year rules can also create linkage error; the accepted matches were not all independently reviewed. No significance tests or confidence intervals were calculated. Multiple exploratory comparisons can produce apparently interesting findings by chance. Classification, clustering and Apriori metrics do not apply to these regression and descriptive analyses.

### Stakeholder use, fairness and oversight

Scouts and analysts can use the findings to frame questions for further review, alongside film, medical assessment and football context. The results should not rank prospects automatically, recommend contracts or exclude players because of DNP. Lower coverage of undrafted players creates a fairness risk, and position-specific results should not be applied to other roles. Public identity information is used for linkage, not as a predictor; reporting aggregate findings avoids unnecessary individual profiling. Transparent sample counts, sources and known limitations support human review.

### Decision

Proceed with an exploratory analytical report, retaining the baseline and linear models alongside the forest comparison. Do not deploy an individual career prediction system from these results. A later predictive study would need broader and verified outcome coverage, relevant football-context variables and validation on new cohorts. These improvements are  potential future work, not completed evidence.
