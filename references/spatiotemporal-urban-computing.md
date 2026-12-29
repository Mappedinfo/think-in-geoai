# Spatiotemporal prediction and urban computing: How to predict traffic and human flow, and how to use urban data to find problems

Answers the question "what models to use for traffic / human flow prediction, whether spatiotemporal GNN
scores can be trusted, and how to do trajectory mining and regional function discovery." Read this when
the user is doing traffic prediction, ride-hailing / bike-sharing demand, human flow prediction, regional
function delineation, or multi-source urban data fusion. Individual mobility regularities, accessibility,
and time geography are in `mobility-trajectory.md`; general rules for spatial cross-validation and leakage
are in `spatial-machine-learning.md`; privacy of location data is in `ethics-privacy-critical-gis.md`.

## Core views

1. **Urban computing is about flows and interactions, not location per se; cross-domain data fusion is its
   hard part.** Batty (2013) argues that urban science should center on networks and flows rather than
   location: the city is a system constituted by human interactions, and its form, size, and scaling all
   derive from these interactions; measures such as distance, density, and accessibility should be defined
   around flows and connections. Zheng et al. (2014) define urban computing as the process of using
   ubiquitous urban sensing data (traffic flow, mobile phones, environmental monitoring, etc.) to solve
   problems in transportation, environment, energy, and urban planning; they propose a layered framework
   from sensing, data management, and analysis to application services, and stress that cross-domain data
   fusion is the hard part. Implication: for urban prediction, first ask "where do the flows and relations
   come from, and whom do they represent", then choose a model; treating urban data as tables and running
   deep models on them is not the whole of urban computing.

2. **The main line of spatiotemporal prediction is two blocks—spatial dependence plus temporal
   dependence; classic models differ in approach, but all ground spatial relations in regular grids or
   road-network graphs.** Zhang et al. (2017)'s ST-ResNet uses residual convolutional networks to predict,
   end to end, inflow and outflow for each urban region in the next interval, modeling temporal closeness,
   periodicity, and trend dependencies with cascaded convolutions, dynamically aggregating the three and
   fusing external factors such as weather and holidays. Li et al. (2017)'s DCRNN models traffic
   prediction as a diffusion process on a directed graph: diffusion graph convolution defined by
   bidirectional random walks captures spatial dependence, and a sequence-to-sequence encoder–decoder
   captures temporal dependence. Yu et al. (2018)'s STGCN consists entirely of alternating graph
   convolutions and gated temporal convolutions, with no recurrent units, fewer parameters, and faster
   training. Wu et al. (2019)'s Graph WaveNet combines graph convolution with dilated causal convolution
   and uses an adaptive adjacency matrix to learn hidden node-to-node dependencies without relying on a
   predefined graph. Jin et al. (2024) group these as spatiotemporal graph neural networks (STGNNs),
   organize tasks by application—traffic, environment, climate, public safety, health care, and others—and
   list interpretability, scalability, and uncertainty as challenges. Strength of evidence: consensus at
   the method level; performance comparisons are contested (see item 4).

3. **Where the graph comes from determines what the model learns: use graph convolution only when a real
   graph structure (road network) exists; for regional grids, use regular convolutional / residual
   networks.** DCRNN and STGCN both need a predefined road-network graph (Li et al., 2017; Yu et al.,
   2018); Graph WaveNet relaxes this with an adaptive adjacency matrix, but the learned adjacency matrix is
   only weakly interpretable (Wu et al., 2019). Kipf & Welling (2016)'s graph convolution propagates node
   features layer by layer along a normalized adjacency matrix and contains no geographic concept
   itself—spatial relations are introduced entirely by the graph the user constructs, and the original
   model is transductive, depending on a fixed graph and node set. Region-level human flow prediction, by
   contrast, divides the city into regions and uses convolutional networks (Zhang et al., 2017).
   [Experience] Ask first: is the relation a real network such as roads or rail, or just "regions are
   adjacent"? Using a graph when you only have coordinates or region adjacency discretizes continuous
   spatial dependence, and the graph-construction assumptions will dominate the result.

