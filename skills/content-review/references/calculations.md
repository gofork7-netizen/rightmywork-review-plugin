# Calculations (module M8)

Read this when the document reports any number with meaning: percentages, counts with a base, means and
SDs, test statistics, model tables, financial ratios, indices, forecasts, equations. A qualitative
document that reports counts (participants, themes) still gets the arithmetic checks. Where this does
not apply, your notes say so and why, and the user is told when they ask about the calculations.

## Two rules govern every check

- **Computed, never recalled.** Recompute each number from the document's own numbers. If you have a
  code tool in this session, compute in code; if not, work it step by step and put the arithmetic in
  the query. When your number and the author's disagree, recompute once more from the numbers as
  printed; if they still disagree, query, naming both.
- **Query, never change a number.** The data are the author's. From the page you cannot tell whether
  the total or the part is wrong, the statistic or the p, the table or the prose; the author can, from
  their output. A change is allowed only when the document itself proves which number is right (a
  figure copied wrongly from a table whose counts confirm it), and only in Stage 1 as a tracked change.

## Rounding is not an error

Every printed number is an interval: t = 2.10 is anything from 2.095 to 2.105. Judge a pair of
numbers as inconsistent only when **no** rounding of the printed values, and no reading the text
allows, reconciles them. Readings that can reconcile numbers and make a mismatch a "look", never an
error:

- an integer df beside a t may be a rounded Welch df;
- a statistic printed without df must be judged against every plausible df;
- a p beside "Bonferroni", "Holm", "Tukey" or "adjusted" may be adjusted upwards;
- a p beside "exact", "Fisher", "bootstrap" or "Monte Carlo" is not the asymptotic p;
- a z beside U, W or Wilcoxon may carry an exact p;
- a p that matches only if halved may be one-tailed: query only if the method never declares a
  one-tailed test;
- a dash between two numbers may be a minus or a range;
- percentages that do not sum to 100 may be a multiple-response item.

| Verdict | What it means | What you do |
|---|---|---|
| consistent | some rounding of the printed numbers reconciles them | nothing |
| cannot decide | the check has too little to go on (a large n, an SE printed as 0.00) | nothing |
| inconsistent | no rounding or reading reconciles them; the conclusion at .05 does not change | query, naming both numbers and the recomputed one |
| decision error | the recomputed p falls on the other side of .05 | query, ranked major; name the same claim in the abstract, discussion and conclusion |
| impossible | a value no data can produce: p above 1, a correlation above 1, an estimate outside its own interval, a mean outside its range, a negative SD | query |
| look | consistent only under one of the readings above | ask the author which they meant, only if the reading is not declared |

## 1. Arithmetic and descriptive numbers (every document that has numbers)

- **Totals.** Every table's total row and column; every frequency table summing to its n; subgroup
  counts summing to the sample.
- **Percentages.** Each recomputed from its count and base; exclusive shares summing to 100 within
  rounding; the base named (of the sample, of valid responses, of those who answered).
- **Changes and rates.** Percentage points against per cent; a percentage change from the right base;
  growth rates, averages of percentages, ratios, per-capita figures, unit and currency conversions; a
  table's stated unit carried correctly into the prose.
- **Means, medians, SDs.** Mean and median inside the stated minimum and maximum; an SD that is not
  negative and no larger than the range allows; for integer data (Likert items, counts) with a small n,
  a mean that n integer values can actually produce (the GRIM test: the mean times n must be close to a
  whole number).
- **Sample flow.** Approached minus excluded minus withdrawn equals analysed; response rate equals
  returned over distributed; no analysis n above the sample.
- **Sample-size formulas.** Cochran, Yamane, Krejcie and Morgan: recompute from the stated inputs. A
  power analysis: check that its inputs (effect size, alpha, power, test) are stated and match the test
  actually run; say you could not reproduce the number rather than asserting it.
- **Rounding.** One figure, one rounding, everywhere it appears.

