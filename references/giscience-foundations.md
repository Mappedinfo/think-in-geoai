# GIScience foundations: How the discipline views space and geographic information

Answers the foundational question "what is special about spatial data, and how should geographic
phenomena be represented?" Read this when the user asks about field and object, topological relations,
Tobler's first law, scale, or what "spatially explicit" means; other topic files also return here when
they need conceptual grounding. Details of statistics and modeling are in
`spatial-statistics-uncertainty.md` and `spatial-machine-learning.md`.

## Core views

1. **GIScience studies the nature of geographic information, not GIS software.** Goodchild (1992) defines
   it as a science of how geographic information is represented, acquired, processed, and displayed, and
   with how much uncertainty, with scale and aggregation, representation of fields, and spatial reasoning
   and cognition on the agenda. Use: to judge whether a piece of work counts as geographic analysis, look
   at whether it engages these questions, not at whether it uses geographic data. The original is a
   programmatic article that sets an agenda rather than reporting empirical work, so it cannot be used to
   support the superiority of any specific technique. Goodchild (2004) pushes further: GIS is good at
   representing "form" (location, geometry, static shape), whereas the core of geography is "process", so
   work that only describes form contributes little—this is a position piece.

2. **Tobler's first law is a working principle, not a law: assume nearby things are more similar, then
   test the assumption.** "Everything is related to everything else, but near things are more related than
   distant things" comes from Tobler (1970). Miller (2004) reads it as a working principle of spatial
   dependence, the shared premise of spatial statistics, interpolation, and spatial regression,
   complementary to the principle of spatial heterogeneity; Sui (2004) reminds us that in a world shrunk by
   long-distance connectivity it is a revisable big idea, not a dogma. Mechanism: nearby places are similar
   because they share processes—the same climate, soils, institutions, diffusion; once similarity comes
   from long-distance connections (flights, network flows, policy copying), Euclidean distance is no
   longer a good proxy. Practice: first measure the correlation range with Moran's I (Moran, 1950) or a
   variogram, then decide how to model. Strength of evidence: scholarly consensus.

3. **Spatial dependence and spatial heterogeneity are a pair: the former says nearby places are similar,
   the latter says relationships vary by location.** Anselin (2010) reviews thirty years of spatial
   econometrics, and the core issue has always been handling these two things within a regression
   framework. Two implications: a global model on heterogeneous data gives only an "average effect", which
   may hold nowhere; to find where places deviate from the average, probe with local statistics (Anselin,
   1995). For mechanisms, tests, and models see `spatial-statistics-uncertainty.md`.

4. **Field or object depends on the ontology of the phenomenon, not on the data format; and human
   cognition naturally favors objects.** Couclelis (1992) points out that geographic phenomena have two
   basic ontologies that cannot be reduced to each other—discrete, bounded objects and continuously
   varying fields; everyday language and cognition favor the object view, while many phenomena are fields
   in essence, and this mismatch is the deep reason behind the raster/vector debate. Practical implication
   (this step is an inference): elevation, temperature, and pollution concentration are fields; buildings,
   roads, and administrative units are objects; cutting a continuous phenomenon into patches and
   classifying them forces an object representation onto a field, and boundary uncertainty arises from
   that.

5. **Topological relations do not depend on exact coordinates, are more robust than metric relations, and
   are closer to human common sense about space.** Egenhofer & Franzosa (1991)'s 9-intersection defines
   relations by whether the pairwise intersections of the interior, boundary, and exterior of two regions
   are empty, distinguishing 8 complete and mutually exclusive relations for simple regions; Randell et
   al. (1992)'s RCC derives a set of relations from the single primitive "connection", with RCC-8 paired
   against the 9-intersection. Boundaries: both are complete only for regions with well-behaved boundaries;
   polygons with holes, fuzzy boundaries, direction, and distance need other models. This task has also
   become a touchstone for testing machine spatial reasoning: large language models identify the
   topological relation between two geometries with an average accuracy just over 0.6 (Ji et al., 2025),
   which is preliminary evidence.

6. **Spatial information has a set of core concepts more stable than any technology; when analysis stalls,
   return to the conceptual level rather than switching tools.** Kuhn (2012) argues for making concepts
   such as location, neighborhood, field, object, network, event, and scale, granularity, and accuracy
   explicit, as shared vocabulary for interdisciplinary communication of spatial thinking. Use: any
   spatial problem can be decomposed into combinations of these concepts—am I asking a field question or
   an object question? How is the neighborhood defined? What is the granularity? How much precision is
   required? Boundary: the concept list is still evolving; it is not a settled ontology.

