# Research paradigms and disciplinary map: Paradigms, frameworks, workflows, data, methods, and metrics in GIScience and GeoAI

Answers the question "what research traditions GIScience and GeoAI have, what stages a spatial study goes
through from question to product, and what the default practices and pitfalls are at each stage." Mechanisms
and judgments for each topic are in the corresponding files; more detailed exposition, cases, and reading
paths are in the research-map-geoai note of GIStudioNote.

## Core views

1. **GIScience has two main threads, spatial dependence and spatial heterogeneity: near things are more
   similar, but relationships vary by location.** "Everything is related to everything else, but near things
   are more related than distant things" is Tobler (1970)'s empirical first law; Miller (2004) reads it as a
   working principle of spatial dependence, and Sui (2004) reminds us that in a world of remote connectivity
   it is a revisable grand idea; Anselin (2010)'s review of spatial econometrics is always dealing with these
   two things, spatial dependence and heterogeneity. What this overturns is the common sense of
   "independent and identically distributed": neighboring records are not independent, and standard errors,
   cross-validation scores, and variable importance all become distorted (strength of evidence: consensus).

2. **Field and object are two geographic ontologies that cannot be reduced to each other; fix the ontology
   first, then choose raster or vector.** Continuously varying phenomena (elevation, temperature, pollution)
   are fields; discrete, bounded phenomena (buildings, roads, administrative units) are objects, and human
   cognition favors objects (Couclelis, 1992); Goodchild (1992) puts representation on the list of core
   GIScience issues, and Kuhn (2012) organizes spatial thinking with a shared vocabulary of location,
   neighborhood, field, object, network, event, scale, granularity, and accuracy. Cutting a continuous
   phenomenon into patches and then classifying them carries boundary uncertainty into the results.

3. **Scale and zoning are choices of the analyst, not properties of the data; there is no single correct
   scale.** Change the zoning or granularity and correlations and regression results shift substantially or
   even flip sign (Openshaw, 1984; Fotheringham & Wong, 1991), and group-level correlations cannot be
   extended to individuals (Robinson, 1950); Levin (1992) puts it more fundamentally: different mechanisms operate
   at different scales, and Goodchild (2011) decomposes scale into proportion, granularity, extent, and
   resolution. Practical implication: any spatial conclusion must state its scale and zoning scheme and run at
   least one sensitivity analysis.

4. **Geographic data are inherently uncertain, and errors propagate through spatial operations and models into
   conclusions; a map without an error estimate is just a picture.** Input error can be written as an error
   model in the form of a random field, and how much propagates depends on the nonlinearity of the operation
   and on the spatial autocorrelation structure of the error itself (Heuvelink, 1998); classification and area
   estimation have norms: probability sampling, a confusion matrix, area-weighted accuracy and confidence
   intervals (Olofsson et al., 2014; Stehman & Foody, 2019). An expert looking at a map first asks "where is it
   untrustworthy", not "how high is its resolution".

5. **The first principle of spatial validation is to make the validation scheme match the model's use; random
   cross-validation systematically overestimates.** Spatial, temporal, and hierarchical structure make
   randomly split training and test points too similar (Roberts et al., 2017); random validation of forest
   biomass appears to explain more than half the variance, yet has almost no predictive power at new
   locations (Ploton et al., 2020). The fix is a whole set of actions: spatial blocking by use, leaving out
   sites, temporal forward prediction, or leaving out sensors, and marking the regions where the model is
   reliably applicable (Meyer & Pebesma, 2021; Meyer & Pebesma, 2022), guarding against leakage (Kapoor &
   Narayanan, 2023); and remember that spatial CV is only for model comparison, while map accuracy relies on
   independent probability sampling (Wadoux et al., 2021).

6. **Satellite data and socially sensed data are both biased observations and cannot be treated as natural
   images or census ground truth.** Satellite data are multispectral, multi-temporal, and multi-sensor; labels
   are expensive and biased in distribution; copying models, benchmarks, and evaluation designed for natural
   images will fail (Rolf et al., 2024; Zhu et al., 2017); Earth science data also have spatiotemporal
   structure, scale, and heterogeneity, posing specific challenges for machine learning (Karpatne et al.,
   2019). Volunteered data bring local knowledge, currency, and coverage, along with uneven quality and
   coverage (Goodchild, 2007; Haklay, 2010); trajectories and mobile phone signaling carry sampling bias
   (Song et al., 2010; Barbosa et al., 2018).

