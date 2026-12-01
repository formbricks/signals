# Which calculations CX practice repeats, and how each is done correctly

Research date: 2026-12-01. Ticket: ENG-7633. Status: findings for planning, not a decision.

## Question

Which calculations do CX teams and CX platforms run again and again on operational data joined to
feedback, how is each done correctly, and which of them must a CX analytics tool do natively?

## Short answer

- All thirteen candidate calculations are confirmed as recurring. Twelve are calculations. One (touchpoint
  vs relationship measurement) is a classification that decides which comparisons are valid, not a
  calculation.
- Four calculations should be added to the list: **mix-shift decomposition** (the correct first answer to
  "why did NPS drop"), **multiple-comparison control** when scanning segments or drivers, **effective sample
  size under weights**, and **censoring** when measuring time between events.
- The platforms are thinner on statistics than their reputation suggests. Qualtrics documents its tests
  well. Medallia, Forsta and Sprinklr document parts. For InMoment I found no method documentation at all.
  No vendor page I read documents an interval for NPS that is correct at small samples, a correction for
  scanning many segments, or a before/after method that handles seasonality or mix.
- The interval for NPS has a known correct form: variance = p_pro + p_det − (p_pro − p_det)², with an
  adjusted Wald interval that adds 3 pseudo-responses
  ([Rocks 2016](https://arxiv.org/abs/1601.07235)). Treating NPS as a simple percentage is wrong.
- Response rate is a weak guide to bias ([Groves and Peytcheva 2008](https://doi.org/10.1093/poq/nfn011)).
  The useful calculation is the one Signals already plans as `coverage`: compare respondents with
  non-respondents on what is known about both.
- Key driver analysis in the platforms is correlation or relative weights on survey items. Vendors disagree
  on which is right under collinearity. For event data the planned "lift and support" framing is sound but
  needs intervals, a false-discovery correction and a minimum support.

## How to read this document

- **Fact** means the cited page says it. Vendor pages state what the vendor does; they were not
  independently verified.
- **Inference** means my reasoning from the facts. Every recommendation in section 4 is marked.
- **Not found** means I looked and found nothing. It does not mean the capability is absent.
- Most pages were read through a fetch tool that summarises. Quoted phrases and numbers should be
  re-checked against the page before external use. Pages I could not open are listed in section 5.
- Formulas use proportions (0 to 1). Multiply NPS by 100 for the usual scale.

---

## 1. What analysts and agents are asked

The vendors' own AI assistants show the recurring questions.

- Medallia's Root Cause Assist lists as example uses: key drivers of NPS and other metrics "by line of
  business, segment, or region", and comparing scores across periods such as this month against last
  month. A documented sample question is "What are the key drivers of the NPS topic for the Main unit group
  and the Sales segment?"
  ([Root Cause Assist](https://docs.medallia.com/medallia-experience-cloud/analysis/generative-ai-reporting/root-cause-assist),
  [drill-down](https://docs.medallia.com/medallia-experience-cloud/analysis/generative-ai-reporting/root-cause-assist/drill-down-analysis-with-root-cause-assist);
  read from search excerpts only, see section 5).
- Medallia's Insights Assistant is described with the example "Why is CSAT dropping?"
  ([Medallia handout, Jan 2026](https://www.medallia.com/wp-content/uploads/2026/01/EXP26-Handout-AI-That-Fits-Mapping-the-Right-Use-Cases-for-Every-Role.pdf);
  search excerpt only).
- Qualtrics Assist for CX is positioned as answering which factors drive NPS and where support steps are
  slow; it depends on a response ticker widget with Text iQ topic models
  ([Qualtrics AI field guide](https://www.qualtrics.com/articles/customer-experience/qualtrics-ai-field-guide/);
  search excerpt only).
- Qualtrics frames the X-data/O-data workflow as: when experience data shows something notable, look in
  operational data for the cause, and the reverse
  ([Qualtrics, X- and O-data](https://www.qualtrics.com/articles/customer-experience/driving-insights-xo-data/);
  search excerpt only).
- The XM Institute's five steps for a CX metrics programme are: pick a core metric, set goals, identify key
  drivers, set key driver metrics, make the metrics actionable
  ([XM Institute](https://www.qualtrics.com/research/build-cx-metrics-program/)).
- The CXPA framework has a "Metrics, Measurement, and ROI" competency covering perception, descriptive and
  outcome metrics, CX data analysis, and the business value of CX
  ([CXPA CX Framework](https://cxpaglobal.org/cxpacxframework)).

Inference: the recurring questions reduce to six shapes.

1. What is the score for this group, and is it reliable? (score with interval)
2. Did it change, or is group A different from group B? (comparison)
3. Why did it change? (mix decomposition, then drivers)
4. Who are we not hearing from, and does it matter? (coverage and non-response)
5. What operational fact goes with bad scores, and from what level? (drivers, durations, thresholds)
6. Does the score connect to money or churn, and did our fix work? (outcome linkage, before/after)

---

## 2. The calculations

Each entry gives: the question, the accepted method, usual mistakes, minimum sample guidance, where it is
documented, and a verdict on the candidate.

### 2.1 Score by segment with an interval (NPS, CSAT, CES, top-2-box)

**Verdict: confirmed. The most frequent calculation.**

**Question.** What is the score for this group and how far could the true value be from it?

**Definitions.**

- NPS = share of promoters (9 to 10) minus share of detractors (0 to 6), range −100 to 100
  ([Reichheld, HBR 2003](https://hbr.org/2003/12/the-one-number-you-need-to-grow);
  [Bain](https://www.bain.com/insights/the-economics-of-loyalty/)).
- CSAT = satisfied respondents divided by respondents, times 100
  ([Sprinklr](https://www.sprinklr.com/blog/customer-service-metrics/)). This is a top-box proportion.
- CES: the original question was introduced in
  [Dixon, Freeman and Toman, HBR 2010](https://hbr.org/2010/07/stop-trying-to-delight-your-customers). The
  later "CES 2.0" statement is agreement with "[Organization] made it easy for me to handle my issue",
  usually on 7 points, reported as the share who at least somewhat agree
  ([NICE guide](https://www.nice.com/guide/cea/what-is-customer-effort-score-ces-and-how-to-measure-it);
  secondary source). Scale and scoring vary by source, so the definition must be stored with the metric.
- Qualtrics dashboards offer two performance forms for any item: average divided by the scale maximum, or
  top/bottom box share
  ([Key Drivers widget](https://www.qualtrics.com/support/vocalize/widgets/other-widgets/key-driver-widget/)).

**Accepted method for the NPS interval.** Fact, all from
[Rocks 2016, The American Statistician](https://arxiv.org/abs/1601.07235)
([readable copy](https://ar5iv.labs.arxiv.org/html/1601.07235)):

- Variance of one response scored −1, 0, +1: `var = p_pro + p_det − (p_pro − p_det)²`. It ranges from 0 to 1.
- Plain (Wald) interval: `NPS ± z × sqrt(var / n)`.
- The paper states the Wald and Goodman intervals "perform poorly; their use should be avoided". Wald is
  too narrow and does not reach nominal 95% coverage even by n = 300.
- Recommended: the adjusted Wald variant "AW(3,T)". Add 3/4 to the promoter count, 3/4 to the detractor
  count and 3/2 to the passive count (n becomes n + 3), then apply the Wald formula. An iterative score
  test also does well but is more complex and conservative below about n = 20.

Worked example (my arithmetic): 100 promoters, 60 passives, 40 detractors, n = 200. NPS = 30.
var = 0.50 + 0.20 − 0.09 = 0.61. Standard error = sqrt(0.61/200) = 0.055. The 95% interval is about
30 ± 11 points. The adjusted form gives 29.6 ± 10.7.

**Accepted method for a proportion (CSAT, top-2-box, FCR, response rate).** Fact:
[Brown, Cai and DasGupta 2001](https://projecteuclid.org/euclid.ss/1009213286) show the standard Wald
interval for a proportion cannot be trusted, and recommend the Wilson or Jeffreys interval for n ≤ 40 and
the Agresti-Coull interval for larger n.

**Accepted method for a mean (average rating).** Qualtrics Stats iQ uses Welch's t-test for a numeric
variable across two groups, and a ranked version when a group has 15 or fewer values
([Stats iQ technical details](https://www.qualtrics.com/support/stats-iq/analyses/statistical-test-assumptions-technical-details/)).

**What the platforms do.** Fact: Qualtrics dashboards recode NPS to +100, 0, −100 and run a two-tailed
Welch t-test; for top/bottom box they run a two-tailed z-test for two proportions; no minimum sample and no
multiple-comparison correction are stated
([Significance testing in dashboard widgets](https://www.qualtrics.com/support/vocalize/widgets/significance-testing-in-simple-charts-simple-tables-cx/)).
Inference: the recoded t-test uses the same variance as the Wald form, so it inherits the small-sample
weakness Rocks describes.

**Usual mistakes.**

- Treating NPS as one percentage and using the binomial formula. NPS is a difference of two shares from the
  same sample; its variance is larger (fact, formula above).
- Averaging segment NPS values without weighting by segment size (inference).
- Comparing scores computed on different scales or box definitions (fact that definitions vary, above).
- Counting rows, not experiences: one customer answering three times is not three independent responses
  (inference; the z-test requires independent samples, as
  [Forsta notes](https://forstavisualizations.zendesk.com/hc/en-us/articles/4410193544987-How-Is-a-Z-test-Being-Calculated-in-Forsta-Visualizations),
  search excerpt only).
- Morgan and Rego found average satisfaction and top-2-box satisfaction predicted firm performance while
  net-promoter-style metrics had little or no predictive value
  ([Marketing Science 2006](https://ideas.repec.org/a/inm/ormksc/v25y2006i5p426-439.html)); Keiningham and
  co-authors failed to replicate the claimed superiority of NPS
  ([Journal of Marketing 2007](https://doi.org/10.1509/jmkg.71.3.39)). Inference: a tool should never
  privilege NPS over the full distribution; store the raw answer and derive every score from it.

**Minimum sample.**

- Half-width of a 95% interval, my arithmetic using var = 0.67 (the "maximum realistic" value implied by the
  constant 1.34 in [Lewis and Sauro](https://measuringu.com/nps-sig-test-sample-size/)): n = 100 gives ±16
  NPS points, n = 400 gives ±8, n = 1,000 gives ±5.
- For a proportion at 50%: n = 100 gives ±10 points, n = 400 gives ±5, n = 1,000 gives ±3 (my arithmetic).
- Platform floors found: 30 responses per driver recommended by
  [Qualtrics](https://www.qualtrics.com/support/vocalize/widgets/other-widgets/key-driver-widget/); 30 per
  banner as the default minimum at
  [Alida](https://insightcommunity.help.alida.com/enus/adhoc/reports_modern/significance_testing/significance_testing_modern.html)
  (search excerpt); a configurable "Min sample size" and a separate "Hide sample size" at
  [Medallia](https://docs.medallia.com/medallia-experience-cloud/reporting/advanced-reporting/sample-size)
  (search excerpt, no default found); HCAHPS publishes hospital scores from 25 completed surveys and gives
  star ratings only from 100
  ([HCAHPS fact sheet](https://www.hcahpsonline.org/globalassets/hcahps/facts/hcahps_fact_sheet_december_2024.pdf),
  [star ratings technical notes](https://hcahpsonline.org/globalassets/hcahps/star-ratings/tech-notes/january_2026_star-ratings_tech-notes.pdf);
  search excerpts).

### 2.2 Comparing two periods or two groups

**Verdict: confirmed.**

**Question.** Is the difference real, and how big is it?

**Accepted method for two NPS values.** Fact, from
[Lewis and Sauro, MeasuringU](https://measuringu.com/nps-significance-test/): apply the adjustment from 2.1
to each sample, then `se_diff = sqrt(var1/n1 + var2/n2)`, `z = |NPS1 − NPS2| / se_diff`, and the interval
for the difference is `diff ± z_crit × se_diff`. The article notes p < .05 is common in publishing and
p < .10 in industrial research. Inference: summing the variances assumes the two samples are independent.

**Sample needed to detect a difference.** Fact, from
[Lewis and Sauro](https://measuringu.com/nps-sig-test-sample-size/): per group `n = 1.34 × Z² / d² − 3`,
with Z = Z_alpha + Z_beta. At 95% confidence and 80% power: 260 per group for a 20-point difference, 465 for
15 points, 1,049 for 10 points, 4,204 for 5 points.

**Other metrics.** Two proportions: z-test (Qualtrics, above). Two means: Welch's t-test; three or more
groups: Welch's F with Games-Howell pairwise tests, which account for the many pairs
([Stats iQ](https://www.qualtrics.com/support/stats-iq/analyses/statistical-test-assumptions-technical-details/)).
Categorical by categorical: Fisher's exact where feasible, else chi-squared, which is biased when expected
cell counts are below 5 (same page).

**Usual mistakes.**

- Reporting "significant" without the size of the difference. Stats iQ reports effect size to show whether
  a difference has practical meaning (same page). The ASA states that conclusions should not rest on a
  p-value alone
  ([ASA statement 2016](https://doi.org/10.1080/00031305.2016.1154108)).
- Period comparisons where the same customers appear in both periods are not independent (inference).
- With very large samples every difference is significant; Culture Amp says the same of correlations
  ([Culture Amp](https://support.cultureamp.com/hc/en-us/articles/208026545); search excerpt). Inference:
  always show the interval and a minimum difference that matters.
- Qualtrics compares each period against each previous period, or every value against every other value,
  with no stated correction
  ([Qualtrics](https://www.qualtrics.com/support/vocalize/widgets/significance-testing-in-simple-charts-simple-tables-cx/)).
  Inference: with 12 months and 10 regions some arrows will appear by chance. See 2.14.

### 2.3 Mix-shift decomposition ("why did NPS drop in region X")

**Verdict: added. Not in the candidate list. No vendor page I read documents it.**

**Question.** Did the score move because groups scored differently, or because the mix of groups changed?

**Accepted method.** Fact:
[Kitagawa 1955, JASA](https://u.demog.berkeley.edu/~jrw/Biblio/Eprints/%20J-L/kitagawa.1955.pdf) splits
the difference between two overall rates into a rate component and a composition component. With group
share w and group rate r in periods 1 and 2:

```
total change = Σ (r2 − r1) × (w1 + w2)/2      rate effect
             + Σ (w2 − w1) × (r1 + r2)/2      mix effect
```

Inference: NPS, CSAT and averages are all means of per-response values, so the same split applies to them.
The split can be reported per group, which gives "the drop is 4 points; 3 come from a larger share of
first-time buyers, 1 from lower scores among repeat buyers".

**Usual mistakes.** Reading an overall change as a change in experience when only the mix moved. In the
extreme the overall trend reverses the trend inside every group
([Simpson's paradox, Stanford Encyclopedia](https://plato.stanford.edu/entries/paradox-simpson/)).
Inference: the response mix can shift too (a new survey channel, a new trigger), which is the same problem
on the feedback side.

**Minimum sample.** Not found. Inference: each cell needs enough responses for its own rate to be stable;
apply the small-sample rule from section 4c per cell and pool small cells into "other".

### 2.4 Response rate

**Verdict: confirmed.**

**Question.** What share of the people we asked answered?

**Accepted method.** Fact, from
[AAPOR Standard Definitions, 10th edition, 2023](https://aapor.org/wp-content/uploads/2023/05/Standards-Definitions-10th-edition.pdf),
with I = complete, P = partial, R = refusal and break-off, NC = non-contact, O = other, U = unknown
eligibility, e = estimated eligible share of the unknowns:

- `RR1 = I / ((I + P) + (R + NC + O) + U)`. The minimum rate.
- `RR2` counts partials as respondents. `RR3` and `RR4` multiply U by e; AAPOR calls RR3 the most commonly
  reported and says e must not be chosen to boost the rate. `RR5` and `RR6` drop U entirely.
- `COOP1 = I / ((I + P) + R + O)`: the share of contacted eligible cases that completed.
- For opt-in panels the figure should be called a participation rate, not a response rate, and "using such
  a rate as an indicator of possible nonresponse error makes little sense".

**What the platforms do.** Fact: Qualtrics defines email response rate as surveys *started* divided by
recipients sent minus bounced invitations
([Email distribution management](https://www.qualtrics.com/support/survey-platform/distributions-module/email-distribution/emails/email-distribution-management/);
search excerpt). Its other pages define completion rate two different ways, and the respondent funnel's
"Email Sent" includes reminders
([Distribution summary](https://www.qualtrics.com/support/survey-platform/distributions-module/distribution-summary/),
[XM Directory respondent funnel](https://www.qualtrics.com/support/vocalize/widgets/xm-directory-respondent-funnel/);
search excerpts). Inference: against AAPOR, the Qualtrics figure is higher twice over. It counts starts,
not completes, and it removes bounces (non-contacts), which AAPOR keeps in the denominator.

**Usual mistakes.** Unstated numerator (started, partial, complete) and denominator (invited, delivered,
eligible). Counting messages, not people. Mixing sampled and unsampled customers (inference from the
definitions above).

**Minimum sample.** A response rate is a proportion; use the interval from 2.1.

### 2.5 Non-response bias

**Verdict: confirmed, and it is the statistical basis of `coverage`.**

**Question.** Are the people who answered different from the people who did not, in a way that moves the
score?

**Accepted method.**

- Fact: response rate alone predicts bias poorly. A meta-analysis of 59 studies found very little
  correlation between non-response rate and measured bias
  ([Groves and Peytcheva 2008](https://doi.org/10.1093/poq/nfn011);
  [summary by the National Academies](https://www.nationalacademies.org/read/18293/chapter/4)). See also
  [Groves 2006](https://doi.org/10.1093/poq/nfl033) (not opened; cited from memory of the reference).
- Fact: the designs those studies used are the method: frames with rich variables on everyone, records
  matched to the sample, and follow-up of non-respondents
  ([RTI summary of Groves and Peytcheva](https://www.rti.org/publication/impact-nonresponse-rates-nonresponse-bias-meta-analysis)).
- Fact: bias in a mean is roughly the non-response share times the gap between respondents and
  non-respondents ([illustration in this survey-methods paper](https://arxiv.org/abs/1906.10082); search
  excerpt).
- Inference: operational data gives exactly the "rich frame". For every experience, Signals knows wait time,
  order value, tenure, channel, whether a ticket followed. Comparing respondents and non-respondents on
  those variables is the standard design, and few survey tools can run it because they do not hold the
  denominator.

**Evidence that it matters in CX.** Fact: in a chat service with logs and ratings, models suggested most
non-respondents were probably dissatisfied, the opposite of respondents
([Positivity bias in customer satisfaction ratings](https://arxiv.org/abs/1803.03346)). In patient surveys
mean satisfaction correlated positively with response rate, and bias of this kind could overstate
satisfaction ([PMC1464019](https://pmc.ncbi.nlm.nih.gov/articles/PMC1464019/)). Both from search excerpts.

**A public standard that adjusts for it.** Fact: CMS adjusts HCAHPS hospital scores for survey mode and
for patient mix, and concluded that after those adjustments no separate non-response adjustment is needed
([HCAHPS patient-mix adjustment document](https://hcahpsonline.org/globalassets/hcahps/mode-patient-mix-adjustment/july_2026_pma_web_document.pdf);
search excerpt). Mode effects are generally larger than patient-mix effects (same source). Inference: the
survey channel is a variable the catalog must carry, because scores from different channels are not
directly comparable.

**Usual mistakes.** Quoting a high response rate as proof of representativeness. Checking only demographics
when the outcome correlates with operational facts. Extrapolating a respondent score to everyone without
saying so (inference).

**Minimum sample.** Not found as a rule. Inference: the comparison is a set of two-group tests
(respondents vs non-respondents) over many variables, so it needs the scan correction from 2.14.

### 2.6 Coverage of a population

**Verdict: confirmed as a need. Not found as a named calculation in any vendor documentation.**

**Question.** Of everyone who had the experience, how many did we hear from, through which channel, and
how do the silent ones differ?

**Method.** Inference, built from 2.4 and 2.5: define the population as experiences (or contacts) in a
window; classify each as surveyed and answered, surveyed and silent, not surveyed, contacted support, both,
neither; report each share with a Wilson interval; then compare groups on operational measures.

**Closest vendor feature.** Fact: Qualtrics' respondent funnel tracks sent, bounced, started and finished
per contact
([XM Directory respondent funnel](https://www.qualtrics.com/support/vocalize/widgets/xm-directory-respondent-funnel/);
search excerpt). It starts from people who were invited, not from people who had the experience
(inference). The earlier landscape research found one vendor selling on "surveys see 3 to 5%" without
measuring the gap ([cx-landscape note, section 5.2](cx-landscape-actionable-theydo-journeytrack.md)).

**Usual mistakes.** Using invited people as the denominator. Double counting a customer with several
experiences. Treating "not sampled" as "did not respond" (inference; AAPOR separates eligibility, contact
and cooperation for this reason, see 2.4).

### 2.7 Key driver analysis

**Verdict: confirmed. The methods in use are few and the caveats are large.**

**Question.** Which factors go with a high or low outcome, and which should we work on?

**Methods the platforms actually use.**

| Platform | Method | Source |
|---|---|---|
| Qualtrics Key Drivers widget | Default: relative importance (Johnson's relative weights). Alternative: absolute Pearson r, the only method before 18 Feb 2022. Drivers that are not significant get 0 and are removed. | [Key Drivers widget](https://www.qualtrics.com/support/vocalize/widgets/other-widgets/key-driver-widget/) |
| Qualtrics Stats iQ | Relative weights with OLS for numeric outcomes, logistic for categorical; M-estimation and ridge as options. Weights are each input's share of explainable variation and sum to 100%. | [Regression and relative importance](https://www.qualtrics.com/support/stats-iq/analyses/regression/) |
| Qualtrics XM Discover | Impact score from a machine learning model, normalised across drivers in the run, roughly −1 to 1; model quality by AUC. | [Driver results](https://www.qualtrics.com/support/xm-discover/studio/drivers/working-with-driver-results-studio/) |
| Medallia Agile Research | Importance as absolute Pearson r (the page also says multiple linear regression); a driver is "key" above 0.50; plotted against normalised average rating in four quadrants. | [Reading a KDA](https://docs.medallia.com/medallia-agile-research/reporting/reportbuilder/reading-a-key-driver-analysis-kda) |
| Medallia Experience Cloud, text topics | Impact score: gap between the topic's mean score and the overall mean, weighted by the topic's share of records. Changes when filters change the base. | [Impact score](https://docs.medallia.com/medallia-experience-cloud/analysis/text-analytics/text-analytics-metrics/impact-score) (search excerpt only) |
| InMoment | "True Driver Analysis", described on a blog; method not documented. | [InMoment blog](https://inmoment.com/?p=17816) (search excerpt only) |

**The methods and their caveats.**

- **Correlation.** Simple, and it measures each driver's overall relationship with the outcome. It does not
  adjust for other drivers (fact, Qualtrics widget page). Bain argues for it for exactly that reason: with
  collinear drivers, regression, random forest importance, Shapley values, relative weights and partial
  correlations all measure marginal importance and understate collinear drivers; Bain recommends ranking by
  Pearson correlation, then checking which top drivers move together, and Spearman when data are non-normal
  ([Bain, driver analysis with collinear variables](https://www.bain.com/insights/mission-possible-driver-analysis-with-collinear-variables/)).
- **Multiple regression.** Coefficients are unstable when inputs correlate, which survey items usually do
  (fact, [Stats iQ regression page](https://www.qualtrics.com/support/stats-iq/analyses/regression/)).
- **Relative weights / Shapley.** Qualtrics calls relative importance the best practice for survey data and
  says it is a variation of Shapley analysis and an efficient approximation of dominance analysis; methods
  cited are Lipovetsky and Conklin (2001) and Tonidandel and LeBreton (2009) (same page). The Shapley
  decomposition of R² is the "LMG" measure; with correlated regressors the different decomposition methods
  give "quite different results"
  ([Grömping 2007, The American Statistician](https://prof.bht-berlin.de/fileadmin/prof/groemp/downloads/amstat07mayp139.pdf);
  search excerpt).
- Inference: Qualtrics and Bain reach opposite recommendations from the same problem. Neither is wrong.
  Correlation answers "what goes with the outcome", relative weights answer "how is explained variance
  shared". A tool should say which question it answers and show which drivers are correlated with each
  other.

**Association, not cause.** Fact: Medallia's page says "a high correlation does not necessarily imply a
causal relationship". The Qualtrics pages do not discuss causation and use causal wording ("driving",
XM Discover's outcome as data "the causes of which you are looking for") (pages above). Inference: the
planned "labelled association not cause" is stricter than the market leader's own documentation.

**For event data (the planned `drivers`).** Inference: the CX platforms rank rating questions and text
topics. Signals ranks properties and prior events against an outcome. The natural measures are:

- support = share of the population with the factor;
- lift = outcome rate with the factor divided by outcome rate without (a rate ratio), with an interval;
- absolute difference in the outcome, with an interval;
- "impact" = difference times support, which is the shape of Medallia's impact score (fact above) and
  answers "how many points of the total does this explain".

These are standard definitions; the lift and support terms come from association-rule mining
([Agrawal, Imieliński and Swami 1993](https://doi.org/10.1145/170035.170072); not opened).

**Usual mistakes.** Ranking by lift alone, which favours rare factors (inference). Scanning hundreds of
factors without correction (see 2.14). Reading importance as the gain from fixing the driver (inference).
Using a factor that happens after, or because of, the outcome: a refund follows a bad delivery (inference;
"prior events" in the plan handles it if time order is enforced). Missing data: Stats iQ imputes inputs and
warns above 50% imputed
([Stats iQ regression](https://www.qualtrics.com/support/stats-iq/analyses/regression/)).

**Minimum sample.**

- Qualtrics: at least 30 responses per driver; complete responses must exceed the number of drivers; at
  most 50 drivers; Stats iQ recommends 1 to 10 inputs (pages above).
- Medallia: at least `50 + 8 × number of drivers` respondents (Tabachnick and Fidell), else no chart; about
  650 respondents to detect a correlation of 0.10 with 80% power
  ([Reading a KDA](https://docs.medallia.com/medallia-agile-research/reporting/reportbuilder/reading-a-key-driver-analysis-kda)).
- XM Discover lets the user set a minimum driver volume and warns that low-volume drivers are most affected
  by sampling
  ([Driver results](https://www.qualtrics.com/support/xm-discover/studio/drivers/working-with-driver-results-studio/)).

### 2.8 Time between two events, and the threshold past which satisfaction drops

**Verdict: confirmed, in two parts. The duration is routine. The threshold is frequent in sales material
and easy to get wrong.**

**Question.** How long did it take, and from what duration does the score fall?

**Duration: accepted method.**

- Fact: Qualtrics computes time between ticket statuses as end date minus start date, in units from seconds
  to weeks, with "first time" and "most recent" variants to handle reopened tickets; elapsed time, no
  business hours mentioned; handling of still-open tickets is not stated
  ([Time between ticket statuses](https://www.qualtrics.com/support/vocalize/dashboard-settings-cx/time-between-ticket-statuses/)).
- Fact: when some cases have not finished yet (censored), dropping them or treating the time so far as the
  final time biases the result; the Kaplan-Meier method keeps them in the risk set until they are censored,
  and the median is the time at which half have had the event
  ([Kaplan-Meier tutorial, PMC8478547](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8478547/); search
  excerpt).
- Inference: durations are skewed, so report median and upper percentiles, not the mean alone. Recent
  periods always look faster because the slow cases are still open; this is censoring and needs a warning.

**Threshold: accepted method.**

- Fact: one vendor's showcased findings are all of this form ("past 6 min 12 s waiting, NPS drops")
  ([cx-landscape note, section 1.4](cx-landscape-actionable-theydo-journeytrack.md)). Its method is not
  documented.
- Fact: research on waiting finds the relationship is often non-linear, and that perceived wait and the gap
  to expected wait matter alongside actual wait
  ([Davis and Heineke 1998](https://www.emeraldinsight.com/doi/abs/10.1108/09564239810199950); a
  [Bayesian threshold model on retail bank branches](https://link.springer.com/article/10.1007/s11002-010-9115-0);
  search excerpts).
- Fact: cutting a continuous variable in two is costly. It is roughly equivalent to discarding a third of
  the data, and leaves residual confounding
  ([Royston, Altman and Sauerbrei 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC1458573/)).
- Inference: the defensible output is a curve first (score by duration band, each band with an interval and
  count), then a break point only if the data support one, with an interval on the break point itself
  (bootstrap or segmented regression). A break point found by searching all cut points and then tested on
  the same data is overstated; say so in the receipt.

**Usual mistakes.** Reporting a threshold to the second from a few hundred responses. Ignoring that who
waits long is not random (busy stores, complex cases). Using only finished cases (all inference except the
dichotomisation fact above).

**Minimum sample.** Not found. Inference: every band needs to pass the small-sample rule; fewer than about
5 usable bands cannot support a threshold claim.

### 2.9 Before/after comparison of a change

**Verdict: confirmed. Vendors show it as an annotated chart only.**

**Question.** Did the change we shipped move the score?

**What the platforms do.** Fact: the journey tools mark shipped changes on a metric's time axis with no
attribution method ([cx-landscape note, sections 2.4 and 3.4](cx-landscape-actionable-theydo-journeytrack.md)).
Qualtrics offers "compare to previous period" or to one year earlier
([Qualtrics](https://www.qualtrics.com/support/vocalize/widgets/significance-testing-in-simple-charts-simple-tables-cx/)).

**Why the naive comparison misleads.**

- **Seasonality and trend.** Fact: interrupted time series is the accepted design when no control group
  exists; it models the level and slope before the change and tests for a change in either, and must handle
  seasonal patterns, autocorrelation and other events at the same time
  ([Bernal, Cummins and Gasparrini 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5407170/); note the 2020
  correction to its equation).
- **Regression to the mean.** Fact: unusually high or low measurements tend to be followed by ones closer
  to the mean, which can look like real change; it is handled by design (a comparison group) or by
  adjusting for the baseline
  ([Barnett, van der Pols and Dobson 2005](https://pubmed.ncbi.nlm.nih.gov/15333621/); note the 2015
  correction to its formula). Inference: CX teams fix the worst store or the worst month, which is exactly
  the case where this bites.
- **Mix shift.** See 2.3.

**Accepted method, in order of strength** (inference from the two tutorials above): a comparison group
that did not get the change (difference in differences); the same period one year earlier; an interrupted
time series with enough points before and after; and last, a plain before/after labelled as uncontrolled.

**Minimum sample.** Per period, the comparison numbers in 2.2. For a time series: not found as a rule in
the pages I read.

### 2.10 Funnel drop-off

**Verdict: confirmed, with definitions borrowed from product analytics because CX platform docs do not
define it for operational events.**

**Question.** Of those who started, how many reached each step, and where did they stop?

**Accepted method.** Fact, from Amplitude: count unique users by default (event totals optional); require
a stated step order; require completion inside a conversion window (default one day, up to 366 days);
optionally hold a property constant so the unit becomes the user-and-property pair, for example the same
session; when a user qualifies several times, keep one conversion (the earliest and longest); take
breakdown properties from the point of entry
([How Amplitude computes conversions](https://amplitude.com/docs/analytics/charts/funnel-analysis/funnel-analysis-how-amplitude-computes-conversions),
[funnel FAQ](https://amplitude.com/docs/analytics/charts/funnel-analysis/faq); search excerpts).

**Inference for Signals.** "Hold a property constant" is the object: steps must be on the same order or the
same ticket. The unit must be stated (experiences or contacts). Entries too recent to have had the full
window should be excluded or flagged, for the censoring reason in 2.8.

**Usual mistakes.** Counting events instead of units. No window. Comparing funnels with different
windows. Reading the last period's drop as real when the window has not elapsed (inference).

**Minimum sample.** Each step conversion is a proportion; Wilson interval, 2.1.

### 2.11 Repeat contact and first contact resolution

**Verdict: confirmed. The definition varies more than any other metric here.**

**Question.** Was the issue solved the first time, or did the customer have to come back?

**Accepted methods.**

- Fact, SQM Group. External (survey) FCR = customers who say the issue was resolved, on one call, with no
  other channel used, divided by customers surveyed. Internal FCR = contacts with no repeat about the same
  reason, divided by unique first contacts. The repeat window is chosen by the organisation: 1 to 30 days,
  varying by call reason (their example: 30 days for claims, 5 days for status questions). Internal FCR
  typically reads 10 to 20 points higher than survey FCR
  ([SQM, calculating FCR](https://sqmgroup.com/resources/library/blog/calculate-first-call-resolution-rate)).
- Fact, Sprinklr. Case-level FCR = cases with reopen count 0, closed status and exactly one assignment,
  divided by total cases; a response-level variant requires a single brand response. For voice, a call is
  non-FCR if the same case gets another call; "time since last call" needs a user-defined window. The page
  warns that tagging "cannot measure the quality or effectiveness of a resolution" and that survey-based
  FCR depends on who responds
  ([Sprinklr, Agent FCR](https://www.sprinklr.com/help/articles/voice-use-cases/agent-fcr/63d67fa3468ae80d39346af5)).
- Fact: Sprinklr's blog gives a different denominator (tickets received)
  ([Sprinklr blog](https://www.sprinklr.com/blog/first-contact-resolution/); search excerpt).

**Inference for Signals.** Repeat contact is a pattern over events: a second contact by the same customer,
about the same object or reason, within N days of the first. It needs three declared parameters: what
counts as a contact, what makes two contacts "the same issue", and the window. With feedback joined, both
FCR versions can be computed and their gap shown.

**Usual mistakes.** No window, or one window for all contact reasons. Counting a closed ticket as resolved.
Missing repeats that arrive on another channel. Judging the most recent days before the window has elapsed
(SQM and Sprinklr facts above; the last point is inference).

**Minimum sample.** A proportion; SQM's benchmark uses a minimum of 400 surveys per call centre
([SQM research page](https://sqmgroup.com/research/customer-experience-studies); search excerpt).

### 2.12 Weighting or raking to a known population

**Verdict: confirmed as a platform feature. Less frequent in operational CX than the others. It needs the
denominator Signals holds.**

**Question.** What would the score be if respondents had the same make-up as the population?

**Accepted method.**

- Fact: raking (iterative proportional fitting) adjusts weights one variable at a time until every
  variable's weighted distribution matches its target; it needs only the marginal shares; in Pew's test the
  choice of variables mattered more than the choice of method
  ([Pew Research, how different weighting methods work](https://www.pewresearch.org/methods/2018/01/26/how-different-weighting-methods-work/)).
- Fact: Qualtrics offers raked ("rim target"), cell-based and static weighting, uses iterative proportional
  fitting, and reports a "sample balance" efficiency measure plus minimum and maximum weights
  ([Response weighting](https://www.qualtrics.com/support/survey-platform/data-and-analysis-module/response-weighting/)).
  Forsta crosstabs use "Random Iterative Method (RIM)" weighting
  ([Forsta crosstabs](https://forstasurveys.zendesk.com/hc/en-us/sections/4409233679515-Crosstabs); search
  excerpt).
- Fact: unequal weights cost precision. Kish's design effect is `1 + CV²(weights)` and the effective sample
  size is `n / deff`
  ([PracTools vignette](https://cran.r-project.org/web/packages/PracTools/vignettes/Design-effects.html)),
  which equals `(Σw)² / Σw²`, the form Forsta uses as "effective base" for tests on weighted data
  ([Forsta z-test article](https://forstavisualizations.zendesk.com/hc/en-us/articles/4410193544987-How-Is-a-Z-test-Being-Calculated-in-Forsta-Visualizations);
  search excerpt).
- Inference: where the full population is known per cell (it is, in Signals), plain post-stratification is
  simpler than raking: weight each cell by population share divided by respondent share.

**Usual mistakes.** Computing intervals with the raw n after weighting. Weighting on demographics that do
not relate to the score. Extreme weights from tiny cells (Qualtrics notes sample balance falls as weights
become extreme, page above). Presenting a weighted score without the unweighted one (inference).
Weighting fixes differences on the weighting variables only; it does not remove bias from causes that are
not measured (inference from 2.5).

**Minimum sample.** Not found in vendor pages (Qualtrics gives none). Inference: collapse cells below the
small-sample rule before weighting and report the effective sample size.

### 2.13 Trend and alerting on a shift

**Verdict: confirmed. Platforms test pairs of periods; the accepted method for monitoring is a control
chart.**

**Question.** Is the latest value a real shift or normal variation?

**Accepted method.**

- Fact: for a proportion, the p-chart has centre line p̄ (pooled over the baseline) and limits
  `p̄ ± 3 × sqrt(p̄ × (1 − p̄) / n)` per period
  ([NIST handbook, 6.3.3.2](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc332.htm)).
- Fact: with large subgroups the limits become very narrow and false alarms multiply, because real
  processes vary more than the binomial model allows; the Laney P′ chart widens the limits by the observed
  between-period variation
  ([Minitab, overdispersion](https://support.minitab.com/minitab/help-and-how-to/quality-and-process-improvement/control-charts/supporting-topics/understanding-attributes-control-charts/overdispersion-and-underdispersion/)).
- Fact: NHS England's "Making Data Count" programme standardises on XmR charts with rules such as a point
  outside the limits and a run of points on one side of the mean (sources give six or seven points), and
  publishes SQL for it
  ([NHS England SQL for SPC](https://www.england.nhs.uk/structured-query-language-sql-statistical-process-control/),
  [NSW guide citing the rules](https://cec.health.nsw.gov.au/safety-intelligence/data-tools/statistical-process-control-chart);
  search excerpts).
- Inference: for NPS use the same idea with the NPS variance from 2.1 in place of p(1 − p). For a `watch`,
  the minimum detectable change follows from 2.2: at 400 responses per period only a shift of roughly 15
  points is reliably detected.

**Usual mistakes.** Alerting on "lower than last month" (half of all months are). Fixed thresholds with no
regard to n. Checking every day and every segment until something fires, which is the multiple-comparison
problem over time (inference; see 2.14). Recent periods are incomplete because responses arrive late
(inference; HCAHPS models response lag explicitly, see 2.5).

**Minimum sample.** Not found as a rule in the pages read. Inference: a baseline of about 20 periods is the
usual textbook guidance for control limits; I did not verify a source for that number.

### 2.14 Multiple comparisons when scanning segments or drivers

**Verdict: added. Vendor handling is partial and mostly undocumented.**

**Question.** We looked at 200 segments and factors. Which findings would have appeared by chance?

**Accepted method.** Fact: the Benjamini-Hochberg procedure controls the false discovery rate, the expected
share of false findings among those reported; it is less strict than family-wise control and has more power
([Benjamini and Hochberg 1995](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)).

**What the platforms do.** Fact: Stats iQ uses Games-Howell for pairwise group tests and flags contingency
cells at alpha, alpha/5 and alpha/50; the Key Drivers widget says Pearson "applies a stricter standard as
the number of drivers grows"; dashboard significance testing states no correction
([Stats iQ](https://www.qualtrics.com/support/stats-iq/analyses/statistical-test-assumptions-technical-details/),
[Key Drivers widget](https://www.qualtrics.com/support/vocalize/widgets/other-widgets/key-driver-widget/),
[dashboard widgets](https://www.qualtrics.com/support/vocalize/widgets/significance-testing-in-simple-charts-simple-tables-cx/)).
Medallia, Forsta, InMoment, Sprinklr: not found.

**Inference.** An agent will scan far more cuts than a person clicking through a dashboard. This is the
convention most worth fixing once.

### 2.15 Linking experience to outcomes (churn, spend): "ROI of CX"

**Verdict: confirmed. The accepted practice is descriptive and correlational.**

**Question.** Are customers with better experiences worth more, and what is an improvement worth?

**Accepted method.**

- Fact, Bain: group customers into promoters, passives and detractors; compute lifetime value per group
  from retention, spend, cost to serve and referrals; compare. Example findings: a promoter worth about two
  and a half times a detractor; promoter attrition one third of detractor attrition. Bain adds that
  relative NPS does not explain relative growth in every industry
  ([Bain, the economics of loyalty](https://www.bain.com/insights/the-economics-of-loyalty/); search
  excerpt).
- Fact, XM Institute: its ROI studies relate self-reported satisfaction to stated intentions to buy more,
  recommend and trust, across large consumer samples; the 2024 study reports a correlation of 0.82 between
  satisfaction and loyalty at the aggregate level
  ([Global ROI of CX 2024](https://www.qualtrics.com/research/global-roi-cx-2024/); search excerpt).
  Inference: that is intention, not behaviour.
- Fact, critique: firm-level claims for NPS as the best growth predictor did not replicate
  ([Keiningham et al. 2007](https://doi.org/10.1509/jmkg.71.3.39)).

**Inference for Signals.** With events, the outcome can be behaviour: did the customer order again within
90 days, did the account close. The correct design is a cohort: score measured first, outcome observed in a
fixed window after it, same window for everyone, customers without a full window excluded. This is the one
place Signals can do something the survey platforms' ROI material does not.

**Usual mistakes.** Outcome window overlapping the score date. Survivorship: only customers who stayed long
enough to be surveyed are in the data. Reading the promoter-detractor gap as what a conversion would earn;
promoters differ in many ways (tenure, plan, usage). Extrapolating respondent value to non-respondents (all
inference; see 2.5 and 2.7).

**Minimum sample.** Two-group comparison numbers from 2.2 apply per score group.

### 2.16 Closed-loop follow-up metrics

**Verdict: confirmed. Simple counts and durations.**

**Question.** Did we get back to unhappy customers, how fast, and did it help?

**Accepted method.**

- Fact, Bain: the inner loop sends feedback to the employee who can act on it, who calls the customer back;
  follow-up goes to detractors, to anyone who asked for contact and to respondents with something
  significant to say. In Bain's survey of companies, 61% of respondents classed as promoters of their own
  Net Promoter System say they call detractors within 48 hours, against 34% of those classed as detractors
  ([Bain, closing the loop](https://www.bain.com/insights/closing-the-loop/),
  [Bain, assessing your Net Promoter System](https://www.bain.com/insights/loyalty-insights-assessing-your-net-promoter-system/);
  search excerpts). The 48 hours is a reported practice, not a rule.
- Fact, Qualtrics: ticket reporting gives resolution time (minutes from creation to closed), time between
  any two statuses, and a filter for tickets exceeding an SLA in a status
  ([Ticket reporting](https://www.qualtrics.com/support/vocalize/widgets/ticket-reporting/),
  [time between ticket statuses](https://www.qualtrics.com/support/vocalize/dashboard-settings-cx/time-between-ticket-statuses/)).
  A "follow-up rate" as a built-in metric: not found.
- Inference: the set is follow-up rate (followed up / eligible), time to first contact, share within SLA,
  resolution time, and the later outcome of followed-up customers against those not followed up.

**Usual mistakes.** Denominator of tickets created, not customers eligible. Comparing recovered and
unrecovered customers as if follow-up were random, when agents choose whom to call (inference).

### 2.17 Touchpoint vs relationship measurement

**Verdict: confirmed as a recurring distinction. It is a property of the feedback, not a calculation.**

- Fact: Bain separates three kinds of NPS: experience (after selected interactions), relationship (regular
  outreach to a sample of own customers) and competitive benchmark (own and competitors' customers); each
  informs different decisions
  ([Bain, competitive benchmark NPS](https://www.bain.com/insights/the-benefits-of-a-competitive-benchmark-net-promoter-score/);
  search excerpt). Qualtrics uses "relational" and "transactional"
  ([Qualtrics](https://www.qualtrics.com/articles/customer-experience/transactional-vs-relational-nps/)).
- Inference: transactional feedback joins to one experience (an object); relationship feedback joins to a
  customer over a period and to all experiences in it. Mixing the two in one score, or joining a
  relationship answer to a single order, is the usual mistake. The catalog should carry the type and the
  tools should refuse to pool across types without saying so.

---

## 3. What the platforms document, side by side

| | Qualtrics | Medallia | Forsta | Sprinklr | InMoment |
|---|---|---|---|---|---|
| NPS test | Welch t on +100/0/−100 | Significance report helper, alpha 0.05 default; test not found | Z-test or t-test for proportions and means | Not found | Not found |
| Interval method for NPS at small n | Not found | Not found | Not found | Not found | Not found |
| Minimum sample | 30 per driver; t-test ranked at ≤15 per group | Configurable min and hide thresholds; KDA 50 + 8k | Configurable; six confidence levels 80 to 99.8 (Forsta Studio) | Not found | Not found |
| Multiple comparisons | Games-Howell in Stats iQ; none stated in dashboards | Not found | Not found | Not found | Not found |
| Key drivers | Relative weights (default) or Pearson | Pearson r, threshold 0.50; impact score for topics | Not found | Not found | Named, undocumented |
| Weighting | Rake, cell, static | Not found | RIM; effective base in tests | Not found | Not found |
| Response rate | Started / (sent − bounced) | Not found | Not found | Not found | Not found |
| FCR | Not a documented metric | Not found | Not found | Case-level and response-level definitions | Not found |
| Closed loop | Resolution time, time between statuses, SLA filter | Not found | Not found | Not found | Not found |
| Before/after | Previous period or one year earlier | Period comparison in Root Cause Assist | Not found | Not found | Not found |

Sources are in section 2. "Not found" for Medallia Experience Cloud, Forsta and InMoment partly reflects
pages I could not open (section 5), so treat those cells as unknown, not as absent.

---

## 4. Synthesis

### 4a. Calculations the tool must do natively, ranked

Ranking is my inference: frequency (section 1 and how many vendor pages cover it) times how easy it is to
get subtly wrong (section 2). The facts each rests on are cited in the section named.

| Rank | Calculation | Why native | Planned tool | Basis |
|---|---|---|---|---|
| 1 | Score with correct interval, by segment, counted per experience or contact | Asked constantly; NPS variance and small-n behaviour are routinely wrong; row counting inflates n | `query` | Fact: 2.1 |
| 2 | Comparison of two periods or groups: difference, interval, test, effect size | The "did it change" question; platforms test pairs with no correction and no effect size in dashboards | `compare` | Fact: 2.2 |
| 3 | Mix-shift decomposition of a change (rate effect vs mix effect, per group) | The correct first answer to "why did NPS drop in region X"; no vendor documents it; an agent writing SQL will not do it unprompted | `compare` (as a standard part of its output). Today: **no tool covers this** | Fact: 2.3 for the method; inference for the gap |
| 4 | Coverage and non-response comparison: population, who answered, who contacted support, how the silent differ | Needs the denominator that survey tools lack; response rate alone is a known poor guide | `coverage` | Fact: 2.4, 2.5; inference: 2.6 |
| 5 | Drivers: rank properties and prior events by difference, lift, support and impact, with intervals, time order enforced and false-discovery control | Most requested analysis; every shortcut (rare factors, scanning, post-outcome factors, causal wording) produces confident nonsense | `drivers` | Fact: 2.7, 2.14 |
| 6 | Duration between two events as a measure, with censoring handled, and score-by-duration curve with an optional break point | Headline finding in the market; censoring and threshold search both bias results | Duration as a declared measure in `catalog`; curve and break point in `drivers`; single cases in `timeline` | Fact: 2.8; landscape note 5.3 |
| 7 | Shift detection for monitoring: control limits that respect n and overdispersion, run rules, minimum detectable change stated | Naive alerts fire constantly or never | `watch` | Fact: 2.13 |
| 8 | Outcome linkage: score first, behaviour in a fixed later window, full-window cohorts only | The "ROI of CX" question; time-order and survivorship errors are invisible in SQL | Partly `compare` and `drivers`. The cohort design with an outcome window: **no tool covers this** explicitly | Fact: 2.15 for practice; inference for design |
| 9 | Repeat contact / FCR: same customer, same issue, within a declared window, with unelapsed windows excluded | Definition varies by vendor; window and "same issue" are the whole metric | **No tool covers this.** Best fit: a declared recurrence measure in `catalog`, consumed by `query` and `drivers` | Fact: 2.11 |
| 10 | Funnel with unit, order, conversion window and held-constant object | Standard, but unit and window errors are common | `funnel` | Fact: 2.10 |
| 11 | Before/after of a change with a stated design (control group, same period last year, interrupted series, or labelled uncontrolled) | Seasonality, mix and regression to the mean make the naive version wrong more often than right | `compare`, with the design named in the receipt | Fact: 2.9 |
| 12 | Post-stratified score: what the score would be at population mix, with effective sample size | Cheap once coverage exists; shows how much non-response could matter | **No tool covers this.** Best fit: an option on `coverage` or `query` | Fact: 2.12; inference for placement |

`paths` and read-only `sql` have no entry: I found no recurring CX calculation that is a path analysis
(fact: not found in any source read; the journey tools place data on steps by hand, per the landscape
note). Inference: `paths` is exploratory support for `funnel` and `drivers`, not a recurring calculation in
its own right.

### 4b. Calculations that can be left to SQL

All inference. These are counts, sums and simple ratios where the definition is the only difficulty, and
the definition can live in the catalog.

- Closed-loop counts and rates: follow-up rate, share within SLA, tickets open by age (2.16). The durations
  inside them come from the declared duration measures.
- Simple response and completion rates once numerator and denominator are named (2.4). The interval, if
  wanted, comes from `query`.
- Full answer distributions, top-box and bottom-box shares for a fixed group.
- Volumes: contacts per customer, tickets per order, contact reasons.
- Lifetime value per score group from spend and retention figures already computed (2.15).
- Listing the cases behind a number (the tickets over SLA, the detractors not yet called).
- TheyDo-style step metrics in fixed column shapes (`date, detractors, promoters, respondents`), as noted in
  the landscape research.

Not safe to leave to SQL, although they look simple: any interval or test (2.1, 2.2), anything with a time
window that may not have elapsed (2.8, 2.10, 2.11, 2.15), anything scanned across many cuts (2.14), and
any "why did it change" (2.3).

### 4c. Statistical conventions to fix once for all tools

Each line: the convention, then fact (with source) or inference.

1. **Unit of analysis.** Every count states its unit: experiences, contacts or responses. One response per
   experience; repeated answers from one customer are flagged. Inference; the tests in use assume
   independent samples (2.1).
2. **Raw answers stored, scores derived.** NPS, CSAT, CES and top-box are definitions over the raw scale,
   stored in the catalog with scale and box. Inference; definitions vary by source (fact, 2.1).
3. **Interval for a proportion: Wilson.** Fact: Wald is unreliable; Wilson or Jeffreys recommended for
   n ≤ 40, Agresti-Coull above ([Brown, Cai, DasGupta 2001](https://projecteuclid.org/euclid.ss/1009213286)).
   Inference: use Wilson at every n so there is one method.
4. **Interval for NPS: adjusted Wald with 3 added responses** (3/4 promoter, 3/4 detractor, 3/2 passive),
   variance `p_pro + p_det − (p_pro − p_det)²`. Fact: [Rocks 2016](https://arxiv.org/abs/1601.07235).
5. **Difference of two NPS: adjusted variances summed, z-test.** Fact:
   [Lewis and Sauro](https://measuringu.com/nps-significance-test/). Inference: valid for independent
   samples only; say so when the same customers are in both.
6. **Means: Welch's t-test, rank-based when a group has 15 or fewer values; three or more groups:
   Welch's F with Games-Howell.** Fact: this is what
   [Stats iQ](https://www.qualtrics.com/support/stats-iq/analyses/statistical-test-assumptions-technical-details/)
   does. Inference: adopting the market leader's documented defaults makes results comparable.
7. **Default confidence 95%, two-sided; always show the interval and the absolute difference, never a bare
   "significant".** Fact: Medallia's default alpha is 0.05
   ([significance testing report helper](https://docs.medallia.com/en/medallia-experience-cloud/reporting/advanced-reporting/standard-reports/satisfaction-reports/significance-testing-report-helper);
   search excerpt); 90% is also common in industry
   ([Lewis and Sauro](https://measuringu.com/nps-significance-test/)); the ASA warns against decisions on
   p-values alone ([ASA 2016](https://doi.org/10.1080/00031305.2016.1154108)). The choice of 95% is
   inference.
8. **Multiple comparisons: Benjamini-Hochberg at 5% whenever a tool scans more than one segment, factor or
   period; the receipt states how many comparisons were made.** Fact for the method:
   [Benjamini and Hochberg 1995](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x). Inference for the
   policy.
9. **Small-sample thresholds.** Inference, anchored on the facts in 2.1 and 2.7: below 10 units, show the
   count and no score; from 10 to 29, show the score with interval and a "small sample" warning and make no
   significance claim; from 30, normal. For drivers, require at least 30 units with the factor and
   `50 + 8 × factors` overall. The anchors are Qualtrics' 30 per driver, Alida's default 30, HCAHPS' 25
   and 100, and Medallia's `50 + 8k`. The exact cut-offs are a product choice.
10. **Weights: intervals use the effective sample size `(Σw)² / Σw²`; the unweighted score is always shown
    beside the weighted one.** Fact for the formula:
    [PracTools](https://cran.r-project.org/web/packages/PracTools/vignettes/Design-effects.html); Forsta
    does the same (2.12). Inference for the display rule.
11. **Time windows: a unit enters a rate only when its full window has elapsed; durations report median
    and percentiles and state how many cases are still open.** Fact for censoring:
    [PMC8478547](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8478547/). Inference for the rule.
12. **Change over time: every comparison of periods reports the mix effect next to the rate effect.** Fact
    for the method: [Kitagawa 1955](https://u.demog.berkeley.edu/~jrw/Biblio/Eprints/%20J-L/kitagawa.1955.pdf).
    Inference for making it a default.
13. **Before/after: the receipt names the design** (controlled, year-on-year, interrupted series,
    uncontrolled) and an uncontrolled result carries a warning naming seasonality, mix and regression to
    the mean. Fact for the risks: 2.9. Inference for the rule.
14. **Association, not cause.** Driver and comparison output uses "associated with", "goes with", "higher
    among"; never "drives", "causes", "impact of" or "because", unless the design was a controlled
    comparison. Fact: Medallia states the caveat; Qualtrics does not and uses causal words (2.7). Inference
    for the wording rule. Factors must precede the outcome in time, and factors correlated with each other
    are shown as a group (fact for the collinearity problem: Bain, 2.7).
15. **Feedback type and channel are part of every receipt.** Transactional and relationship feedback are
    not pooled; a change of survey channel inside the compared periods raises a warning. Fact: Bain's
    three types (2.17); HCAHPS mode adjustment (2.5). Inference for the rule.
16. **Extrapolation is explicit.** A respondent score is labelled as covering respondents; any statement
    about the whole population comes from `coverage` or a post-stratified estimate and says which. Fact for
    the risk: 2.5. Inference for the rule.

---

## 5. Open questions and access limits

- **Medallia Experience Cloud documentation returned HTTP 403 or an "unsupported browser" page** for every
  page tried: impact score, sample size, significance testing report helper, Root Cause Assist, Insights
  Assistant. Claims about them come from search-result excerpts and are marked. The Medallia Agile Research
  KDA page was read in full.
- **Forsta help centres returned HTTP 403** (Forsta Visualizations z-test article, Forsta Studio
  significance testing overview). The effective-base formula, the six confidence levels and RIM weighting
  come from search excerpts. Forsta's handling of multiple comparisons is unknown.
- **InMoment: no method documentation found** for significance, intervals, drivers or minimum samples. Only
  a blog post naming "True Driver Analysis".
- **Sprinklr: only the FCR help article was read.** Sprinklr's survey statistics, if any, were not found.
- **Journal pages** for Groves 2006, Groves and Peytcheva 2008, Morgan and Rego 2006, Keiningham et al.
  2007, the ASA statement and Benjamini-Hochberg 1995 block automated access. Findings are from abstracts,
  repository pages and summaries. Agrawal et al. 1993 and Groves 2006 were not opened at all.
- **Corrections exist** for two cited tutorials: Barnett et al. 2005 (formula, 2015) and Bernal et al. 2017
  (equation and code, 2020). Use the corrected versions before implementing.
- **The CES definition** is taken from a secondary source; CEB/Gartner's own statement of CES 2.0 was not
  found.
- **NHS "Making Data Count" run rule**: sources give six or seven points. The primary rule document was not
  found.
- **Not verified with a source:** the 20-period baseline for control limits (2.13); the small-sample
  cut-offs in 4c item 9 are my choice between cited anchors.
- **Not researched:** text and topic analytics (Text iQ, XM Discover beyond drivers), sampling and survey
  throttling rules, benchmarking against external norms, and employee experience conventions such as
  anonymity thresholds, which will matter when EX is added.
- **Open design question for planning:** whether mix decomposition and the outcome-window cohort belong
  inside `compare`, or whether one of them deserves its own tool. The research supports the calculations,
  not the placement.
