# Mobility and trajectories: How people move and how to measure accessibility

Answers the question "what regularities human movement shows, how trajectory data can be used, and how to
measure accessibility without misleading". Read this when the user is doing accessibility analysis, modeling
flows between places, trajectory mining, or mobile phone data analysis, or wants to know how far
trajectories can be predicted. Deep forecasting of traffic and flows is in `spatiotemporal-urban-computing.md`;
the privacy and ethics of trajectories are in `ethics-privacy-critical-gis.md`.

## Core views

1. **Accessibility is not a distance but "the opportunities reachable under space-time constraints"; there
   are four families of measures, each emphasizing only part of it, and which one to use depends on the
   purpose.** Geurs & van Wee (2004) break accessibility into four components—land use, transport, time, and
   the individual: where opportunities are distributed, how long travel takes, when opportunities are open,
   and whether the individual has the ability and time to reach them. Infrastructure, location, person, and
   utility-based measures each emphasize only part of this, so there is no single "correct" accessibility
   indicator. The prototype of location-based measures is Hansen (1959): the size of opportunities at a
   location is weighted by travel-time decay—the form of a gravity model—and he uses it to show how
   accessibility shapes residential and commercial location. Implication: reporting only an isochrone
   measures only the transport component.

2. **Time geography turns "who cannot reach" into a computable object.** Hägerstrand (1970) criticizes
   regional science for seeing groups but not individuals, and argues for tracing individuals' paths through
   time and space: activity is restricted by three constraints—capability (what one can do), coupling (with
   whom and what resources one must be co-located in space and time), and authority (institutional and
   normative limits)—so the feasible activity paths in a day are very limited. Miller (1991) brings the
   space-time prism into GIS: the set of opportunities an individual can reach from an origin to a
   destination within a time budget is the true accessibility, and he gives computational methods on
   networks; Miller (2005) builds a measure-theoretic foundation for time geography, formulating prisms,
   feasible paths, and reachable opportunities as formal objects handled uniformly in planar and network,
   continuous and discrete settings. Boundaries: Hägerstrand is a conceptual framework rather than a
   quantitative model and does not consider "virtual co-presence" enabled by information and communication
   technologies; Miller (1991) assumes fixed travel times and a known network.

3. **Zonal accessibility masks differences within the population; individual space-time measures reveal what
   zonal indicators cannot.** Kwan (1999) studies gender and accessibility in Columbus using individual
   activity diaries and space-time measures in GIS: women, constrained in time by household
   responsibilities, have smaller daily activity spaces and fewer reachable opportunities—differences
   invisible in zonal indicators. Strength of evidence: empirical work on a single city in a specific year;
   conclusions cannot be extrapolated directly to other cultural and transport settings, but the
   methodological claim that "accessibility inequity must be measured at the individual level" stands.

4. **Individual mobility is highly regular with a predictability ceiling—but that is a population statistic,
   not a prediction of a particular person.** Song et al. (2010) analyze long-term records of about 10
   million anonymous mobile phone users: people spend most of their time shuttling among a few frequently
   visited places, and the information-theoretic upper bound on mobility predictability averages about 93%,
   essentially independent of travel distance, population density, gender, and age. González et al. (2008)
   analyze six months of records for 100,000 users and likewise find individual mobility more predictable
   than a random walk, reproducible by a random model with exploration tendency and preferential return.
   Boundaries: the 93% is a population-level statistical upper bound, not accurate prediction of each
   person's specific location; the data are cell-tower-level mobile phone records.

5. **Trip distances are heavy-tailed and highly heterogeneous across individuals—"average trip distance" is
   a misleading statistic.** González et al. (2008) find individual movement distances follow a truncated
   power law with large differences between individuals; Barbosa et al. (2018)'s review lists exploration
   and return patterns, repeated visits to frequently visited places, heavy-tailed trip distances, and
   inter-individual differences as basic statistical regularities of human mobility. Implication: describing
   mobility in a city or population should report distributions and individual-level parameters, not only
   means; models must accommodate heterogeneity.

6. **Baseline for flows between places: gravity models require fitting decay parameters, the radiation model
   requires no fitting, and fits U.S. commuting and migration data better.** Simini et al. (2012)'s
   radiation model takes only the population distribution of places as input—people leaving a place are
   intercepted by the nearest more attractive opportunities, so flows between two places depend on the
   population distribution between them, and it reproduces long-distance flows. Boundaries: the model
   contains no explicit distance decay, income differences, or transport costs, and has many subsequent
   extensions; validation is based on U.S. data. Implication: for flow prediction, start with the
   parameter-free radiation model as a zero-parameter baseline; the gravity model's decay weighting is the
   form of the location-based accessibility measure (Hansen, 1959), and its decay parameter must be fitted
   to local data.