7. **Scale is not a property of data but a choice of the observer; change the scale and you change which
   mechanisms are visible.** Levin (1992) argues that the observed pattern depends on the observation
   scale, that there is no "correct" scale, and that different mechanisms operate at different scales and
   propagate across scales. The aggregated-data version is the modifiable areal unit problem (MAUP):
   statistical units are not natural units, and changing the zoning or the granularity makes correlations
   and regression results vary widely (Openshaw, 1984; Fotheringham & Wong, 1991). Practical implication:
   report the scale and zoning scheme with any spatial conclusion, and run at least one scale sensitivity
   analysis.

8. **"Spatially explicit" means the model embodies spatial concepts in its structure and problem
   definition, not that the input has two extra coordinate columns.** Janowicz et al. (2020) define GeoAI
   as spatially explicit AI: the model must explicitly handle spatial dependence, spatial heterogeneity,
   and scale, rather than feeding spatial data as ordinary tables into off-the-shelf models; Li (2020)
   summarizes GeoAI as the combination of data-driven and knowledge-driven strands. Both are programmatic
   articles with no empirical work, but they give an operational test: ask whether the definition mentions
   dependence, whether the structure handles heterogeneity, and whether the report states scale.

9. **Human spatial cognition has systematic biases: "near" on a mental map is not Euclidean distance.**
   Mark et al. (1999) review how people represent space using cardinal directions, routes, landmarks, and
   hierarchies, and these mental representations carry systematic distortions; NRC (2006) calls the ability
   to understand structure and relations through spatial representations spatial thinking, and argues that
   it can be taught and learned. Meaning: when making maps and spatiotemporal analyses for the public or
   decision makers, the difference between perceived distance and actual network distance deserves
   separate treatment. Boundary: the studies are mainly at small and urban scales and cannot support the
   inference that GeoAI should imitate human cognition.

## How to use this when giving advice

**The user asks "should my phenomenon be a field or an object, raster or vector"**
- Ask ontology before format: is the phenomenon continuous or does it have discrete boundaries? Do the
  boundaries exist in reality (a coastline exists; the boundary between soil types does not)?
  [Experience] This decision rule is ours; the original only distinguishes the two ontologies (Couclelis,
  1992).
- Overlay, network analysis, adjacency queries → objects; interpolation, continuous modeling of gradients
  → fields. Choosing wrongly costs boundary uncertainty or a lot of redundancy. [Experience]
- The phenomenon itself is continuous but the product must be classified (land-cover map) → remember that
  classification is discretization, every patch boundary carries uncertainty, and assessment must count
  it. [Experience]

**The user asks "what does spatially explicit mean / does my model count as GeoAI"**
- Three questions (Janowicz et al., 2020): Does the problem definition mention spatial dependence? Does
  the model structure or feature set handle spatial heterogeneity? Is the scale declared? If all three are
  "no" and the input has coordinates, it is just ordinary machine learning with coordinates.
- Buffer-distance variables let the model absorb spatial proximity effects, but fail when extrapolating
  outside the training region (Hengl et al., 2018); raw coordinates likewise only absorb trend and are
  unreliable for extrapolation [Experience]. For extrapolation, prefer environmental covariates with
  physical meaning; for location representation, use multi-scale position encodings (Mai et al., 2020;
  Mai et al., 2022).
- Validation must also be spatially explicit: random cross-validation is inflated by spatial dependence
  (Roberts et al., 2017); for practice see `spatial-machine-learning.md`.

**The user asks "does Tobler's law apply to my data"**
- Measure before believing: compute global Moran's I and a variogram, and look at range and anisotropy
  (Moran, 1950). If the correlation range is very short or the test is not significant, distance-weighted
  methods have no basis. [Experience]
- For data with long-distance connections (flights, trade, networks, migration), consider connectivity or
  flows instead of Euclidean distance for weights—this operationalizes Sui (2004)'s "small world"
  argument. [Experience]
- The correlation range determines everything downstream: spatial block size, GWR bandwidth, kriging
  search neighborhood; see `spatial-statistics-uncertainty.md`.

**The user asks about spatial relations, spatial queries, qualitative reasoning**
- Use existing formal systems (9-intersection, RCC-8); do not improvise with distance thresholds
  (Egenhofer & Franzosa, 1991; Randell et al., 1992).
