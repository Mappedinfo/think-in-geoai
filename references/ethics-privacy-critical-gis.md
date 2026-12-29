# Ethics, privacy, and critical GIS: Geographic data are personal data, and maps are not neutral tools

Answers the question "can location data be shared, how should it be protected, and whom do maps and
geographic AI benefit?" Read this when the user wants to share trajectories, publish data with location,
design location-based services, do participatory mapping, or assess the fairness of geographic AI. The
technical details of re-identification are here; regularities of mobility data itself are in
`mobility-trajectory.md`; coverage bias in volunteered data is in `vgi-osm-ontology.md`.

## Core views

1. **De-identification is not anonymization: the uniqueness of trajectories makes "deleting names" fail.**
   de Montjoye et al. (2013) analyzed the mobility metadata of 1.5 million anonymous mobile phone users
   and found that just four spatiotemporal points (at hourly precision) uniquely characterize 95% of
   individuals; because trajectories are highly regular, conventional anonymization such as coarsening or
   hashing coordinates does not reduce re-identification risk, so mobility datasets need new privacy
   frameworks rather than simple de-identification. Rocher et al. (2019) reach the same conclusion from
   the other end: in incomplete data with demographic attributes, 15 attributes uniquely re-identify
   99.98% of Americans, and re-identification risk remains high even when data are heavily incomplete.
   Boundaries: the former is based on data from a single country, and "four points" depends on
   spatiotemporal resolution; the latter targets quasi-identifiers and does not involve trajectory or
   location data.

2. **k-anonymity is a starting point, not an endpoint: it does not withstand homogeneity or
   background-knowledge attacks, and is largely inapplicable to trajectories.** Sweeney (2002)'s model
   uses generalization and suppression so that each record matches at least k−1 others on quasi-identifiers
   (ZIP code, birth date, gender), so no individual can be uniquely identified. The limitations come from
   the model itself: an "anonymous" group in which one column has the same value throughout still leaks
   information, and an attacker who knows enough can locate a person; high-dimensional, sparse trajectories
   can hardly be made to accumulate k identical records along the time dimension. Implication: location
   data need frameworks with provable guarantees, not k-anonymity.

3. **Differential privacy provides provable, composable guarantees; geo-indistinguishability moves it into
   a metric space and targets location specifically.** Dwork & Roth (2014)'s framework adds noise
   calibrated to query sensitivity to the output, so that the presence or absence of any one individual
   barely changes the output distribution; the Laplace mechanism, the exponential mechanism, and
   composition theorems together provide provable, composable guarantees. Andrés et al. (2013)'s
   geo-indistinguishability requires that the ratio of probabilities of the mechanism producing the same
   output at any two locations be bounded by their distance—any place within a radius of a location is
   indistinguishable—protecting precise location without sacrificing coarse regional information.
   Boundaries: Dwork & Roth is a theory textbook, and the privacy budget ε must be chosen with the
   application in mind; geo-indistinguishability protects only the location itself and does not handle the
   time dimension or composition leakage across multiple queries.

4. **The privacy–utility trade-off is a value question, not a technical one; the choice of ε and
   perturbation radius must be stated.** Smaller ε means stronger privacy and less useful results (Dwork &
   Roth, 2014); the privacy parameter and scale of geo-indistinguishability likewise trade off utility
   (Andrés et al., 2013). The literature can only lay out the boundary of the trade-off; where to sit on it
   is for the project and the people being studied to decide. Practical implication: report ε or the
   radius, and say who made that decision.

5. **Geoprivacy is GIScience's own issue and cannot be outsourced to legal counsel.** Keßler & McKenzie
   (2018)'s manifesto argues that location data are highly sensitive and hard to truly anonymize, that
   legal protection and industry practice both lag behind, and that geoprivacy should become a core
   GIScience topic; researchers must take responsibility at every stage—collection, sharing, and use—and
   build privacy protection into GIS education and system design. Boundary: a position article, no specific
   technical solutions. It complements the previous three items—technical literature provides tools, the
   manifesto provides a stance.

6. **Maps and GIS are not neutral tools: what you select, how you classify, and where you draw boundaries
   all shape how the world is understood.** Pickles (1995)'s edited volume laid the foundation of critical
   GIS: GIS is embedded in specific social, political, and economic contexts and is not a neutral tool; its
   objectification, boundaries, and categorization shape the way we understand the world, and it plays a
   role in the military, capital, and governance. Crampton & Krygier (2006) push the same stance into
   cartography: maps reflect and produce knowledge about space, and research must ask who maps, for whom,
   how maps are used, and how mapping relates to the military, surveillance, and capital. Translated to
   GeoAI (this step is an inference): land-cover classes, POI categories, and "poverty" labels are all
   cartographic choices, and training datasets carry these problems into the model. Boundaries: both are
   critical arguments and do not provide specific technical solutions.