7. **Trajectory mining has a fixed workflow: extract stay points first, then pattern mining, classification,
   and anomaly detection; but the parameters at each step are scale choices.** Zheng (2015)'s framework:
   infer stay points / stay regions from GPS trajectories, then do pattern mining such as clustering,
   co-travel, and frequent paths, as well as classification, anomaly detection, and sequential pattern
   mining, serving location-based services, intelligent transportation, and urban planning. Boundaries: the
   review stops at 2015 and covers deep sequence models only partially. [Experience] The distance and time
   thresholds for stay points determine what counts as a "visit"; change the threshold and the conclusion
   changes—report them and test sensitivity.

8. **Mobile phone trajectories are a biased sample: carrier, device, and user population determine who is
   seen; describe the sample before extrapolating.** The data for the three mobility studies all come from
   mobile phone records (Song et al., 2010; González et al., 2008; Barbosa et al., 2018), with sampling and
   measurement biases, and distances estimated from cell tower locations. Implication: people without phones
   and users outside that carrier are not in the sample; planning based on such data must state this
   limitation. At the same time trajectories are personal data—four spatiotemporal points uniquely identify
   95% of individuals (de Montjoye et al., 2013)—so discuss protection before analysis.

## How to use this when giving advice

**The user wants to calculate accessibility**
- Write the purpose sentence first: for whom, to which opportunities, by what transport mode, at what
  time—the purpose determines the measure (Geurs & van Wee, 2004).
- Compare the four measure families: infrastructure-based (road network density, isochrone coverage) sees
  only transport; location-based (gravity-type potential) sees opportunity size and travel time (Hansen,
  1959); person-based (space-time prism) sees the individual's time budget and constraints (Miller, 1991);
  utility-based also sees preferences. Each has the limitation of emphasizing only part (Geurs & van Wee,
  2004).
- Care about "who cannot reach" → use individual space-time measures rather than zonal average
  accessibility (Kwan, 1999); write the three constraints as parameters one by one: capability (car
  ownership, ability to walk), coupling (school runs, shift work), authority (opening hours, access rules)
  (Hägerstrand, 1970). [Experience]
- Report distributions disaggregated by group, not only means [Experience].
- Remote activities (online work, shopping) are not in the original framework and require extension
  (Hägerstrand, 1970).
- Algorithms: prism computation on networks (Miller, 1991); unified definitions for continuous / discrete and
  planar / network settings (Miller, 2005).

**The user wants to model flows between places (an OD matrix)**
- Baseline: the radiation model, zero parameters, only a population distribution (Simini et al., 2012).
- To explain distance, income, or transport cost → a gravity model or an extended radiation model; note the
  original radiation model contains none of these factors (Simini et al., 2012).
- Local validation: the radiation model was validated on U.S. data (Simini et al., 2012); refit the gravity
  model's decay parameter.
- For the urban computing view that "relations are more fundamental than locations" (Batty, 2013); on deep
  models and data splits see `spatiotemporal-urban-computing.md`.

**The user has mobile phone / GPS trajectories**
- Discuss privacy first (de Montjoye et al., 2013); for protection frameworks see
  `ethics-privacy-critical-gis.md`.
- Stay point extraction → pattern mining / classification / anomaly detection (Zheng, 2015); report the
  thresholds [Experience].
- Describe the sample: carrier share, time window, positioning method (cell tower / GPS), spatial
  granularity; limit conclusions to the population the sample covers (Song et al., 2010; González et al.,
  2008; Barbosa et al., 2018).
- To predict individual locations: set expectations at the "population statistical upper bound of about 93%"
  and do not promise individual-level accuracy (Song et al., 2010).
- Baseline for individual mobility: the exploration–preferential return model (González et al., 2008;
  Barbosa et al., 2018).
- Fusing multi-source data (trajectories + POI + environment) is a hard problem in urban computing (Zheng et
  al., 2014); regional function discovery uses POI + human flows (Yuan et al., 2012).

**The user wants to discuss accessibility / mobility inequity**
- Individual space-time measures reveal differences invisible to zonal indicators (Kwan, 1999); feminist
  visualization is a methodology for using GIS to represent individual, everyday, embodied experience (Kwan,
  2002).