4. **Evaluation is the weakest link in spatiotemporal prediction: scores across papers are not comparable,
   and random temporal / spatial splits inflate scores.** Jin et al. (2024) state plainly that dataset
   splits and preprocessing differ across papers, so the reported performance numbers cannot be compared
   directly. Traffic and human flow have strong daily cycles and strong spatial correlation: random splits
   by time let the model "use the future to predict the past", and random splits by road segment / region
   put adjacent units into both training and test (Kapoor & Narayanan, 2023; Roberts et al., 2017).
   [Experience] At a minimum, evaluate by: forward chaining in time (use the past to predict the future),
   holding out road segments / districts, reporting performance across multiple forecast horizons and peak
   periods, and comparing against a seasonal naive baseline. Boundaries: these practices are structured
   cross-validation specialized to forecasting tasks (Roberts et al., 2017), not a unified standard; Jin
   et al. (2024) note that the field has no unified benchmark.

5. **Regional function can be discovered from human mobility plus POI, but the unit of delineation is the
   researcher's choice.** Yuan et al. (2012) divide the city into regions, use both the POI distribution
   within regions and the human flows between regions (taxi trajectories), embed regions into a
   low-dimensional "functional space" and cluster them, assigning functional labels such as residential,
   commercial, and educational—validated on Beijing data. Boundaries: based on taxi and POI data from a
   single city; the functional delineation depends on a preset regional granularity. Implication: this is
   a textbook case of the modifiable areal unit problem—change the grid size or zoning and the "functional
   zones" change (Openshaw, 1984; Fotheringham & Wong, 1991); conclusions should state the granularity and
   include sensitivity analysis.

6. **The standard trajectory-mining workflow is to extract stops first, then pick pattern methods by
   question—not to reach for deep models immediately.** Zheng (2015) summarizes trajectory data mining as:
   infer stops / stay regions from GPS trajectories first, then do pattern mining (clustering, co-travel,
   frequent paths), classification, anomaly detection, and sequential pattern mining, serving
   location-based social networks, intelligent transportation, and urban planning. Andrienko et al. (2011)
   argue for organizing methods around analytical questions (typical patterns, anomalies, interactions,
   diffusion) rather than around techniques; Dodge et al. (2008)'s taxonomy of movement patterns provides
   shared vocabulary for discussing and comparing methods. Implication: first ask whether the question is
   "typical paths", "anomalies", "co-travel", or "diffusion", then choose clustering, classification,
   visualization, or sequence methods [Experience].

7. **Human mobility is highly regular, but predictability has a ceiling; flow prediction captures the
   regularities, not sudden events.** Song et al. (2010) analyzed long-term records of about 10 million
   anonymous mobile phone users: users spend most of their time shuttling among a few frequently visited
   locations, with an information-theoretic predictability upper bound of about 93% on average, essentially
   independent of travel distance, population density, gender, and age; this is a population-level
   statistical bound, not a prediction for any individual. González et al. (2008), analyzing six months of
   records from 100,000 users, showed that individual travel distances follow a truncated power law and
   are highly heterogeneous across individuals, reproducible by a random model with exploration and
   preferential return. Practical implication: short-term, normal-condition flows have a strongly
   predictable structure; exogenous factors such as events, extreme weather, and policy shocks are hard to
   model, and regional flow models like ST-ResNet also list external factors separately and model sudden
   events and extremes only weakly (Zhang et al., 2017).

8. **Urban computing data are both personal data and data with sampling bias; before fusing them, ask
   "whom do they represent".** Human mobility data such as mobile phone and GPS trajectories carry
   sampling and measurement bias, and the data underlying mobility models mostly come from mobile phones
   and GPS, so applicability is limited by the data source (Barbosa et al., 2018; Song et al., 2010).
   Trajectories are also highly unique: four spatiotemporal points (at hourly precision) uniquely
   characterize 95% of individuals, and conventional anonymization such as coarsening and hashing does not
   stop re-identification (de Montjoye et al., 2013); privacy protection must be done at the design stage,
   see `ethics-privacy-critical-gis.md`. When fusing multi-source data, also beware the ecological
   fallacy: correlations after regional aggregation cannot be pushed down to individuals (Robinson, 1950);
   cross-domain data fusion is itself the hard part of urban computing (Zheng et al., 2014).

