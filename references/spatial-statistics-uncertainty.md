# Spatial statistics and uncertainty: How to analyze spatial data and talk about error

Answers the question "how do you test spatial data, model it, and report its error?" Read this when the
user is doing Moran / hot-spot analysis, GWR, spatial regression, interpolation / kriging, or needs to
assess the accuracy of a classification map. Cross-validation and leakage are in
`spatial-machine-learning.md`; the conceptual foundation for scale and zoning is in
`giscience-foundations.md`.

## Core views

1. **Spatial autocorrelation statistics describe pattern, not causes; a significant Moran's I does not
   prove "diffusion" or "spillover".** Moran's I standardizes the products of variable values and their
   spatially weighted neighbor values, yielding an overall measure of whether similar values are similar
   (Moran, 1950); Geary's C measures a weighted average of squared differences between neighboring
   values—below 1 indicates positive correlation, above 1 negative correlation—and is more sensitive to
   local differences (Geary, 1954). Both require a predefined spatial weights matrix (W), and results change
   with the weight definition and with scale. Mechanism: neighboring units share environment, institutions,
   and processes, so a similar pattern can come either from real interaction or from an unobserved common
   factor—the statistic cannot separate the two. Strength of evidence: methodological consensus.

2. **The correlation range is the most important single number in spatial analysis: it sets weights,
   bandwidths, block sizes, and interpolation neighborhoods.** The result of Moran's I is sensitive to
   weight definition and scale (Moran, 1950), which means "how far away should neighbors be" must be
   measured first, not assumed from adjacency. [Experience] Practice: compute Moran's I across distance
   bands (a correlogram) or an empirical variogram and see where autocorrelation decays to zero—that is the
   correlation range; GWR bandwidth, spatial cross-validation block size, and kriging search neighborhood
   all build on it. If the correlation range is very short or the test is not significant,
   distance-weighted methods have no basis.

3. **Global statistics answer "is there clustering", local statistics answer "where"; but local
   significance is systematically overstated.** Getis & Ord (1992)'s Gi / Gi* tests whether the neighborhood
   values at each location are significantly above or below the global mean, locating hot spots and cold
   spots; Anselin (1995)'s LISA (Local Indicators of Spatial Association) gives each unit a local
   statistic whose sum is proportional to the global indicator, can draw local cluster maps, and can
   identify spatial outliers. Shared boundaries: local statistics are correlated with one another and the
   number of tests is huge, so significance is easily overstated and multiple-testing correction is
   needed; results also depend on weights and scale. Implication: the number of "significant" cells on a
   hot-spot map depends on the threshold and correction method and cannot be reported as the "number" of
   hot spots.

4. **GWR is an exploratory tool for detecting spatial non-stationarity, not a causal-inference tool.**
   Brunsdon et al. (1996)'s geographically weighted regression (GWR) lets regression coefficients vary by
   location: each location is estimated separately from distance-weighted local samples, to reveal that
   "relationships between variables are spatially inconsistent" instead of assuming one set of global
   coefficients holds everywhere. Boundaries: local coefficients are correlated with each other and involve
   a large number of tests; bandwidth choice affects results; it is sensitive to collinearity and
   extrapolation and does not provide causal interpretation. Implication: a GWR map is a list of
   hypotheses about heterogeneity, to be tested back in a global or multilevel model, not written up
   directly as "different mechanisms in different places".

5. **Spatial econometric models split dependence into two kinds with completely different interpretations:
   spatial lag treats it as substantive interaction, spatial error treats it as nuisance.** LeSage & Pace
   (2009) start from the spatial weights matrix to present the specification and estimation of spatial lag
   (SAR), spatial error (SEM), and spatial Durbin (SDM) models: the former put the neighbors' outcomes into
   the regressors, the latter leave dependence in the error; coefficients in both models must be
   decomposed into direct and indirect (spillover) effects to be read, and cannot be interpreted like
   ordinary regression. In the thirty years reviewed by Anselin (2010), the core issue has always been
   handling spatial dependence and spatial heterogeneity within a regression framework, with specification
   tests and weight matrices developed around them. The identification problem: a spatially autocorrelated
   omitted variable mimics "spillover", and there is no consensus on choosing the weights matrix, so the
   spatial lag coefficient itself is not evidence of causal spillover. Strength of evidence: model
   specification is consensus; causal interpretation is contested (see below).