- The source of gaps is often time constraints rather than distance [Experience].

## Common misconceptions

| Common claim | Disciplinary view | Basis |
|---|---|---|
| Accessibility is a distance or an isochrone | Determined by four components—land use, transport, time, and the individual; individual space-time constraints reveal a different picture | (Geurs & van Wee, 2004; Kwan, 1999) |
| Average accessibility represents everyone | Activity is subject to three classes of constraints, and feasible paths differ by person | (Hägerstrand, 1970; Kwan, 1999) |
| Human movement is random and unpredictable | Individual mobility is highly regular and more predictable than a random walk | (Song et al., 2010; González et al., 2008) |
| 93% predictability means we can predict where each person is | It is a population-level statistical upper bound, not individual-level accuracy | (Song et al., 2010) |
| Average trip distance describes the typical individual | Distances are heavy-tailed and individuals highly heterogeneous | (González et al., 2008; Barbosa et al., 2018) |
| The gravity model is the default choice for a flow baseline | The radiation model has zero parameters and fits U.S. commuting and migration data better | (Simini et al., 2012) |
| Mobile phone data are a representative sample of the population | Single carrier, cell-tower positioning, with sampling and measurement bias | (Song et al., 2010; González et al., 2008; Barbosa et al., 2018) |
| Once trajectories are anonymized they can be shared | Four spatiotemporal points uniquely identify 95% of individuals | (de Montjoye et al., 2013) |
| Time geography is only conceptual and cannot be computed | It has been operationalized as prism algorithms in GIS and a measure-theoretic framework | (Miller, 1991; Miller, 2005) |

## Controversies and frontier

- **The accessibility indicator debate**: there is no single correct indicator; the choice depends on the
  assessment purpose (Geurs & van Wee, 2004). Hansen (1959)'s gravity-type potential has been extensively
  revised by later urban economics and transport models; cite it for the origin of the concept, not as a
  recommendation of this particular form.
- **What the predictability ceiling means** (open question): Song et al. (2010)'s 93% is an
  information-theoretic upper bound, not the accuracy any model actually achieves, and whether it applies to
  other populations and sensors is undetermined.
- **Radiation model or gravity model**: the radiation model has many later extensions, and the original
  contains no explicit distance decay, income, or transport cost (Simini et al., 2012). When explaining
  rather than merely predicting flows, extended models are more suitable; when only a baseline is needed,
  the original suffices.
- **The tension between individual space-time analysis and privacy** (value judgment): individual
  space-time measures that best reveal inequity (Kwan, 1999) also most expose individuals (de Montjoye et
  al., 2013); the literature can only supply trade-offs; see `ethics-privacy-critical-gis.md`.
- **Extending time geography in the ICT era**: the original framework has no virtual co-presence
  (Hägerstrand, 1970); how remote activities enter the prism is later work not covered by the reference
  list.
- **Taxonomies of movement patterns**: Zheng (2015) classifies by task (pattern mining, classification,
  anomaly detection, sequential patterns); for a framework classified by the movement pattern itself (stays,
  co-travel, detours, etc.) see Dodge et al. (2008); for a taxonomy that fixes the analytical question before
  choosing methods see Andrienko et al. (2011).

## Citation boundaries

- Hägerstrand (1970): a conceptual framework rather than a quantitative model; ICT was not considered at the
  time; key points from general knowledge, full text not checked.
- Hansen (1959): both concept and empirics are fairly rough and have been extensively revised since; key
  points from general knowledge, full text not checked.
- Kwan (1999): a single-city, single-year sample; cannot be extrapolated directly to other cultural and
  transport settings.
- Miller (1991): assumes fixed travel times and a known network; does not address real-time traffic or
  individual preferences. Miller (2005): a theoretical paper, not tied to a specific software implementation.
- Song et al. (2010): a population-level statistical upper bound; cell-tower-level mobile phone records, not
  necessarily applicable to other populations and sensors.
- González et al. (2008): mobile phone data from a single carrier; distances estimated from cell tower
  locations.
- Simini et al. (2012): no explicit distance decay, income differences, or transport costs; validation on
  U.S. data.
- Barbosa et al. (2018): a review; the underlying data mostly come from mobile phone and GPS records, with
  sampling and measurement bias.
- Zheng (2015): the review stops at 2015 and covers deep sequence models only partially.
- de Montjoye et al. (2013): based on mobile phone data from a single country; the "four points" depend on
  the dataset's spatiotemporal resolution.
