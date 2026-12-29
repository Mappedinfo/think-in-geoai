# Applications and practice: How to run a GIS / GeoAI project that holds up—location, multi-criteria, remote sensing mapping, and engineering common sense

Answers the question "how does a GIS / GeoAI project stand up from method choice to delivery?" Read this
when the user asks about facility location, suitability assessment, Google Earth Engine, population grids,
poverty and socioeconomic mapping, street-view analysis, disaster mapping, or engineering common sense
such as CRS, resolution, and ground truth. Spatial validation and area of applicability are in
`spatial-machine-learning.md`; accuracy assessment and error propagation are in
`spatial-statistics-uncertainty.md`; the concept of accessibility is in `mobility-trajectory.md`.

## Core views

1. **For location problems, set the objective before the model: median, center, and coverage are three
   different objectives, and there is no "optimal location" apart from the objective function.** Owen &
   Daskin (1998)'s review groups facility location models by objective into median (minimize total / average
   distance), center (minimize maximum distance), and covering problems, then classifies them by capacity,
   dynamic / stochastic / competitive settings, and discusses the gap between exact algorithms, heuristics,
   and practical problems. Hakimi (1964) proved that the optimal solutions of the median and center problems
   always lie on network nodes, turning continuous location into a discrete combinatorial problem.
   Implication: state the objective function and constraints clearly (where demand is, how distance is
   measured, whether there is capacity), and "optimal" becomes meaningful. Strength of evidence:
   operations-research consensus (within the model's assumptions).

2. **When resources cannot cover everyone, use maximal covering, not set covering; the coverage radius is a
   policy choice, not a technical parameter.** Toregas et al. (1971) formulated emergency facility location
   as a set covering problem with equal costs: every demand point must be covered by a facility within a
   specified time / distance, and the objective is the minimum number of facilities; they solved it by
   linear programming, handled fractional solutions with cutting constraints, and showed that operations
   research can directly support public facility planning. Church & ReVelle (1974)'s maximal covering
   location problem (MCLP) changes the objective: given the number of facilities (budget), choose locations
   that maximize the demand covered within a specified distance—when resources are insufficient this is
   more realistic than set covering, and it became a standard tool for health care, emergency, and public
   service location. Boundaries: demand is concentrated at points, service distance is fixed, and there is
   no capacity; MCLP counts only "covered" and ignores differences in service quality within coverage; the
   coverage standard is a policy choice the model does not make for you.

3. **Multi-criteria decision making hides value judgments in weights and combination rules; there is no
   "correct" suitability map, only a map for a given set of weights.** Malczewski (2006) reviews the
   combination of GIS and multi-criteria decision analysis (MCDA): raster / vector layers are turned into
   criteria, standardized, weighted (e.g., by the analytic hierarchy process), and combined into
   suitability maps by combination rules (weighted linear combination, ordered weighted averaging,
   outranking relations), widely used in land suitability, site selection, and planning; method choice and
   weight setting involve subjectivity—there are no "correct" weights and rules, so sensitivity analysis is
   mandatory. Implication: the report should state where the weights come from (experts, participatory
   process, literature), what the combination rule is, and how the map changes when weights change—treating
   a suitability map as an objective conclusion is misuse.

4. **Population grids and poverty mapping produce estimates with uncertainty, not counts; the value of
   satellites plus machine learning is to supplement scarce ground data, not to replace it.** Stevens et al.
   (2015) used a random forest to disaggregate census-unit totals to roughly a 100 m grid: census units
   serve as training samples, covariates such as night lights, land cover, and buildings estimate pixel
   relative weights, which are then distributed subject to the census totals; held-out validation
   outperformed area weighting and urban growth models, and this is the basis of the WorldPop global
   population grid. Jean et al. (2016) used daytime high-resolution imagery plus a small amount of survey
   data to predict consumption and assets: night lights served as intermediate labels to train a
   convolutional neural network, which was then regressed on survey data and transferred across countries,
   explaining far more than night lights alone in five African countries. Burke et al. (2021) review:
   satellite indicators are low-cost, reproducible, and globally available, but measurement error, scarce
   labels, cross-region generalization, and fairness remain challenges, and many applications are still in
   the research stage. Boundaries: Jean et al. predict consumption / wealth indicators for the survey year,
   not GDP, and not causally.

5. **Street-view analysis turns the "physical environment" into computable proxies, but it measures
   appearance and association, not causation, and cannot be pushed down to individuals.** Gebru et al.
   (2017) used deep learning to detect cars (model, year, make) in 50 million Google Street View images,
   then inferred neighborhood socioeconomic attributes (income, race, education, voting patterns) from the
   association between car distribution and resident characteristics: for example, a city with more sedans
   than pickup trucks votes Democratic in the next election with about 88% probability. Boundaries:
   association patterns from US cities, not necessarily valid in other countries and periods; it is an
   ecological correlation and cannot be pushed down to individuals. Naik et al. (2017) used computer vision
   to score street-view appearance quality and quantified change over time in neighborhood physical
   environment across five US cities: education level and population density predict improvement,
   neighborhoods with better initial appearance improve more (tipping-point theory), and neighborhoods near
   downtown and pleasant neighborhoods improve more (invasion theory). Boundaries: US cities, a specific
   time window; appearance scores are not the same as real investment and living quality.

6. **Planetary-scale analysis is now feasible, at the cost of reproducibility and platform dependence
   becoming new engineering problems.** Google Earth Engine, introduced by Gorelick et al. (2017),
   combines petabytes of public satellite imagery and geospatial datasets with Google's parallel computing
   capacity; through JavaScript / Python interfaces one can do global-scale spatiotemporal analysis (forest
   change, surface water dynamics, crop classification) in a browser, greatly lowering the barrier to
   planetary-scale analysis. Boundaries: a platform paper that does not cover specific model methods; it
   depends on a commercial cloud platform and data licensing, so long-term reproducibility needs attention.
   Practice: record image collections, data versions, scripts, run dates, and parameters as part of the
   result; APIs and data catalogs change, and global products without rerunnable scripts are hard to
   reproduce.

7. **Engineering common sense decides whether results can be trusted: CRS, resolution, and ground truth
   each rewrite the conclusion.** Coordinate systems: compute area, distance, and buffers in equal-area /
   equidistant projections or on the ellipsoid; measuring area in Web Mercator is systematically distorted
   [Experience]; before overlaying across sources, align datums and record EPSG codes [Experience].
   Resolution and scale: the observation scale determines the pattern you see, and there is no single
   "correct" scale (Levin, 1992); the multiple meanings of scale (map scale, grain, extent, resolution)
   should all be stated (Goodchild, 2011); conclusions change with zoning or grain (Openshaw, 1984;
   Fotheringham & Wong, 1991), and group-level correlations cannot be pushed down to individuals (Robinson,
   1950). Ground truth: reference data must be probability-sampled, spatiotemporally consistent, and
   consistent in class definitions; accuracy should be area-weighted with confidence intervals (Olofsson
   et al., 2014; Stehman & Foody, 2019; Congalton, 1991); input error propagates to output through spatial
   operations (Heuvelink, 1998).

8. **Disaster mapping is a trade-off between timeliness and verifiability: during an emergency, use
   off-the-shelf models and open imagery to produce maps quickly, but afterward you must add
   probability-sampled accuracy assessment; a quick product without an error estimate is only a reference
   map.** The disaster window is short and field reference data are hard to obtain, so rapid mapping relies
   on open imagery and off-the-shelf segmentation models on cloud platforms (Gorelick et al., 2017;
   Jakubik et al., 2023); scenarios with high decision risk are precisely those that demand rigorous
   accuracy assessment (Rolf et al., 2024; Stehman & Foody, 2019). Implication: a rapid product should
   report timeliness (which day's imagery it used), the model and training region, and known failure cases;
   post-disaster assessment redoes the confusion matrix by probability sampling (Olofsson et al., 2014)
   [Experience].

9. **Before a product ships, run it through the rules of spatial prediction: spatial validation, area of
   applicability, and leakage checks—none can be skipped.** Random cross-validation is inflated by spatial
   autocorrelation (Roberts et al., 2017; Ploton et al., 2020); report the area where the model is reliably
   applicable (Meyer & Pebesma, 2021), and for global products question the geographic distribution of
   training data and the validation scheme (Meyer & Pebesma, 2022); split before preprocessing to prevent
   leakage (Kapoor & Narayanan, 2023); estimate map accuracy from probability-sampled reference data, and
   do not use a spatial cross-validation score as map accuracy (Wadoux et al., 2021).

## How to use this when giving advice

**The user wants to do facility location**
- Write the objective sentence first: minimize total distance (median), minimize maximum distance
  (center), or cover as much demand as possible within a threshold (coverage) (Owen & Daskin, 1998).
- Every demand point must be covered, minimum number of facilities → set covering (Toregas et al., 1971);
  limited budget, cover as much as possible → MCLP (Church & ReVelle, 1974).
- Run sensitivity on the coverage threshold (time / distance), and draw a "number of facilities vs.
  coverage rate" curve for decision makers to choose [Experience]; the standard is set by decision makers
  (Toregas et al., 1971).
- Use network distance / travel time, not Euclidean distance; if travel time is uncertain, do scenario
  analysis [Experience]; verify candidate sites' availability first.
- Demand-surface data carry aggregation error (Openshaw, 1984); before using mobile phone data to infer
  demand, discuss privacy first (de Montjoye et al., 2013).

**The user wants to do suitability assessment / multi-criteria site selection**
- Four steps: criteria → standardization → weights → combination rule (Malczewski, 2006); state clearly
  where weights come from (experts, AHP, participatory process).
- Different combination rules treat "whether a bad criterion can be compensated by a good one" differently
  (Malczewski, 2006); run weight sensitivity analysis and propagate the error of each criterion layer into
  the evaluation result (Heuvelink, 1998).
- Deliver "how the map changes if the weights change" and "which cells are most sensitive to the weights"
  alongside [Experience]; treat the result as a list of hypotheses to test, not a verdict.

**The user wants to use satellite imagery for population / poverty / SDG indicators**
- Census totals available → constrained allocation: a random forest estimates pixel weights, then
  constrains them to census totals (Stevens et al., 2015).
- A small amount of survey data available → transfer: night lights as intermediate labels to pretrain CNN
  features, then regress on survey data (Jean et al., 2016).
- Write the output as an estimate and report uncertainty (held-out validation, confidence intervals), not
  as a count (Stevens et al., 2015; Olofsson et al., 2014).
- Across countries / regions, revalidate: associations do not transfer automatically (Burke et al., 2021;
  Jean et al., 2016); low cost and global coverage are the selling points, while measurement error, scarce
  labels, generalization, and fairness are the costs (Burke et al., 2021).

**The user wants to do street-view analysis**
- Check coverage and timing first: city coverage of street-view imagery, capture year, and face /
  license-plate blurring vary by region [Experience].
- Start from an ImageNet-pretrained backbone (Deng et al., 2009); report cross-city generalization, treat
  outputs as proxies, and attach validity evidence: car distributions inferring neighborhood attributes
  (Gebru et al., 2017) and appearance scores inferring neighborhood change (Naik et al., 2017) have been
  validated only in US cities.
- Do not push from the neighborhood level down to individuals (ecological correlation) (Gebru et al.,
  2017); mind the privacy of people and cars in street view (Keßler & McKenzie, 2018).

**The user wants to do global analysis with GEE / cloud platforms**
- GEE suits planetary-scale spatiotemporal analysis (Gorelick et al., 2017); estimate compute and export
  strategy first [Experience]; pin the image collection and data version, and save scripts and run dates
  (Gorelick et al., 2017).
- Assess the accuracy of classification products separately: probability sampling, area weighting,
  confidence intervals (Olofsson et al., 2014; Stehman & Foody, 2019); do not use a random
  cross-validation score as map accuracy (Wadoux et al., 2021).
- Disaster emergency maps: record image date and timeliness, and annotate accuracy and known failure cases
  (Stehman & Foody, 2019; Rolf et al., 2024).

**The user asks about engineering common sense such as CRS, resolution, ground truth**
- CRS: first confirm geographic vs. projected coordinates; compute area / distance / buffers in an
  equal-area or equidistant projection, or directly on the ellipsoid; record the EPSG code and datum
  [Experience].
- Resolution: resampling adds no information; use nearest neighbor for categorical maps and bilinear /
  cubic convolution for continuous fields; handle mixed pixels and spatial autocorrelation in accuracy
  assessment (Stehman & Foody, 2019); match grain to the process scale of the phenomenon (Levin, 1992;
  Goodchild, 2011).
- Ground truth: reference data must be probability-sampled, spatiotemporally consistent, consistent in
  class definitions, and independent of the mapping data (Olofsson et al., 2014; Stehman & Foody, 2019);
  early norms for the error matrix (Congalton, 1991).
- Definitional alignment: administrative boundaries, statistical years, and classification systems often
  fail to line up; align them item by item before delivery and state the data year [Experience].

## Common misconceptions

| Common claim | How the discipline sees it | Basis |
|---|---|---|
| Location is finding one "optimal center point" | Median, center, and coverage are three objectives; the optimum changes with the objective | (Hakimi, 1964; Owen & Daskin, 1998) |
| The coverage radius is a computed technical parameter | The coverage standard is a policy choice; the model does not set it for you | (Toregas et al., 1971; Church & ReVelle, 1974) |
| One covering model is enough | Set covering (cover all, minimize facilities) and MCLP (given budget, maximize coverage) answer different questions | (Toregas et al., 1971; Church & ReVelle, 1974) |
| A suitability map is an objective conclusion | Weights and combination rules are subjective choices; there is no single correct map | (Malczewski, 2006) |
| A population grid is a population count | It is an estimate with uncertainty, limited by census quality and covariate resolution | (Stevens et al., 2015) |
| Satellite imagery predicts GDP | It predicts household consumption / wealth indicators for the survey year; not GDP, and not causal | (Jean et al., 2016) |
| What street-view AI reads out is neighborhood quality | It is a proxy for appearance and association; ecological correlations do not push down to individuals | (Gebru et al., 2017; Naik et al., 2017) |
| Global products computed on cloud platforms can be used directly | They depend on data versions and the platform; accuracy needs separate probability-sampled assessment | (Gorelick et al., 2017; Olofsson et al., 2014) |
| Higher resolution is better | Observation scale determines what you see; conclusions change with grain | (Levin, 1992; Openshaw, 1984) |
| Ground truth is "the truth" | Reference data have sampling error and spatiotemporal inconsistency; assessment has norms | (Olofsson et al., 2014; Stehman & Foody, 2019) |
| Changing the projection just changes the basemap | Area / distance are distorted in Web Mercator; statistics should be computed in a suitable projection | [Experience] |
| Global models can be moved straight to local use | Cross-region generalization must be revalidated; associations do not transfer | (Burke et al., 2021; Jean et al., 2016) |

## Controversies and frontier

- **Realism of location models**: classic models assume deterministic demand and routes, fixed service
  distance, and no capacity (Hakimi, 1964; Toregas et al., 1971; Church & ReVelle, 1974); stochastic
  demand, competition, capacity, and dynamic location are classified in Owen & Daskin (1998)'s review, but
  big-data / machine-learning location after 1998 is not in the reference list. State the model assumptions
  before claiming "optimal".
- **Weight subjectivity in MCDA**: there are no "correct" weights (Malczewski, 2006). Structured methods
  (AHP and others) make weights traceable, and participatory processes let stakeholders set them—the
  reference list gives only reviews and no verdict; the shared bottom line is sensitivity analysis.
- **Satellites + ML for poverty reduction and SDG indicators** (frontier): the prospects are clear (low
  cost, reproducible, global coverage), but Burke et al. (2021) say plainly that many applications are
  still in the research stage and some distance from policy use; measurement error, scarce labels,
  cross-region generalization, and fairness remain unresolved.
- **Socioeconomic attributes inferred from street view**: whether associations found in US cities transfer
  to other countries and periods, the reference list has no answer (Gebru et al., 2017; Naik et al.,
  2017); treating appearance scores as "neighborhood quality" stacks value judgments on measurement error.
- **Disaster mapping**: the tension between rapid mapping and rigorous accuracy assessment (Rolf et al.,
  2024; Stehman & Foody, 2019); foundation models show preliminary results on tasks such as flood and
  burned-area segmentation (Jakubik et al., 2023), but evidence on reliability in emergency settings is
  still preliminary.
- **Cloud platforms and reproducibility**: GEE lowers the barrier (Gorelick et al., 2017) but also brings
  platform dependence and data licensing issues; this is more an engineering and institutional problem,
  and the literature can only flag the risk, not settle it.

## Citation boundaries

- Hakimi (1964): deterministic demand and routes, known network; no capacity or stochastic demand. Key
  points are from general knowledge, full text not checked.
- Toregas et al. (1971), Church & ReVelle (1974): coverage radius / service distance fixed, demand points
  and candidate sites known, travel time deterministic; no capacity, queues, or stochastic demand; counts
  only "covered" and ignores service quality differences; the coverage standard itself is a policy choice.
- Owen & Daskin (1998): a 1998 review; does not cover later ML / big-data location. Key points are from
  general knowledge, full text not checked.
- Malczewski (2006): a review; no "correct" weights or decision rules, so results must undergo sensitivity
  analysis.
- Stevens et al. (2015): the output is an estimate with uncertainty and cannot be treated as a count;
  accuracy is limited by census data and covariate resolution.
- Jean et al. (2016): predicts consumption / wealth indicators for the survey year, not GDP; limited by
  survey samples and imagery resolution; not causal.
- Burke et al. (2021): review / outlook; many applications are still in the research stage and some
  distance from policy use.
- Gebru et al. (2017): reflects association patterns in US cities; ecological correlation, cannot be pushed
  down to individuals.
- Naik et al. (2017): based on five US cities and a specific time window; appearance scores do not fully
  match real investment and living quality.
- Deng et al. (2009): a database paper; the content is everyday photos, not remote sensing imagery, and its
  class distribution and geographic bias do not apply to remote sensing.
- Gorelick et al. (2017): a platform paper that does not cover specific model methods; depends on a
  commercial cloud platform and data licensing, so long-term reproducibility needs attention.
- For other cross-file citations, see the respective topic files: spatial validation (Roberts et al., 2017;
  Meyer & Pebesma, 2021, 2022); accuracy assessment (Olofsson et al., 2014; Stehman & Foody, 2019); scale
  and MAUP (Openshaw, 1984; Fotheringham & Wong, 1991); error propagation (Heuvelink, 1998).