## How to use this when giving advice

**Doing traffic / human flow prediction**
- Fix the use and forecast horizon first (signal control at minute level, dispatch at hour level, planning
  at day / week level) [Experience]—this decides the model and validation scheme; validate with forward
  chaining in time (Roberts et al., 2017).
- Put historical mean / seasonal naive models in the baseline first; use ST-ResNet-type models for
  regional grids (Zhang et al., 2017), and DCRNN, STGCN, Graph WaveNet-type models for road-network graphs
  (Li et al., 2017; Yu et al., 2018; Wu et al., 2019). If you cannot beat the baseline, there is no
  contribution [Experience].
- Real road-network graph → graph-convolution type; only regional grid → convolution / residual type
  (Zhang et al., 2017). Graph convolution itself contains no geographic concept; construct the graph
  yourself and explain it (Kipf & Welling, 2016).
- Model closeness, periodicity, and trend separately, and list external factors such as weather and
  holidays separately (Zhang et al., 2017).
- For cross-location OD flow prediction, the radiation model, which needs no fitted parameters, can serve
  as a baseline (Simini et al., 2012).
- Report performance across multiple forecast horizons, peak periods, and held-out road segments /
  districts; do not report only the error of one random split [Experience]; check data splits and
  preprocessing before quoting numbers from papers (Jin et al., 2024).

**Doing regional function / urban structure analysis**
- Use human mobility (trajectories / flows) and POI data to complement each other (Yuan et al., 2012).
- Fix the granularity first and run sensitivity analysis: changing the grid size or zoning changes the
  "functional zones" (Openshaw, 1984; Fotheringham & Wong, 1991).
- Functional labels from clustering are "names assigned", not ground truth; verify manually and state the
  basis [Experience].
- When substituting mobile phone signaling or ride-hailing for taxis, mind sampling population and
  coverage bias (Barbosa et al., 2018).

**Doing trajectory mining**
- Workflow: stop detection → pattern mining / classification / anomaly detection (Zheng, 2015).
- Choose methods from the analytical question, not from the tool (Andrienko et al., 2011; Dodge et al.,
  2008).
- Do a privacy assessment before sharing or publishing: trajectories are highly unique (de Montjoye et
  al., 2013).

**Multi-source data fusion**
- Align spatiotemporal granularity, coordinate systems, and sampling mechanisms first [Experience];
  cross-domain fusion is a recognized hard problem of urban computing (Zheng et al., 2014).
- Do not push regionally aggregated conclusions down to individuals (Robinson, 1950).
- Check privacy and ethical boundaries of mobile phone / trajectory data first (de Montjoye et al., 2013).

**Reviewing papers / benchmark results**
- Is the split forward-chaining in time, and does preprocessing stay within the training period only
  (Kapoor & Narayanan, 2023)?
- Are performance numbers and preprocessing comparable (Jin et al., 2024)?
- How is the graph constructed, and is there a real graph structure (Li et al., 2017; Yu et al., 2018; Wu
  et al., 2019)?
- Are external factors (weather, holidays, events) modeled (Zhang et al., 2017)?

## Common misconceptions