6. **Aggregated data have two traps: conclusions change with zoning, and group-level correlations do not
   transfer to individuals.** Openshaw (1984) pointed out that census tracts, grids, and administrative
   units are not natural units; analyses of aggregated data change with unit size (scale effect) and with
   the way units are delineated (zoning effect), so sensitivity of conclusions to aggregation must be
   tested. Fotheringham & Wong (1991) used simulations and real data to show that correlations and
   regression parameters in multivariate analysis vary widely or even change sign, while univariate summary
   statistics are relatively insensitive. Robinson (1950) found that ecological correlations (correlations
   computed from aggregated group data) are usually numerically far higher than individual-level
   correlations, because aggregation erases individual differences. Goodchild (2011) breaks scale into map
   scale, grain, extent, and resolution—it is both a property of the data and a choice in analysis; Levin
   (1992) puts it more fundamentally: there is no "correct" observation scale, and different mechanisms
   operate at different scales. Boundary: ecological correlations have group-level meaning in their own
   right; the problem is only cross-level inference.

7. **Interpolation presumes spatial autocorrelation; kriging gives a prediction with a variance, not a
   smooth map.** Cressie (1993) divides spatial data into three classes—point-referenced data over a
   continuous domain, areal / lattice data, and point patterns—modeled respectively with random fields,
   Markov random fields (CAR / SAR), and point processes; the variogram and kriging belong to the first
   class. The premise is "near things are more similar" (Tobler, 1970), which in a world shrunk by
   long-distance connectivity is a revisable big idea (Sui, 2004). Implication: first identify which class
   the data belong to, then choose the tool; report interpolation results together with their prediction
   variance. Machine-learning interpolation (RFsp) matches kriging in accuracy and makes covariates easier
   to add (Hengl et al., 2018), so kriging is a baseline that must be included in any spatial prediction
   project.

8. **Error propagates, and how much depends on the nonlinearity of the operations and the spatial
   autocorrelation of the error itself.** Heuvelink (1998) writes input uncertainty as an error model in
   the form of random fields that propagates through spatial operations and model computations to the
   output, quantified by Taylor-series approximation or Monte Carlo simulation; results are highly
   sensitive to the nonlinearity of the model computations and the spatial autocorrelation structure of
   input error. Meaning: for two datasets with the same RMSE, errors that are spatially independent versus
   highly correlated have completely different effects on slope, area statistics, and model output;
   reporting only an RMSE is as good as not reporting uncertainty. Uncertainty is itself a core GIScience
   topic (Goodchild, 1992). Boundaries: Heuvelink focuses on continuous numerical error and deterministic
   environmental models; it does not cover classification uncertainty or newer spatiotemporal error
   methods.

9. **Accuracy assessment has norms: probability sampling, a confusion matrix, area-weighted accuracy, and
   confidence intervals; a spatial CV score is not map accuracy.** Congalton (1991) established the
   practice of building an error matrix from probability-sampled reference data and reporting overall /
   producer / user accuracy, and stressed that accuracy must match the purpose of the classification;
   Olofsson et al. (2014) advanced it into good practice: stratified random sampling, area-weighted
   accuracy using each stratum's mapped area, and error-adjusted unbiased area estimates with confidence
   intervals; Stehman & Foody (2019) split assessment into sampling design, response design, and analysis,
   and require distinguishing map-level from local-level accuracy. Wadoux et al. (2021) point out that
   spatial cross-validation estimates the model's extrapolation error at unsampled locations, whose
   expectation varies with the spatial distribution of samples, and is suited only to model comparison and
   selection. Strength of evidence: the norms are consensus; the role of spatial CV is debated—see
   `spatial-machine-learning.md` for both sides.

## How to use this when giving advice

**The user asks "is there clustering, and where are the hot spots"**
- Define W first and justify it: contiguity, k nearest neighbors, distance threshold, or distance kernel;
  row-standardized or not. Changing W changes results (Moran, 1950; Geary, 1954). [Experience] Report
  results for at least two definitions of W.
- Order: global Moran's I answers whether (Moran, 1950) → a correlogram measures the correlation range
  [Experience] → Gi* or LISA locates (Getis & Ord, 1992; Anselin, 1995).