7. **Geographic data are personal data, and maps are not neutral tools; ethics, privacy, and bias belong in the
   workflow, not the appendix.** Trajectories are highly unique: four spatiotemporal points uniquely
   characterize 95% of individuals, and simple coarsening or hashing does not stop re-identification
   (de Montjoye et al., 2013); combinations of demographic attributes can also re-identify (Rocher et al.,
   2019), requiring frameworks such as differential privacy (Dwork & Roth, 2014) and geo-indistinguishability
   (Andrés et al., 2013). Maps and GIS reflect and produce power relations (Pickles, 1995; Crampton & Krygier,
   2006), and geographic privacy should be a core GIScience issue (Keßler & McKenzie, 2018).

## Disciplinary map at a glance

| Dimension | At a glance |
|---|---|
| Dominant paradigm | Spatially explicit (dependence, heterogeneity, scale) + dual data/knowledge-driven; GIScience tradition and GeoAI in parallel (Janowicz et al., 2020; Li, 2020; Karpatne et al., 2019; Reichstein et al., 2019) |
| Research frameworks | Tobler's first law / dependence and heterogeneity · MAUP / scale · error propagation and uncertainty · spatial CV and area of applicability · multi-scale location representation · remote sensing accuracy assessment (sampling—response—analysis) |
| Typical workflow | Geographic question and use sentence → data sources and permissions → common CRS / registration / cleaning → features and labels → model (statistics/ML/DL/GNN/LLM) → spatial validation / area of applicability → uncertainty / ethics → products |
| Common data | Remote sensing imagery, DEM, land cover/use, OSM/VGI, POI, trajectories / mobile phone signaling, street view, census/statistics, sensors, administrative boundaries and road networks |
| Common methods | Spatial autocorrelation / hotspots, GWR, geostatistics / kriging, spatial econometrics, spatial machine learning, remote sensing deep learning, GNN / STGNN, GeoLLM / agent, ABM / CA, trajectory mining, site selection / MCDA |
| Data processing | Reprojection / common CRS, resampling / alignment, masking / cloud removal / temporal compositing, spatial join, spatial sampling and splitting, label noise, MAUP sensitivity, VGI cleaning, privacy processing |
| Evaluation metrics | Classification OA / F1 / IoU / user's and producer's accuracy / area-weighted + CI, regression RMSE / MAE / R², residual spatial autocorrelation, probability calibration, out-of-domain transferability, computational efficiency, privacy / fairness |

## Paradigms and traditions

