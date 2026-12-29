# Spatial machine learning: How to make spatial prediction trustworthy

Answers the question "when you use machine learning for spatial prediction, when do the scores count?" Read
this when the user is doing interpolation, mapping, species distribution, or environmental variable
prediction, and is unsure how to split data for cross-validation, whether to add coordinates to a random
forest, or when GNNs are worth using. The mechanisms of spatial statistics and the sampling details of
accuracy assessment are in `spatial-statistics-uncertainty.md`; deep learning on remote sensing imagery is
in `remote-sensing-foundation-models.md`.

## Core views

1. **Random cross-validation systematically overestimates predictive skill on spatial data, because test
   points are too close to training points.** When data have spatial, temporal, or hierarchical structure,
   random splits make training and test points too similar (Roberts et al., 2017). The starkest example: a
   random forest trained on Central African forest inventory data to predict aboveground biomass, with
   random validation showing the model explains more than half the variance, has almost zero predictive
   skill when validated at new locations (Ploton et al., 2020). Mechanism: random CV answers "interpolate
   next to a sampled point", whereas mapping needs to answer "extrapolate where there are no samples".
   Strength of evidence: methodological consensus; the size of the score drop varies by data, and the
   magnitude in that case cannot be extrapolated to other variables and regions.

2. **The validation scheme must match the model's use: interpolation, extrapolation to new regions, and
   forecasting the future are three different questions, and scores are not interchangeable.** Roberts et al.
   (2017) argue that validation should mimic actual use—spatial blocking, environmental-distance blocking,
   leave-one-site-out, temporal forward-chaining, each with its own answer. So the first step of a project is
   not choosing a model but writing one sentence: "What locations and what times is this model predicting?"
   Structured CV and random CV answer different questions, and their scores cannot be compared directly.

3. **There is no single standard for block size; it follows from the range of spatial correlation and the
   prediction target.** Roberts et al. (2017) explicitly say block size should be determined by the
   autocorrelation range and the prediction target. [Experience] Common practice: first compute a variogram
   or Moran's I to get the correlation range (Moran, 1950), and make the block edge no smaller than that;
   also report both random CV and spatial CV scores—their gap is itself a diagnostic of how much spatial
   dependence contributes to the score.

4. **Spatial CV evaluates the model, not the map; map accuracy requires independent probability sampling.**
   There is a tension here, and both sides should be given. On one side (Roberts et al., 2017; Ploton et al.,
   2020), spatial CV exposes inflated random-validation scores; on the other, Wadoux et al. (2021) point out
   that spatial CV estimates extrapolation error at unsampled locations, whose expectation varies with the
   spatial distribution of samples, so using it in place of probability sampling yields a biased, unstable
   "accuracy"; spatial CV is therefore suited only to comparing and selecting models. Reconciliation: **use
   spatial CV to select models and give an honest expectation of performance; establish final map accuracy
   using probability-sampled reference data with confidence intervals** (Olofsson et al., 2014; Stehman &
   Foody, 2019).

5. **Machine learning is reliable only where "the combination of predictors is similar to the training
   data"; mapping should report the area of applicability alongside.** Meyer & Pebesma (2021) propose the
   Area of Applicability (AOA): compute each prediction point's distance to the training data in predictor
   space (weighted by variable importance), and treat points beyond the threshold of distances among
   training points as extrapolation. Meyer & Pebesma (2022) go on to examine global ecological maps produced
   by machine learning: geographic bias in training data, optimism from random validation, and extrapolation
   across regions make their actual reliability doubtful. Boundaries: AOA cannot detect failures caused by
   "similar variables but different geographic context", and the threshold depends on feature selection and
   the importance measure.

6. **Spatial leakage is one kind of data leakage, and it has many faces in spatial data.** Kapoor &
   Narayanan (2023) systematically survey how leakage causes a reproducibility crisis: preprocessing or
   feature selection on all data before splitting, training and test sets not cleanly separated, duplicate
   samples, temporal and group leakage—after correction, reported performance generally drops sharply.
   Several forms specific to spatial data [Experience]: repeated observations at the same location split
   across both sides; highly correlated adjacent pixels split randomly; using layers containing the target
   as features (e.g., soil-derived land cover to predict soil properties); random splits of spatiotemporal
   data enabling "using the future to predict the past". Boundaries: the survey is based mainly on reported
   cases, so it cannot be used to estimate the proportion of leakage in the literature.