- Check the premises first: are the regions well-behaved, do they have holes, are the boundaries
  fuzzy—beyond the premises you need extended models. [Experience]
- To test LLM spatial reasoning, topological relation recognition is a suitable task, but keep
  expectations low (Ji et al., 2025).

**Interdisciplinary collaboration, explaining to non-specialists**
- Align vocabulary on core concepts: clarify location, neighborhood, field/object, granularity, and scale
  before discussing techniques (Kuhn, 2012).
- State the scale and zoning scheme explicitly in conclusions; a map without a scale leaves the reader
  unable to judge to what level it generalizes (Levin, 1992). [Experience]

## Common misconceptions

| Common claim | How the discipline sees it | Basis |
|---|---|---|
| Having latitude and longitude in the input means spatial analysis / GeoAI | Coordinates are just two columns of numbers; check whether the model handles dependence, heterogeneity, and scale | (Janowicz et al., 2020) |
| Tobler is a law that holds everywhere | It is an empirical generalization; data with long-distance connections need revisions, so measure autocorrelation before using it | (Tobler, 1970; Sui, 2004; Miller, 2004) |
| Raster vs. vector is just a file-format debate | Behind it are two ontologies, field and object, that cannot be reduced to each other | (Couclelis, 1992) |
| Scale is resolution | Scale is the observer's choice; the same data analyzed at a different granularity changes conclusions | (Levin, 1992; Openshaw, 1984) |
| Topological relations are computing distances | Topology has formal standard frameworks, which are complete only for simple regions with well-behaved boundaries | (Egenhofer & Franzosa, 1991; Randell et al., 1992) |
| LLMs remember many place names, so they can do spatial reasoning | Having internal spatial representations is not the same as reliable reasoning; topological relation recognition accuracy is just over 0.6 | (Gurnee & Tegmark, 2023; Ji et al., 2025) |

## Controversies and frontier

- **The standing of Tobler's law**—there is no empirical dispute over whether it holds, only disagreement
  about its scope: Miller (2004) treats it as the shared foundation of spatial analysis, Sui (2004) as a
  revisable big idea. The shared position is to treat it as a testable working hypothesis, not a physical
  law.
- **Form vs. process**—Goodchild (2004) criticizes GIS for stopping at describing form. The form/process
  dichotomy is the author's conceptual framework, untested; its reminder for GeoAI: a model, however
  accurate its predictions, has limited explanatory power if it only reproduces pattern without touching
  process.
- **Spatial reasoning of large models** (frontier, preliminary evidence)—the optimistic side: the internal
  representations of Llama-2 models allow linear decoding of a place's latitude and longitude (Gurnee &
  Tegmark, 2023); the cautious side: topological relation recognition accuracy is just over 0.6 (Ji et
  al., 2025), and integrated geographic knowledge requires more than a bigger model (Bhandari et al.,
  2023). Having a representation is not the same as reliable reasoning, and conclusions vary with model
  version.

## Citation boundaries

- Goodchild (1992, 2004), Janowicz et al. (2020), Li (2020): programmatic / commentary articles; can only
  be cited for "what the agenda is", not for one method being better.
- Tobler (1970): the first law is an empirical generalization; the urban growth simulation in the same
  paper is conceptual and does not constitute causal evidence.
- Sui (2004), Randell et al. (1992): key points are from the abstract and general knowledge, full text not
  checked; do not make them say more than that when citing.
- Couclelis (1992): the reference list registers the Springer LNCS conference version; the more frequently
  cited IJGIS 6(2) version is not in the list—check the version before citing.
- Egenhofer & Franzosa (1991): only for simple regions with well-behaved boundaries; polygons with holes,
  line/point mixes, and fuzzy boundaries need extended models. Randell et al. (1992): handles topology
  only, not direction, distance, size, or uncertain boundaries.
- Mark et al. (1999), NRC (2006): the former focuses on small-scale and urban-scale cognition, the latter
  addresses K-12 education; neither supports the inference that GeoAI should imitate human cognition.
- Kuhn (2012): the concept list is still evolving. Mai et al. (2020)'s multi-scale advantage was validated
  on only two downstream tasks; Mai et al. (2022)'s review ends around 2021.
- Ji et al. (2025): limited to the topological relation recognition task and specific model versions;
  Gurnee & Tegmark (2023): limited to the Llama-2 series and linear probes.