| Paradigm / tradition | Core assumption | Typical questions | Representative citations | Limitations |
|---|---|---|---|---|
| GIScience / spatial analysis | The essence of geographic information is representation, acquisition, processing, display, and uncertainty; spatial relations, field/object, scale, and cognition are core issues (Goodchild, 1992; Kuhn, 2012) | Spatial data models, topology and spatial queries, map algebra, accessibility, spatial thinking | (Tobler, 1970; Egenhofer & Franzosa, 1991; Miller, 2004; Goodchild, 2004) | Much conceptual and normative material, little predictive and causal evidence; Goodchild (2004) criticizes GIS for stopping at describing form |
| Remote sensing / photogrammetry | Electromagnetic observations can invert surface properties and change; image processing, classification, and segmentation can produce maps | Land cover classification, semantic segmentation, change detection, crop/disaster mapping, accuracy assessment | (Zhu et al., 2017; Rolf et al., 2024; Ronneberger et al., 2015; Cong et al., 2022; Olofsson et al., 2014) | Scarce labels, multi-sensor/multi-scale, domain shift, mixed pixels; model metrics are not map accuracy |
| Spatial statistics and spatial econometrics | Spatial dependence and heterogeneity can be modeled explicitly with random fields, spatial weight matrices, and regression models (Cressie, 1993; Anselin, 2010) | Spatial autocorrelation and hotspots, GWR, spatial lag/error/Durbin models, interpolation and kriging | (Moran, 1950; Anselin, 1995; Brunsdon et al., 1996; LeSage & Pace, 2009) | Results depend on weights, bandwidth, and scale; GWR is exploratory; causal identification with spatial lags is contested (Gibbons & Overman, 2012) |
| Spatial machine learning / GeoAI | Data-driven models can learn complex nonlinearity, but must be spatially explicit: handling dependence, heterogeneity, and scale (Janowicz et al., 2020; Li, 2020) | Spatial prediction and mapping, land cover, population/poverty mapping, traffic forecasting | (Breiman, 2001; Hengl et al., 2018; Roberts et al., 2017; Meyer & Pebesma, 2021) | Random CV overestimates, extrapolation fails, leakage and black boxes; needs AOA and independent accuracy assessment; combining with process knowledge is still exploratory (Reichstein et al., 2019) |
| Geospatial foundation models / GeoLLM | Large-scale self-supervised/pretraining can transfer to downstream geographic tasks; LLMs can extract geographic knowledge and support text interaction | Remote sensing classification/segmentation, few-shot transfer, geographic question answering, place names and location descriptions | (Mai et al., 2024; Cong et al., 2022; Jakubik et al., 2023; Lacoste et al., 2023; Manvi et al., 2023; Mai et al., 2022) | Early evidence; advantages vary with task and label size; cross-sensor/region generalization unverified; LLMs are weak at topological reasoning and carry geographic bias (Ji et al., 2025; Manvi et al., 2024) |
| Critical GIS / ethics | GIS and maps are not neutral tools and embed power relations; location data are personal data, and research must ask who is represented and who is excluded | Participatory GIS, geographic privacy, re-identification, algorithmic fairness, map ethics | (Pickles, 1995; Crampton & Krygier, 2006; Elwood, 2006; Sieber, 2006; Keßler & McKenzie, 2018; de Montjoye et al., 2013) | Mostly position/theory papers, lacking operational metrics; integration with technical workflows is still catching up (value judgments, not technical solutions) |

## Research frameworks

1. **Tobler's first law / spatial dependence and heterogeneity.** Quantify spatial structure before modeling:
   global Moran's I or the variogram gives the range of dependence (Moran, 1950; Tobler, 1970); use LISA / Gi*
   to locate local clusters (Anselin, 1995; Getis & Ord, 1992); detect relationships that vary by location with
   GWR (Brunsdon et al., 1996), and explain spillovers with spatial econometrics (Anselin, 2010). Outputs:
   spatial weight matrices, correlation ranges, local maps; boundary: statistics only describe patterns, they
   do not explain causes.
2. **MAUP / scale.** Rerun the same data under different zonings or granularities and report the range of
   coefficient changes; state granularity, extent, and resolution; cross-level inference requires data at the
   corresponding level (Openshaw, 1984; Fotheringham & Wong, 1991; Robinson, 1950; Goodchild, 2011; Levin,
   1992). Outputs: a scale-sensitivity table; boundary: there is no unified solution, only a scale that
   matches the research question.
3. **Error propagation and uncertainty.** Write input error as a random field and propagate it to the output
   with Taylor series or Monte Carlo; for classification products use probability sampling, area-weighted
   confusion matrices, and confidence intervals; deliver prediction maps together with uncertainty maps
   (Heuvelink, 1998; Olofsson et al., 2014; Stehman & Foody, 2019; Congalton, 1991). Boundary: Heuvelink
   focuses on continuous numerical error and does not cover deep learning models.
4. **Spatial cross-validation and transferability.** Write the use sentence first (interpolation, extrapolation
   to new regions, predicting the future), then choose spatial blocking, leaving out sites, temporal forward
   prediction, or leaving out sensors; report both random CV and spatial CV; use AOA to mark extrapolation
   regions; spatial CV serves model comparison, and map accuracy uses separate probability sampling (Roberts
   et al., 2017; Ploton et al., 2020; Meyer & Pebesma, 2021; Meyer & Pebesma, 2022; Wadoux et al., 2021).