7. **Random forests do not "learn" space automatically; they exploit spatial structure only when spatial
   information enters the features, and they hardly extrapolate.** Breiman (2001)'s random forest is
   designed for i.i.d. data and does not account for spatial dependence, spatial extrapolation, or spatial
   cross-validation. Hengl et al. (2018)'s RFsp uses buffer distances to observed points as explanatory
   variables, letting the random forest explicitly absorb proximity effects, with cross-validation accuracy
   comparable to kriging and easier addition of covariates; but buffer distances fail outside the training
   region. Another general rule [Experience]: tree predictions are combinations of the response values of
   training samples, so predictions cannot go outside the range of the training set—high temperatures or
   concentrations the training data never saw cannot be predicted by tree models.

8. **Maxent estimates relative suitability, not probability of occurrence.** Phillips et al. (2006)'s
   maximum entropy model uses only presence points and environmental variables, can handle complex responses
   and variable interactions, but is sensitive to sampling bias, regularization settings, and background
   point choice, and needs independent evaluation data. An earlier lesson from ecology: Maxent's default
   settings overfit easily—evaluating well inside the training region but clearly worse in new regions or
   periods; lower model complexity and evaluate on independent data rather than relying on training-region
   AUC (Radosavljevic & Anderson, 2014).

9. **Graph neural networks suit problems where "the relations themselves are the data", not problems of
   "merely adjacent coordinates".** Kipf & Welling (2016)'s graph convolution propagates node features layer
   by layer along a normalized adjacency matrix and contains no geographic concepts in itself—spatial
   relations must be introduced by the user constructing a graph, and the original model is transductive,
   relying on a fixed graph and node set. So first ask where the graph comes from: with real graphs such as
   road networks, power grids, or rivers, GNNs have an advantage; with only point coordinates, building a
   graph by k-nearest neighbors or a distance threshold discretizes continuous spatial dependence, and the
   graph-construction assumptions will dominate the result [Experience]. Classic traffic prediction models
   all require a predefined road network graph (Li et al., 2017; Yu et al., 2018); data splits and
   preprocessing differ across papers, so performance numbers are not directly comparable (Jin et al., 2024).

## How to use this when giving advice

**Running a spatial prediction project (from design to evaluation)**
- Write the use sentence: predicting values between existing sites, extrapolating to new regions, or
  forecasting the future—this determines the validation scheme (Roberts et al., 2017).
- Measure spatial structure: Moran's I or a variogram → correlation range → block size (Moran, 1950).
  [Experience] Make the block edge no smaller than the correlation range.
- Include a spatial method in the baselines (kriging or RFsp); if machine learning does not beat it, there is
  no contribution [Experience] (Hengl et al., 2018).
- Split first, preprocess after: standardization, feature selection, and hyperparameter tuning happen only
  inside training folds (Kapoor & Narayanan, 2023).
- Report three things: random CV and spatial CV scores; the proportion outside the AOA (Meyer & Pebesma,
  2021); and the spatial autocorrelation of cross-validated residuals—if residuals remain significantly
  autocorrelated, predictions may be biased (Hengl et al., 2018).
- Assess final map accuracy separately: independent probability sampling with confidence intervals
  (Olofsson et al., 2014; Stehman & Foody, 2019).

**Spatial feature engineering**
- Buffer distances encode spatial proximity as features, but fail when extrapolating outside the training
  region (Hengl et al., 2018); bare coordinates likewise only absorb trends and are unreliable for
  extrapolation [Experience]. For extrapolation, prefer environmental covariates with physical meaning.
- Represent location with multi-scale positional encoding rather than a single-scale grid or bare coordinates
  (Mai et al., 2020; Mai et al., 2022).
- Neighborhood statistics (window means, distance to a class of features) are a general way to encode spatial
  dependence as features [Experience]; window size is a scale choice—state it and run a sensitivity analysis.

**Choosing tree models (random forest, BRT) or Maxent**
- Random forests are stable and provide variable importance, but importance is not a causal effect (Breiman,
  2001); BRT uses cross-validation to set the number of trees, learning rate, and tree depth, with
  interpretation tools such as partial dependence plots (Elith et al., 2008); it likewise does not extrapolate
  spatially, and the judgments above about extrapolation and importance still apply [Experience].
- Presence-only data with no absence records → Maxent is the standard tool, and output is read as relative
  suitability; if sampling is biased, correct for bias first (Phillips et al., 2006).
- Tree models cannot predict values outside the training range; for extreme events, change the model or state
  the extrapolation assumption explicitly [Experience].

**Evaluating someone else's (or your own) model scores**
- When you see a high R² or high AUC, first ask: random split or spatial split? (Roberts et al., 2017;
  Ploton et al., 2020)
- Check whether preprocessing and tuning happen after the split (Kapoor & Narayanan, 2023).
- Check the spatial distribution of training samples: if samples cluster in a few regions, the map outside
  the AOA is extrapolation (Meyer & Pebesma, 2021).
- Check whether a spatial CV score is being treated as map accuracy (Wadoux et al., 2021).