| Common claim | How the discipline sees it | Basis |
|---|---|---|
| Urban computing is running deep models on urban data | The definition is using sensing data to solve urban problems; cross-domain fusion is the hard part, and the city is flows and networks | (Zheng et al., 2014; Batty, 2013) |
| Random training / test splits are fine for traffic prediction | Time series need forward chaining in time; random splits cause temporal and spatial leakage | (Kapoor & Narayanan, 2023; Roberts et al., 2017) |
| Lower error in a paper means a better model | Dataset splits and preprocessing differ, so performance numbers are not directly comparable | (Jin et al., 2024) |
| GNNs learn spatial relations on their own | The graph is constructed by the user; graph convolution itself contains no geographic concept | (Kipf & Welling, 2016) |
| Regional function is determined by planning or a single POI dataset | It can be discovered from mobility + POI, but depends on a preset regional granularity | (Yuan et al., 2012; Openshaw, 1984) |
| Trajectory mining goes straight to clustering or deep models | Extract stops first, then pick pattern methods by analytical question | (Zheng, 2015; Andrienko et al., 2011) |
| Human flow can be predicted accurately for every interval | Human mobility is regular but has a predictability ceiling; sudden events are modeled only weakly | (Song et al., 2010; Zhang et al., 2017) |
| Average regional flow represents individual travel | Ecological fallacy: group-level correlations do not transfer to individuals | (Robinson, 1950) |
| Mobile phone / trajectory data are usable once anonymized | Trajectories are highly unique; simple de-identification does not stop re-identification | (de Montjoye et al., 2013) |
| Smaller grids are better | Granularity is the observer's choice; conclusions change with zoning and scale | (Openshaw, 1984; Fotheringham & Wong, 1991; Levin, 1992) |

## Controversies and frontier

- **Performance comparison of spatiotemporal GNNs** (contested, no unified benchmark): dataset splits and
  preprocessing differ across papers, so performance numbers cannot be compared directly (Jin et al.,
  2024). Model approaches also diverge: DCRNN and STGCN rely on a predefined road-network graph (Li et
  al., 2017; Yu et al., 2018), while Graph WaveNet learns hidden dependencies with an adaptive adjacency
  matrix but has limited interpretability (Wu et al., 2019).
- **The standing of urban theory**: Batty (2013)'s "flows and networks" is a theoretical perspective, not
  about specific prediction models, and its cases mostly come from Western cities; it gives direction, not
  methods.
- **Regional function discovery** (frontier, preliminary): Yuan et al. (2012) is based on taxi and POI
  data from a single city; "function" is clustering plus labeling, depends on a preset granularity, and
  needs revalidation for a new city or data source.
- **Interpretability, scalability, and uncertainty** (frontier): Jin et al. (2024) list these three as open
  challenges for STGNNs.
- **Foundation models / LLMs for urban prediction**: the reference list has no directly related work, so we
  do not expand here; for evidence on LLMs doing geographic tasks see `geo-llm-reasoning.md`.

## Citation boundaries

- Batty (2013): a theoretical monograph, no specific prediction models; cases mostly from Western cities.
- Zheng et al. (2014): a framework review, no performance of specific prediction models; key points are
  from general knowledge, full text not checked.
- Zheng (2015): the review ends in 2015 and covers deep sequence models only partially; key points are
  from general knowledge, full text not checked.
- Jin et al. (2024): a review, no unified benchmark; quoted performance numbers cannot be compared
  directly because splits and preprocessing differ.
- Zhang et al. (2017): predicts flows aggregated by region, not individual trajectories; depends on large
  amounts of historical data and models sudden events and extremes only weakly.
- Li et al. (2017): needs a predefined road-network graph, long-horizon accuracy decays, and exogenous
  factors such as events are modeled only weakly; registered by arXiv version with the year 2017.
- Yu et al. (2018): needs a given graph structure; limited handling of long-term dependencies and sudden
  events.
- Wu et al. (2019): evaluated on Beijing and California PeMS traffic data; the learned adjacency matrix is
  only weakly interpretable; key points are from general knowledge, full text not checked.
- Yuan et al. (2012): based on Beijing taxi and POI data; functional delineation depends on a preset
  regional granularity.
- Kipf & Welling (2016): registered by arXiv version with the year 2016; the original model is
  transductive and contains no geographic concepts.
- Song et al. (2010): predictability is a population statistical bound, not equivalent to accurately
  predicting each individual's specific location; the data are base-station-level mobile phone records.
- Barbosa et al. (2018): a review; the underlying data mostly come from mobile phones and GPS, with
  sampling and measurement bias.
- de Montjoye et al. (2013): based on mobile phone data from a single country; the "four points"
  conclusion depends on the dataset's spatiotemporal resolution.
- Robinson (1950): discusses differences in the magnitude of correlation; ecological correlations have
  group-level meaning of their own, and the problem is only cross-level inference.