5. **Multi-scale representation.** Encode locations with multi-scale location encoding; do not treat latitude
   and longitude as two ordinary numeric columns (Mai et al., 2020; Mai et al., 2022); when relations
   themselves are data (road networks, flows), express them with graph structures (Kipf & Welling, 2016); for
   multispectral/multi-temporal remote sensing, embed spectral groups and timestamps separately (Cong et al.,
   2022). Boundary: the multi-scale advantage has been verified only on a limited set of downstream tasks.
6. **Remote sensing accuracy assessment framework.** Review in three parts: sampling design (whether
   probability sampling), response design (reference data quality), and analysis (metrics and confidence
   intervals); use stratified random sampling, weight by area, and report user's and producer's accuracy;
   model metrics (OA/F1/IoU) cannot serve as map accuracy (Stehman & Foody, 2019; Olofsson et al., 2014;
   Congalton, 1991; Wadoux et al., 2021).

## Typical workflow

1. **Define the geographic question and the use sentence.** Prediction or explanation; predicting among
   existing sites or extrapolating to new regions/the future; state the use in one sentence—it determines the
   validation scheme (Roberts et al., 2017).
2. **Choose data sources, coverage, and permissions.** Remote sensing, statistics, volunteered data,
   trajectories, or sensors; check coverage and representativeness, licensing, and privacy first (Goodchild,
   2007; Haklay, 2010; de Montjoye et al., 2013).
3. **Unify the spatial reference and clean.** Reproject to a common CRS, register, resample and align, mask /
   remove clouds / composite in time, check topology and perform spatial joins; use equal-area/equidistant
   projections for area/distance analysis [Experience].
4. **Construct features and labels.** Location encoding, neighborhood statistics, environmental covariates;
   label definition, sampling, and noise handling; split first, preprocess afterwards (standardization,
   feature selection, and hyperparameter tuning happen only within training folds) (Kapoor & Narayanan, 2023;
   Mai et al., 2022).
5. **Choose the model.** Spatial statistics/econometrics for explanation and inference; machine learning
   (random forest, RFsp, Maxent) for prediction; CNN/U-Net/Transformer/remote sensing foundation models for
   imagery; GNN/STGNN when relations are graphs or for spatiotemporal forecasting; GeoLLM/agent for semantics
   and interaction (Hengl et al., 2018; Ronneberger et al., 2015; Li et al., 2017; Mai et al., 2024). Include
   at least one spatial method as a baseline (Hengl et al., 2018).
6. **Spatial validation and area of applicability.** Spatial blocking, leaving out regions, temporal forward
   prediction, or leaving out sensors according to use; report random and spatial CV, AOA, and residual
   spatial autocorrelation (Roberts et al., 2017; Meyer & Pebesma, 2021; Hengl et al., 2018).
7. **Uncertainty and ethics.** Error propagation (Monte Carlo/Taylor), probability calibration, privacy
   protection (differential privacy, geo-indistinguishability), bias and fairness audits (Heuvelink, 1998;
   Dwork & Roth, 2014; Andrés et al., 2013; Manvi et al., 2024).
8. **Products and review.** Map/data product + accuracy report (probability sampling, area weighting,
   confidence intervals) + area of applicability + code and data documentation; map products get a separate
   independent accuracy assessment (Olofsson et al., 2014; Stehman & Foody, 2019).

## Common data