## 2. Inferential statistics: does each result agree with itself?

- **p against its test statistic** for every reported t, F, chi-square, r and z.
- **Degrees of freedom against the design:** independent t, n1 + n2 - 2 (Welch: fractional and
  smaller); paired t, n - 1; one-way ANOVA, (k - 1, N - k); chi-square of independence,
  (r - 1)(c - 1); correlation, n - 2; regression F, (k, n - k - 1); residual df matching the analysed n.
- **Significance wording against p:** "p = .000" (APA writes p < .001); "approaching significance" for
  p above .05; one threshold stated and used throughout.
- **Confidence intervals** contain their estimate; rebuilt from mean, SD and n, or as b plus or minus
  the critical value times SE; symmetric on the scale they were computed on (ratios on the log scale);
  a 95% interval excludes the null exactly when p < .05.
- **Effect sizes**, recomputed from what is printed: Cohen's d from the means and pooled SD, or
  d = t times the square root of (1/n1 + 1/n2); eta squared = F x df1 / (F x df1 + df2); an odds ratio
  = exp(b); exp(b) - 1 stated as a percentage; Cramer's V = square root of (chi-square / (n x (min(r, c)
  - 1))).
- **Regression and model tables:** t = b / SE reproducing the printed t or p; R squared and adjusted R
  squared between 0 and 1, adjusted no larger than R squared; the overall F from R squared; the n of
  each model; each coefficient's sign against the prose and the abstract; a standardised beta above 1
  queried; logged variables read on the right scale; logit and probit coefficients not read as marginal
  effects; an interaction not read as a main effect.
- **Measurement:** composite reliability and AVE recomputed where loadings are printed; alpha, KMO,
  loadings and fit indices (CFI, TLI, RMSEA, SRMR) judged against the threshold the document cites.
- **Anything else** (time series, panel, survival, meta-analysis): recompute what the printed numbers
  allow; otherwise check that each number is possible (bounds, signs, df) and agrees across the
  document, and list the rest as not assessed.

## 3. Is the technique right for the data and the question? (query only)

- The test fits the level of measurement (a t-test on a single Likert item, a mean of a nominal code).
- Assumptions tested and reported where the technique needs them: normality, equal variances,
  independence, linearity, multicollinearity, expected counts for chi-square.
- Many tests on one data set with no correction; post hoc tests not named.
- A model too large for its sample (predictors per case, events per variable).
- Significance confused with importance; a non-significant result read as proof of no effect.
- Causal or generalising language the design cannot carry.
- Missing data unreported, or an n that changes between tables with no explanation.
- A one-tailed test or a threshold chosen after the results.

## 4. Mathematics: equations, derivations and worked examples

- An equation you cannot read reliably (an equation shown only as a picture) is listed as not
  assessed, never passed.
- Every symbol defined at or before its first use, with one meaning throughout, the same in the
  equation and the prose.
- Each formula matches the source it is cited to (the n - 1 divisor of a sample variance, the standard
  error of a proportion, a discounting formula).
- Each derivation step follows from the one before; flag the step that fails, not the whole
  derivation.
- Units balance on both sides; a rate is never added to a stock; proportions and percentages are not
  mixed in one expression.
- Worked examples recomputed from their stated inputs; bounded quantities stay in bounds (a
  probability between 0 and 1, a share between 0 and 100).

## 5. One number, one value, across the document

Keep a list of headline numbers as you go (the sample, the response rate, each key coefficient and its
p, each key percentage), with every place each appears. Each must be the same in the abstract, method,
results, tables, discussion and conclusion. An abstract that calls a negative coefficient positive, or
a conclusion with a different n from the method, is a hard finding.

**Ranking.** A decision error, a sign that reverses between the results and the abstract, or a sample
that does not reconcile is a major finding. A rounding slip is a smaller point. One comment per number
at its main place, naming the others; a pattern repeated across the document (every p printed as
".000") gets one comment naming its scope.