7. **Participatory GIS can both empower and create new exclusions, depending on who defines
   "participation".** Sieber (2006) reviews PPGIS and offers a framework: there is both government-led
   institutionalized participation and bottom-up grassroots practice, and the tensions lie in who defines
   participation, who is excluded, asymmetries in technology and knowledge, and whether participation
   actually influences decisions. Elwood (2006) organizes three issues: how participation is defined and
   structured, the effects of technical barriers and knowledge asymmetries, and how PGIS is used to
   reinforce or challenge existing power relations, arguing for placing it back in political and
   institutional context. Boundaries: both end in the mid-2000s, before VGI in the era of crowdsourcing and
   social media.

8. **Critical GIS is not anti-GIS: the same tools can represent the experiences of marginalized groups.**
   Kwan (2002) proposes "feminist visualization" as a response to feminist critiques: there is no need to
   abandon GIS—it can express individual, everyday, embodied spatial experience; she used 3D GIS to combine
   activity diaries with emotions and visualize individuals' activity spaces. Boundary: a methodological
   article with limited case scope, not generalizable as a defense of all GIS practice. Both positions
   stand: maps can serve power and can also represent neglected experiences; the difference lies in how
   they are used.

9. **Algorithmic fairness has a spatial dimension: geographic AI errors and biases are not uniformly
   distributed on the map.** Three evidence chains. Uneven coverage of training data: early comparisons of
   OSM with official data showed cities far better covered than rural areas (Haklay, 2010), VGI itself
   brings challenges of uneven quality and coverage (Goodchild, 2007), and models that depend on them
   perform worse where nothing has been mapped [Experience]. Geographic bias in model outputs: LLMs
   systematically score regions with poorer socioeconomic conditions lower on subjective topics such as
   attractiveness and morality (Manvi et al., 2024). Risk of inferring sensitive attributes: inferring
   neighborhood income and race from cars in street view is a group-level ecological correlation that
   cannot be pushed down to individuals (Gebru et al., 2017). When satellite imagery plus machine learning
   is used for development research, fairness is listed as a challenge requiring careful assessment (Burke
   et al., 2021). Strength of evidence: case studies are preliminary; a systematic spatial fairness
   framework is still forming.

## How to use this when giving advice

**The user wants to share / publish data with location**
- Build a re-identification threat model first: which quasi-identifiers are in the data (timestamps, exact
  coordinates, age, ZIP code), and how unique are they in combination (de Montjoye et al., 2013; Rocher
  et al., 2019).
- Location data → geo-indistinguishability perturbation, choosing the radius by use (Andrés et al., 2013);
  statistical release → differential privacy, report ε (Dwork & Roth, 2014).
- Aggregation is not automatically safe: a fine spatiotemporal bucket may hold only one person; check
  small counts [Experience].
- Do not stop at k-anonymity (Sweeney, 2002).
- Data minimization: collect only the precision and frequency the analysis needs; for repeated queries and
  long-term releases, account for the composition budget (Dwork & Roth, 2014).
- Geo-indistinguishability does not handle the time dimension; multi-day trajectories need extra
  protection (Andrés et al., 2013).

**The user is visualizing trajectories / individual activity spaces**
- Visualizing individual activity spaces—Kwan (2002)'s 3D GIS is the exemplar—can present experience but
  also exposes individuals most; aggregate or perturb before release, and let participants decide how they
  are shown [Experience].
- The home–work pair is the highest-risk pair [Experience].

**The user is doing participatory mapping / PPGIS**
- Four questions (Sieber, 2006): Who defines participation? Who is excluded? How are technology and
  knowledge asymmetries handled? Does participation actually influence decisions?
- Put the project back in institutional and political context, and state clearly who owns the data and
  results (Elwood, 2006).
- VGI in the crowdsourcing era has the same participation questions: who contributes, and who is not
  mapped (Goodchild, 2007; Haklay, 2010).

**The user is building a geographic AI product (classification, mapping, scoring)**
- A classification system is a choice: who defined the classes and which were merged determines what the
  model can "see" (Pickles, 1995).
- Report errors broken down by region in evaluation, especially in areas where training data are sparse
  (Haklay, 2010). [Experience]
- When inferring sensitive attributes such as income or race from imagery or street view, keep conclusions
  at the group level (Gebru et al., 2017); combinations of demographic attributes alone enable
  re-identification (Rocher et al., 2019).
- Do not treat an LLM's geographic score directly as a measure of a region's "attractiveness" or "value"
  (Manvi et al., 2024); for the boundaries of LLM geographic capability see `geo-llm-reasoning.md`.
- When satellite imagery indicators are used in development research, report measurement error and
  fairness (Burke et al., 2021).

**The user needs to write an ethics statement / data management plan**
- Location data are highly sensitive and hard to truly anonymize; state protection measures and where
  responsibility lies in the statement (Keßler & McKenzie, 2018).