| Data type | Sources / examples | Typical uses | Main limitations |
|---|---|---|---|
| Remote sensing imagery (multispectral / SAR / hyperspectral / time series) | Landsat, Sentinel-1/2, MODIS, commercial high-resolution imagery, Google Earth Engine catalog (Gorelick et al., 2017) | Land cover and use, change detection, crop and disaster mapping, urban expansion | Clouds and atmosphere, mixed pixels, expensive labels, sensor/regional domain bias; multispectral and multi-temporal data cannot be treated as natural images (Zhu et al., 2017; Rolf et al., 2024) |
| DEM | SRTM, ALOS, ASTER, COP-DEM, LiDAR point clouds | Terrain and slope, hydrology and floods, accessibility, exposure assessment | Vertical/horizontal error, occlusion by vegetation and buildings, mixed resolutions and sources; derived quantities are sensitive to error (Heuvelink, 1998) |
| Land cover / use | Global and national products (ESA WorldCover, NLCD, GlobeLand30, etc.), local surveys | Baseline maps, environmental covariates, area statistics, change detection | Inconsistent class systems, resolutions, and years; uneven product accuracy; cannot count pixels directly as area (Olofsson et al., 2014; Stehman & Foody, 2019) |
| OSM / VGI | OpenStreetMap road networks, buildings, POIs; Wikimapia, crowdsourced surveys | Road networks and accessibility, buildings, points of interest, post-disaster and local knowledge | Coverage far better in cities than in rural areas; attributes and currency uneven; needs intrinsic/extrinsic quality assessment (Goodchild, 2007; Haklay, 2010; Barron et al., 2014; Zheng & Zheng, 2014; Zhang et al., 2015; Han et al., 2025) |
| POI | Commercial maps, OSM, review and social platforms | Urban functional zoning, accessibility, facility assessment, LLM location context | Class systems, updates, and platform differences, coverage bias, missing and duplicate entries; commercial licensing (Yuan et al., 2012; Manvi et al., 2023) |
| Trajectories / mobile phone signaling | GPS, taxis, shared bikes, mobile phone signaling, smart-card taps | Mobility patterns, OD flows, accessibility, functional zoning, traffic forecasting | Sampling and positioning bias, ping-pong effect, sparsity; privacy and re-identification risk (Song et al., 2010; Barbosa et al., 2018; Zheng, 2015; de Montjoye et al., 2013) |
| Street view | Google Street View, Mapillary, Baidu Street View | Street and building quality, urban renewal, socioeconomic inference, green space/facilities | Sampled along the road network, limited field of view and time, uneven regional coverage; appearance is not reality, and these are ecological correlations (Gebru et al., 2017; Naik et al., 2017) |
| Census / statistics | Population census, economic census, statistical yearbooks, sample surveys | Population and socioeconomic baselines, training labels, regional explanatory variables | Aggregation scale and MAUP, release lag, changing units, privacy suppression; ecological fallacy (Openshaw, 1984; Robinson, 1950; Stevens et al., 2015) |
| Sensors | Weather stations, air quality monitors, traffic detectors, IoT | Environmental exposure, spatiotemporal forecasting, calibration and validation | Sparse and spatially biased stations, instrument error and drift, differing definitions and ownership; uneven coverage (Zheng et al., 2014; Heuvelink, 1998) |
| Administrative boundaries / road networks / parcels | Administrative divisions, TAZ, OSM road networks, cadastral and planning data | Spatial units, network analysis, spatial joins, accessibility | Boundaries are arbitrary divisions, not natural units; accuracy, currency, and topology errors (Openshaw, 1984; Boeing, 2017) |

## Common methods