**When to use GNNs**
- There is a real graph structure (road networks, power grids, flow networks) and the task is node- or
  edge-level prediction → worth trying (Kipf & Welling, 2016; Li et al., 2017).
- Only coordinates → use RFsp or positional encoding as the baseline first; if a GNN does not beat them, it
  is unnecessary [Experience].
- Before comparing performance across papers, check whether data splits and preprocessing are consistent
  (Jin et al., 2024).

## Common misconceptions

| Common claim | Disciplinary view | Basis |
|---|---|---|
| A high cross-validation score means the model can go onto a map | Random CV measures "interpolating next to samples"; spatial CV and the AOA tell you where the map is trustworthy | (Roberts et al., 2017; Ploton et al., 2020; Meyer & Pebesma, 2021) |
| Spatial CV is too pessimistic; skip it | It is not pessimistic—it answers a different question; the two scores are not comparable and both must be reported | (Roberts et al., 2017) |
| A spatial CV score is map accuracy | Map accuracy is estimated from probability-sampled reference data; spatial CV is only for model comparison | (Wadoux et al., 2021; Stehman & Foody, 2019) |
| Random forests are robust on spatial data and need no special handling | They are designed for i.i.d. data; without spatial features they do not use spatial structure | (Breiman, 2001; Hengl et al., 2018) |
| Adding coordinates to the features counts as handling space | Coordinates only absorb trends and extrapolate unreliably outside the training region; buffer distance variables likewise fail outside it [Experience] | (Hengl et al., 2018) |
| Maxent outputs probability of occurrence | It is relative suitability, not probability or abundance | (Phillips et al., 2006) |
| High variable importance means it is a driver | Importance is not a causal effect | (Breiman, 2001) |
| Standardize and select features first, then split the data | That is leakage; after correction, performance generally drops | (Kapoor & Narayanan, 2023) |
| The model works globally because CV accuracy is high | Geographic bias in training data and cross-region extrapolation make the reliability of global maps doubtful | (Meyer & Pebesma, 2022) |
| GNNs beat random forests because they "consider space" | The graph is constructed by the user; without a real graph structure the advantage is not clear [Experience] | (Kipf & Welling, 2016) |

## Controversies and frontier

- **The role of spatial CV** (mainstream but in tension): Roberts et al. (2017) and Ploton et al. (2020) use
  it as a tool to expose inflated scores, while Wadoux et al. (2021) object to treating it as map accuracy.
  The two sides answer different questions and should be cited together; citing Wadoux et al. alone to
  dismiss spatial CV is a misuse.
- **Blocking schemes**: blocks, buffer distances, leave-one-region-out, and environmental stratification each
  fit different situations; there is no single standard—it depends on the autocorrelation range and
  prediction target (Roberts et al., 2017).
- **Reliability of global machine-learning maps** (frontier): Meyer & Pebesma (2022) call for public
  reference data and add evaluation from a geostatistical and spatial-extrapolation perspective; whether
  such maps can be trusted at local scales remains open.
- **Using LLMs for geographic prediction** (frontier, preliminary): GeoLLM writes auxiliary geographic
  information such as nearby points of interest into the prompt and extracts features from the LLM,
  predicting population density, economic livelihoods, and other indicators (Manvi et al., 2023); but the
  model may remember statistics from training data, the evaluation is not independent, and outputs cannot be
  treated as independent measurements.

## Citation boundaries

- Ploton et al. (2020): a single case (Central African forest biomass); the size of the performance drop
  cannot be extrapolated to other variables and regions.
- Wadoux et al. (2021): a position paper; cite it alongside Roberts et al. (2017), Ploton et al. (2020), and
  Meyer & Pebesma (2021).
- Roberts et al. (2017): there is no single standard for block size; structured CV and random CV scores
  cannot be compared directly.
- Breiman (2001): designed for i.i.d. data; variable importance is not a causal effect.
- Hengl et al. (2018): a comparison on example datasets; buffer distance variables fail outside the training
  region.
- Meyer & Pebesma (2021): the AOA threshold is defined in predictor space and depends on feature selection
  and the importance measure. Meyer & Pebesma (2022): a commentary on global mapping, not on small-area
  interpolation in a single study region; key points are from the abstract and general knowledge, full text
  not checked.
- Phillips et al. (2006): estimates relative suitability; sensitive to sampling bias, regularization, and
  background points.
- Kapoor & Narayanan (2023): a metascience survey based mainly on reported cases; it cannot estimate the
  proportion of leakage in the literature.
- Kipf & Welling (2016): registered by arXiv version with the year 2016; the original model is transductive
  and contains no geographic concepts.
- Jin et al. (2024): performance numbers cited in the review are not directly comparable because splits and
  preprocessing differ.
- Mai et al. (2020): the multi-scale advantage has been verified on only two downstream tasks.