- Regulations vary by region, and the reference list does not cover specific laws; verify separately when
  needed [Experience].

## Common misconceptions

| Common claim | How the discipline sees it | Basis |
|---|---|---|
| Deleting names and IDs is anonymization | Four spatiotemporal points uniquely characterize 95% of individuals; combinations of demographic attributes are just as unique | (de Montjoye et al., 2013; Rocher et al., 2019) |
| Coarsening or hashing coordinates is enough | The regularity of trajectories makes coarsening and hashing unable to stop re-identification | (de Montjoye et al., 2013) |
| k-anonymity is sufficient | Does not withstand homogeneity or background-knowledge attacks; largely inapplicable to trajectories | (Sweeney, 2002) |
| Differential privacy is just adding arbitrary noise | Noise must be calibrated to sensitivity for provable, composable guarantees; ε is a trade-off | (Dwork & Roth, 2014) |
| Adding a little random perturbation to location is safe | Guaranteed perturbation comes from geo-indistinguishability; the radius trades off utility | (Andrés et al., 2013) |
| Privacy is a legal matter | Geoprivacy is a core GIScience topic | (Keßler & McKenzie, 2018) |
| Maps are objective and neutral | Map selection, classification, and boundaries shape understanding and are embedded in power relations | (Pickles, 1995; Crampton & Krygier, 2006) |
| Critical GIS is being against GIS | Kwan argues for using GIS to present the experiences of individuals and marginalized groups | (Kwan, 2002) |
| Participatory GIS is inherently democratic | One must ask who defines participation, who is excluded, and whether decisions are influenced | (Sieber, 2006; Elwood, 2006) |
| Model accuracy is global and the same everywhere | Coverage bias makes errors spatially uneven; LLM geographic scores are biased | (Haklay, 2010; Manvi et al., 2024) |

## Controversies and frontier

- **Critical GIS vs. mainstream GIS** (a value judgment): one camp holds that GIS is embedded in power and
  serves the military and capital (Pickles, 1995; Crampton & Krygier, 2006); the other finds ways to
  represent marginalized experience with the same tools (Kwan, 2002). The literature can only offer the
  trade-off.
- **Strength of privacy protection vs. data utility** (a value judgment): the ε of differential privacy and
  the radius of geo-indistinguishability must both be set with the application in mind (Dwork & Roth,
  2014; Andrés et al., 2013); there is no unified standard—report the choice and justify it.
- **The spatial dimension of algorithmic fairness** (frontier, preliminary): coverage bias, geographic
  bias, and sensitive-attribute inference each have case evidence (Haklay, 2010; Manvi et al., 2024; Gebru
  et al., 2017; Burke et al., 2021), but work to combine them into a spatial fairness framework is still
  forming. For assessment, start with what can be done: report errors by region.
- **PPGIS in the crowdsourcing era**: the frameworks of Sieber (2006) and Elwood (2006) predate VGI;
  Goodchild (2007)'s "citizens as sensors" brings new forms of participation and the same uneven
  participation.

## Citation boundaries

- de Montjoye et al. (2013): based on mobile phone data from a single country; "four points" depends on
  the dataset's spatiotemporal resolution.
- Rocher et al. (2019): targets quasi-identifiers in demographic data, not trajectory or location data;
  conclusions depend on the distribution of attributes in the population.
- Sweeney (2002): k-anonymity cannot prevent homogeneity or background-knowledge attacks; largely
  inapplicable to high-dimensional, sparse trajectories.
- Dwork & Roth (2014): a theory textbook; gives no location-specific methods.
- Andrés et al. (2013): protects only the location itself; does not handle the time dimension or
  composition leakage across multiple queries; here the registration record is the ACM CCS 2013 version.
- Pickles (1995): a 1995 edited volume aimed at GIS of the time; evaluating contemporary GeoAI requires
  translation.
- Crampton & Krygier (2006), Elwood (2006), Keßler & McKenzie (2018): position reviews / manifestos, no
  technical solutions; key points from general knowledge, full text not checked.
- Sieber (2006): predates VGI in the crowdsourcing and social media era; the framework is descriptive and
  offers no method for evaluating participation outcomes.
- Kwan (2002): a methodological article with limited case scope; cannot be generalized as a defense of all
  GIS practice.
- Goodchild (2007): a commentary / agenda-setting article, no empirical quality assessment. Haklay (2010):
  based on data from England around 2008, OSM has improved greatly since; the conclusions apply only to
  the features compared, such as roads.
- Manvi et al. (2024): based on model scoring outputs, reflecting biases in the training corpus; the
  definition of bias scores carries normative judgments.
- Gebru et al. (2017): association patterns from US cities; the association between cars and people may
  not apply to other countries and periods; it is an ecological correlation.
- Burke et al. (2021): review / outlook; many applications are still in the research stage and some
  distance from policy use.