| Method family | When to use | Representative approaches | Limitations |
|---|---|---|---|
| Spatial autocorrelation / hotspots | Ask "is there clustering, and where" | Global Moran's I / Geary's C, correlograms, LISA, Gi* | Depends on weights and scale; local tests involve multiple comparisons; describes pattern, not cause (Moran, 1950; Geary, 1954; Anselin, 1995; Getis & Ord, 1992) |
| GWR | Relationships may vary by location | Locally weighted regression, bandwidth selection, local coefficient maps | Exploratory, non-causal; sensitive to collinearity and extrapolation; local multiple testing (Brunsdon et al., 1996) |
| Geostatistics / kriging | Interpolating continuous fields with uncertainty | Variogram, ordinary/universal kriging, prediction variance, cross-validation | Stationarity and isotropy assumptions; sampling bias turns into pattern; computational cost (Cressie, 1993) |
| Spatial econometrics | Explaining dependence and spillover effects | Spatial lag/error/Durbin models, direct and indirect effects | Weight matrices are arbitrary, identification problems; causal spillovers contested (Anselin, 2010; LeSage & Pace, 2009; Case et al., 1993; Gibbons & Overman, 2012) |
| Spatial machine learning | Prediction/mapping with nonlinearity and multiple covariates | Random forest, RFsp, BRT, Maxent, feature engineering, AOA, spatial CV | Poor extrapolation, random CV overestimates, leakage, importance is not causal (Breiman, 2001; Hengl et al., 2018; Phillips et al., 2006; Meyer & Pebesma, 2021; Kapoor & Narayanan, 2023) |
| Remote sensing deep learning | Image classification, semantic segmentation, change detection | CNN, U-Net, Transformer, self-supervised pretraining, fine-tuning remote sensing foundation models | Expensive labels, domain shift, multispectral/multi-temporal data need special handling; model metrics ≠ map accuracy (Zhu et al., 2017; Ronneberger et al., 2015; Cong et al., 2022; Jakubik et al., 2023; Hong et al., 2024; Xiong et al., 2024; Rolf et al., 2024; Vaswani et al., 2017) |
| GNN / spatiotemporal graph networks | Relations themselves are graphs; spatiotemporal forecasting such as traffic and flows | GCN, DCRNN, STGCN, Graph WaveNet, STGNN | Graph construction assumptions dominate results; inconsistent training/splitting prevents direct comparison; long horizons and sudden events are hard (Kipf & Welling, 2016; Li et al., 2017; Yu et al., 2018; Wu et al., 2019; Jin et al., 2024; Zhang et al., 2017) |
| GeoLLM / agent | Textual geographic tasks, knowledge extraction, interaction and tool calling | Prompts with POI/place-name context, LLM features, fine-tuned remote sensing vision-language models, agents orchestrating GIS | Weak topological and geometric reasoning, geographic bias, memory contamination, insufficient multimodality; conclusions change with model version (Mai et al., 2024; Manvi et al., 2023; Manvi et al., 2024; Ji et al., 2025; Kuckreja et al., 2024; Bhandari et al., 2023) |
| ABM / CA | Simulating urban growth, diffusion, policy scenarios | Cellular automata, agent rules, scenario simulation and calibration | Rules and parameters are subjective, validation and calibration are difficult; not causal evidence (Tobler, 1970; Batty, 2013) |
| Trajectory mining / spatiotemporal patterns | Extracting stays, patterns, and anomalies from mobility data | Stay-point detection, clustering and frequent patterns, anomaly detection, ST-ResNet | Sensitive to sampling and parameters, privacy risk; the prediction target is aggregate flow, not individual trajectories (Zheng, 2015; Zhang et al., 2017; Zheng et al., 2014) |
| Site selection / multi-criteria decision making | Facility siting, land suitability, planning evaluation | Covering/median/center models, weighted overlay, AHP, ordered weighted averaging | Weights and rules are subjective, static assumptions; requires sensitivity analysis (Church & ReVelle, 1974; Hakimi, 1964; Owen & Daskin, 1998; Malczewski, 2006; Toregas et al., 1971) |

## Data processing

- **Reprojection and common CRS:** bring all layers to the same CRS first; use equal-area or equidistant
  projections for area/distance analysis; for global and network data mind datums and the sphere; if the CRS
  is undeclared, check the metadata first [Experience].
- **Resampling and alignment:** bring rasters to the same resolution, grid, and extent; continuous and
  categorical variables follow different rules; alignment changes the effective resolution and boundaries
  (Goodchild, 2011; Levin, 1992).
- **Masking, cloud removal, and temporal compositing:** cloud/shadow/snow masks, median or maximum-value
  compositing, time-series interpolation; compositing changes temporal meaning, and errors propagate (Gorelick
  et al., 2017; Heuvelink, 1998).
- **Spatial join:** point-to-polygon, polygon-to-polygon, nearest neighbor, or distance bands; mind
  projection, boundary assignment, and double counting; spatial adjacency does not imply causal connection
  [Experience].
- **Spatial sampling and splitting:** measure the range of dependence before choosing block size; split by
  blocks / leave out regions / temporal forward prediction / leave out sensors; split before preprocessing;
  report AOA (Moran, 1950; Roberts et al., 2017; Meyer & Pebesma, 2021; Kapoor & Narayanan, 2023).
- **Label noise:** volunteered data, automatic labels, and mixed pixels all carry noise; multi-source
  consensus, rule-based cleaning, uncertainty annotation; finally validate with independent probability
  sampling (Goodchild, 2007; Olofsson et al., 2014; Stehman & Foody, 2019).