- Use permutation tests for significance [Experience]; for LISA always apply multiple-testing correction
  and report how many remain significant before and after correction (Anselin, 1995).
- State conclusions only as "where high values cluster"; causes need separate evidence.

**The user wants to run spatial regression and estimate "spillover effects"**
- Start with ordinary regression and check whether residuals are spatially autocorrelated [Experience]; if
  residuals are autocorrelated, standard errors are not trustworthy—then consider spatial models (Anselin,
  2010).
- Do not read spatial lag and spatial Durbin coefficients directly; look at direct and indirect effects
  (LeSage & Pace, 2009).
- For causally interpreted spillovers you need a source of exogenous variation; specifying W is not enough;
  compare several W matrices [Experience].
- Relationships vary by location → detect with GWR first (Brunsdon et al., 1996); report the bandwidth
  selection criterion, check local collinearity, and do not extrapolate.

**The user's data are aggregated to administrative units / grids**
- Rerun with at least two zonings and two grains, and report the range of coefficient variation (Openshaw,
  1984; Fotheringham & Wong, 1991).
- State conclusions only at the level analyzed; individual-level claims require individual-level data
  (Robinson, 1950).
- State grain, extent, and resolution (Goodchild, 2011); there is no "correct" scale, only a scale that
  matches the research question (Levin, 1992).

**The user wants to do interpolation / kriging**
- Classify the data first: point-referenced, areal, or point pattern—each class has its models (Cressie,
  1993).
- Look at the variogram before fitting: report range, anisotropy, and nugget; deliver kriging results with
  both the prediction map and the variance map (Cressie, 1993).
- Sampling has spatial bias (along roads, along valleys, only where you can sample) → interpolation turns
  sampling bias into "pattern" [Experience].
- Put RFsp in the baseline: comparable accuracy to kriging and easier to add covariates (Hengl et al.,
  2018); for validation schemes see `spatial-machine-learning.md`.

**The user wants to assess a map / classification product**
- Three questions: sampling design (probability sampling?), response design (quality of reference data),
  analysis (metrics and confidence intervals) (Stehman & Foody, 2019).
- Stratified random sampling, weighted by each stratum's mapped area; report user's and producer's
  accuracy—especially under class imbalance, do not report only overall accuracy (Olofsson et al., 2014;
  Congalton, 1991).
- Adjust areas for error: area from simply counting pixels is biased (Olofsson et al., 2014).
- Do not use a spatial CV score as accuracy (Wadoux et al., 2021); for machine-learning global products,
  question the geographic distribution of training data and the validation scheme (Meyer & Pebesma, 2022).

**The user needs to report "how uncertain the result is"**
- Use Monte Carlo or Taylor series for error propagation; the spatial correlation structure of input error
  must go into the error model (Heuvelink, 1998).
- Reporting RMSE alone is not enough; map the uncertainty and deliver it with the prediction map.

## Common misconceptions

| Common claim | How the discipline sees it | Basis |
|---|---|---|
| A significant Moran's I means diffusion / spillover exists | Autocorrelation describes pattern only; shared unobserved factors can produce the same pattern | (Moran, 1950; Anselin, 2010) |
| The number of significant points on a hot-spot map is the number of hot spots | Local statistics are correlated, the number of tests is huge, significance is overstated; depends on weights and scale | (Anselin, 1995; Getis & Ord, 1992) |
| A significant local GWR coefficient means different local causal mechanisms | GWR is an exploratory method, does not give causal interpretation, and is sensitive to collinearity and extrapolation | (Brunsdon et al., 1996) |
| Spatial lag model coefficients are marginal effects | They must be decomposed into direct and indirect (spillover) effects | (LeSage & Pace, 2009) |
| A regression run on administrative units gives the same result under a different zoning | Multivariate parameters vary widely or even change sign; run sensitivity analysis | (Openshaw, 1984; Fotheringham & Wong, 1991) |
| High-income areas have high crime rates, so rich people are more likely to commit crimes | Ecological fallacy: group-level correlations do not transfer to individuals | (Robinson, 1950) |
| A kriged surface is the true surface | Interpolation is a prediction with variance; the variance comes from the random field model | (Cressie, 1993) |
| Check a few points and a high overall accuracy is enough | Probability sampling, area weighting, user / producer accuracy, confidence intervals | (Olofsson et al., 2014; Stehman & Foody, 2019) |
| A spatial cross-validation score can serve as map accuracy | Spatial CV is for model comparison only; map accuracy relies on probability-sampled reference data | (Wadoux et al., 2021) |
| Two datasets with the same RMSE have the same downstream uncertainty | Propagation depends on the spatial correlation structure of error and the nonlinearity of operations | (Heuvelink, 1998) |