- **MAUP sensitivity:** rerun with multiple zonings and granularities; administrative units, grids, and TAZs
  are all unnatural units; report the scale and zoning scheme (Openshaw, 1984; Fotheringham & Wong, 1991;
  Goodchild, 2011).
- **VGI cleaning:** check completeness, positional accuracy, attribute accuracy, logical consistency, and
  currency; combine intrinsic indicators with external comparison; mind contributor and regional bias
  (Goodchild, 2007; Haklay, 2010; Barron et al., 2014; Goodchild & Li, 2012; Zheng & Zheng, 2014).
- **Privacy processing:** de-identification is not enough; aggregation, perturbation, differential privacy,
  geo-indistinguishability; choose the protection framework at the collection and design stage (de Montjoye
  et al., 2013; Dwork & Roth, 2014; Andrés et al., 2013).

## Evaluation metrics

| Metric | What it measures | Notes |
|---|---|---|
| Overall accuracy (OA) | Proportion of correctly classified samples | Inflated under class imbalance; model metrics are not map accuracy (Congalton, 1991; Olofsson et al., 2014) |
| F1 / IoU | Harmonic mean of precision and recall / intersection over union | Sensitive to threshold and class imbalance; common in semantic segmentation, but not area accuracy [Experience] |
| User's accuracy / producer's accuracy | User's accuracy = proportion correct among samples predicted as a class (commission); producer's accuracy = proportion of a true class that is found (omission) | Must be reported separately; with class imbalance do not look at OA alone (Olofsson et al., 2014; Stehman & Foody, 2019) |
| Area-weighted accuracy + confidence intervals | Unbiased area estimate and accuracy weighted by each stratum's mapped area | Requires probability sampling (stratified random recommended) and reliable reference data; cannot be replaced by spatial CV scores (Olofsson et al., 2014; Stehman & Foody, 2019; Wadoux et al., 2021) |
| RMSE / MAE / R² | Regression error magnitude and explained variance | Affected by units, outliers, and sample distribution; random and spatial CV mean different things; R² is not causal (Breiman, 2001; Roberts et al., 2017) |
| Residual spatial autocorrelation | Whether model residuals still have spatial structure | Significant autocorrelation means predictions may be biased or omit spatial processes; low RMSE is not enough (Hengl et al., 2018; Anselin, 2010) |
| Probability calibration | Whether predicted probabilities match observed frequencies | Classification and risk maps should be calibrated; Maxent output is relative suitability, not probability (Phillips et al., 2006) [Experience] |
| Out-of-domain transferability | Performance maintained after changing region, sensor, or time | Leave out regions/sensors/temporal forward prediction; report AOA; benchmark ranking does not imply local usability (Roberts et al., 2017; Meyer & Pebesma, 2021; Lacoste et al., 2023; Rolf et al., 2024) |
| Computational efficiency / scalability | Time, memory, reproducibility | Use GEE or GPUs for large imagery/spatiotemporal data; performance numbers must be compared under the same resources and split protocol (Gorelick et al., 2017; Jin et al., 2024) |
| Privacy / fairness | Re-identification risk, geographic bias and fairness | Report privacy budget or protection method; conduct geographic bias audits; state value judgments explicitly (de Montjoye et al., 2013; Dwork & Roth, 2014; Manvi et al., 2024) |

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Higher resolution is always better | Scale is the observer's choice; there is no single correct scale | (Levin, 1992; Openshaw, 1984) |
| A high random CV score means the model can go on a map | Spatial dependence makes random splits systematically overestimate; look at spatial CV, AOA, and independent accuracy | (Roberts et al., 2017; Ploton et al., 2020; Meyer & Pebesma, 2021) |
| The spatial CV score is the map accuracy | Map accuracy relies on probability-sampled reference data; spatial CV is for model comparison | (Wadoux et al., 2021; Stehman & Foody, 2019) |
| Having latitude and longitude in the input makes it GeoAI | Spatially explicit means handling dependence, heterogeneity, and scale | (Janowicz et al., 2020) |
| OSM is free, so it can serve as authoritative data | Coverage is far better in cities than in rural areas; quality must be assessed | (Haklay, 2010; Barron et al., 2014; Zheng & Zheng, 2014) |
| Satellite imagery is just a natural image with a few more channels | Satellite data are a separate modality: multispectral, multi-temporal, expensive to label, high decision risk | (Rolf et al., 2024; Zhu et al., 2017) |
| General-purpose LLMs understand geography and can do spatial reasoning directly | Topological relation recognition is barely above 0.6, subjective ratings carry geographic bias, and multimodal tasks fall short | (Ji et al., 2025; Manvi et al., 2024; Mai et al., 2024) |
| A map is a neutral technical product | Maps and GIS embed power relations and reflect and produce knowledge about space | (Pickles, 1995; Crampton & Krygier, 2006) |

## Controversies and frontier

- **Process knowledge vs data-driven (frontier, mainstream but contested):** Reichstein et al. (2019) argue
  for combining process models with deep learning (hybrid modeling) to remedy black-box models' shortcomings
  in interpretability, physical consistency, and extrapolation; Karpatne et al. (2019) lay out the challenges
  that Earth science data and problems pose for machine learning, and Li (2020) summarizes GeoAI as the
  combination of two threads, data-driven and knowledge-driven. How to combine them, when it is worth doing,
  and how to evaluate physical consistency are still explored.
- **The role of spatial cross-validation (mainstream but tense):** Roberts et al. (2017) and Ploton et al.
  (2020) use spatial CV to expose false high scores from random validation; Wadoux et al. (2021) argue
  against treating it as map accuracy. The two sides answer different questions and should be cited side by
  side.
- **Causal spillovers in spatial econometrics (contested):** LeSage & Pace (2009)'s direct/indirect effects
  framework vs Gibbons & Overman (2012)'s challenge to identification strategies; the arbitrariness of weight
  matrices is a shared difficulty.
- **Geospatial foundation models (frontier, preliminary evidence):** SatMAE, Prithvi, and DOFA report
  improvements on their respective tasks (Cong et al., 2022; Jakubik et al., 2023; Xiong et al., 2024), and
  GEO-Bench offers a unified comparison (Lacoste et al., 2023); but advantages vary with downstream task and
  label size, and benchmark ranking does not imply local usability.
- **LLMs' geographic ability (frontier, preliminary evidence):** on text-only geographic tasks, zero-/few-shot
  general LLMs can surpass specialized models, while multimodal tasks fall clearly short (Mai et al., 2024);
  LLMs have internal spatial representations (Gurnee & Tegmark, 2023) but weak topological reasoning (Ji et
  al., 2025) and geographic bias in subjective ratings (Manvi et al., 2024); conclusions change with model
  version.

## Citation boundaries

- Goodchild (1992, 2004), Janowicz et al. (2020), Li (2020): programmatic/commentary articles; can only be
  cited to state an agenda, not to claim a method is better.
- Karpatne et al. (2019), Reichstein et al. (2019): review/agenda articles oriented to Earth science/Earth
  system; they provide no unified benchmark or method ranking and cannot be used to show that a particular
  hybrid model is better.
- Zhu et al. (2017), Jin et al. (2024), Mai et al. (2022), Stehman & Foody (2019): reviews have time and scope
  limits; the performance numbers they cite cannot be compared directly.
- Wadoux et al. (2021) is a position article and should be cited alongside Roberts et al. (2017) and Ploton et
  al. (2020); spatial CV and random CV answer different questions.
- Rolf et al. (2024) is a position paper with claims limited to satellite/Earth observation data; Mai et al.
  (2024) is a vision paper with limited evaluation tasks.
- Haklay (2010), Zheng & Zheng (2014), Zhang et al. (2015), Han et al. (2025): OSM quality conclusions depend on
  year and country and cannot be taken as today's status.
- Phillips et al. (2006): Maxent output is relative suitability, not probability or abundance; Manvi et al.
  (2024)'s bias score embeds normative judgments.
- Data product names, software, and platforms on this page are examples only; versions and licenses follow the
  official documentation [Experience]; method boundaries are detailed in the respective topic files.