## Controversies and frontier

- **Can spatial econometrics estimate causal spillovers** (mainstream but contested): one camp reports
  direct and indirect effects following LeSage & Pace (2009); the other holds that without a source of
  exogenous variation, spillover cannot be separated from spatially autocorrelated omitted variables. The
  typical application is strategic interaction—one place's decision depends on neighbors' decisions (tax
  rates, spending, regulation)—which estimates a "reaction function" and needs an exogenous shock for
  causal interpretation. The empirical starting point is Case et al. (1993)'s estimate of interdependence
  in US state fiscal spending; Gibbons & Overman (2012) question that such spatial lag specifications lack
  credible identification strategies in most applications, that spatial weights are arbitrary, and that the
  reported indirect effects often have no policy meaning, and argue for prioritizing conventional methods
  with clear identification strategies.
- **The role of spatial CV**: Wadoux et al. (2021) oppose using it as map accuracy; Roberts et al. (2017)
  and Ploton et al. (2020) use it to expose inflated random-validation scores; the two sides answer
  different questions and should be cited side by side.
- **The standing of Kappa**: early reviews used Kappa-type indices to account for chance agreement
  (Congalton, 1991); later good practice puts the emphasis on area-weighted user / producer accuracy and
  confidence intervals (Olofsson et al., 2014). The reference list has no work specifically criticizing
  Kappa.
- **Is there a "solution" to MAUP**: no unified solution. Openshaw (1984) recommends sensitivity analysis;
  Levin (1992)'s answer is that there is no correct scale, only a scale matching the research question.
- **Inference in GWR**: Brunsdon et al. (1996) position it as an exploratory method; inference for local
  coefficients and more elaborate local models are not in the reference list—don't add them on its behalf.
- **Machine-learning global maps** (frontier): geographic bias in training data, random validation, and
  cross-region extrapolation leave reliability in doubt, and evaluation methods are still under discussion
  (Meyer & Pebesma, 2022).

## Citation boundaries

- Anselin (2010): a disciplinary-history personal retrospective; can only be cited to illustrate core
  issues, not details of specific estimators or tests.
- Anselin (1995), Getis & Ord (1992): local statistics are correlated; interpret significance with
  caution; results depend on weights and scale.
- Brunsdon et al. (1996): exploratory method; bandwidth choice, collinearity, and extrapolation are all
  pitfalls.
- Fotheringham & Wong (1991): empirical work based on specific data and scale combinations; cannot be used
  to quantify the size of MAUP bias in a given study.
- Openshaw (1984): the publication record says 1983 and it is commonly cited as 1984; about aggregated
  data, not applicable to analyses of individual-level data.
- Robinson (1950): discusses differences in the magnitude of correlation; ecological correlations have
  group-level meaning in their own right.
- LeSage & Pace (2009): textbook, mainly cross-sectional data; key points are from general knowledge, full
  text not checked.
- Cressie (1993): 1993 revised-edition textbook; does not cover subsequent developments in machine
  learning and spatiotemporal data.
- Heuvelink (1998): focuses on continuous numerical error and deterministic environmental models; does not
  cover classification uncertainty or deep-learning models.
- Congalton (1991): a 1991 review; sampling and area-estimation methods were later corrected by Olofsson
  et al.
- Olofsson et al. (2014): applies only to samples with a good sampling design; the quality of reference
  data is a prerequisite.
- Stehman & Foody (2019): review, provides no software implementation; many good practices were not
  followed in historical products.
- Wadoux et al. (2021): a position paper; cite alongside Roberts et al. (2017) and Ploton et al. (2020).
- Meyer & Pebesma (2022): commentary on global mapping, not on small-area interpolation in a single study
  region.
- Goodchild (2011), Levin (1992): do not provide a unified standard for scale choice; Levin is
  ecology-oriented and his conclusion is conceptual.
- Moran (1950), Geary (1954): describe association only, not causes; Geary's key points are from general
  knowledge, full text not checked.
