# Volunteered data and geographic knowledge: Whether OSM / VGI is usable and how to align geographic concepts

Answers the question "whether OSM / VGI is trustworthy, how to assess its quality, how to use it, and how
geographic data from different sources can be aligned semantically." Read this when the user asks about
volunteered data quality, OSM coverage and bias, OSMnx, geographic ontologies and semantic interoperability,
or knowledge graphs. General accuracy assessment and error propagation are in
`spatial-statistics-uncertainty.md`; privacy and ethics of location data are in
`ethics-privacy-critical-gis.md`.

## Core views

1. **VGI's value and its problems have the same source: local knowledge, currency, and coverage come from
   volunteers, and so do uneven coverage and uneven quality.** Goodchild (2007) proposes "citizens as
   sensors": ordinary people, using devices with GPS and network connections, spontaneously create, assemble,
   and disseminate geographic information (volunteered geographic information, VGI)—a major shift away from
   authoritative agencies' monopoly on geographic information production; it brings local knowledge,
   currency, and broad coverage, along with quality, uneven coverage, and institutional challenges. This is a
   programmatic commentary with no empirical quality assessment; for empirical work see Haklay (2010) and
   Girres & Touya (2010). Implication: the first question when using volunteered data is not "is it
   accurate", but "who made it, under what incentives, and when".

2. **The main error in OSM is "not mapped", not "mapped wrong": positional accuracy can be decent while
   completeness can be poor.** Haklay (2010) compares OSM with Ordnance Survey data in England: positional
   accuracy is relatively high (about 6 m mean difference from OS records), about 80% of motorway objects
   coincide, but completeness differs greatly—over the four years studied OSM covered only about 29% of
   England, with cities far better than rural areas. Girres & Touya (2010)'s extrinsic evaluation of OSM in
   France reaches the same kind of conclusion: geometric accuracy is acceptable, while completeness and
   attribute quality vary greatly by region and feature type. Implication: high positional accuracy does not
   imply high completeness; in analyses sensitive to completeness (emergency response, service coverage,
   accessibility), missing objects are treated as "nonexistent". Strength of evidence: both are empirical
   studies from around 2008–2010; OSM has improved substantially since, so the numbers from those years
   cannot be taken as today's status.
   **China is no different:** Zheng & Zheng (2014) provide the first assessment of OSM in China (using Baidu
   Maps as reference): in 2011–2013, more than 94% of the country consisted of "incomplete areas" with few or
   no features, only cities such as Beijing and Shanghai were relatively complete, and about 71% of OSM data
   was sparser than Baidu; road network density is likewise higher in the east and lower in the west (Zhang
   et al., 2015); a multi-scale assessment for 2014–2020 shows significant provincial and city-level
   differences in OSM quality, with road-length completeness and attribute completeness of road names and POI
   names included among the evaluation indicators (Han et al., 2025). Implication: when using OSM for road
   network or POI analysis in China, first check coverage and attribute completeness by city and feature
   type; do not assume "the city is complete". Strength of evidence: the national proportions come from
   2011–2013 and are outdated; later studies still show clear regional differences, but today's gaps must be
   re-evaluated with current data.

3. **Quality can be assessed without reference data, but only through indirect proxies; quality is
   multidimensional, and there are three paths.** Barron et al. (2014) propose an "intrinsic quality"
   assessment framework that does not depend on reference datasets: using only OSM's own history (version
   count, number of edits, number of contributors, tag completeness, etc.), they construct more than 25
   methods and indicators to make approximate judgments for any region when no authoritative data are
   available for comparison. Goodchild & Li (2012) follow the quality dimensions of official geographic
   information (positional accuracy, attribute accuracy, completeness, logical consistency, currency) and
   give three assurance paths: comparison with authoritative data, peer review and reputation in the
   contributor community, and inference from contributor behavior patterns. Boundaries: the relationship
   between intrinsic indicators and actual error needs validation, and the framework targets OSM's data
   model; the three paths are a conceptual discussion and do not say which is best.

4. **OSM can be used as research data, but "download—project—topology-correct—simplify" is part of the
   analysis, not preprocessing.** Boeing (2017)'s OSMnx makes large-scale, reproducible street network
   research easy: download the street network of any region (plus buildings and points of interest) from
   OpenStreetMap, project and topology-correct it into a graph model, simplify the network, compute
   morphological indicators such as intersection density, block length, and orientation entropy, and visualize
   them. Boundaries: results depend on OSM data quality and on network simplification settings, and
   simplification changes some statistics. Practice: record the download date and OSM snapshot, projection
   and simplification parameters; morphological indicators under different simplifications are not
   comparable. When treating the city as a network, form and size arise from interactions, and distance and
   accessibility must be defined around connectivity (Batty, 2013).

5. **An ontology is "an explicit specification of a conceptualization", not a data dictionary; the object of
   geographic semantics is the concept in people's heads, not the data themselves.** Gruber (1993) gives the
   classic definition of an ontology—an explicit specification of a conceptualization—and argues for
   designing ontologies in a way independent of representation language, then translating them into
   implementation languages such as Ontolingua or first-order logic; this is the methodological basis for
   later geographic ontology and geographic semantics research (aimed at general knowledge engineering, not
   geographic specifics). Kuhn (2005) splits geospatial semantics into three questions: why (different
   disciplines and communities understand the same geographic concept differently, requiring semantic
   interoperability), about what (the object of semantics is the conceptualization in people's heads, not the
   data themselves), and how (through ontologies, concept systems, and links to natural language).
   Implication: there is no "naturally correct" land-cover category; stating definitions and applicability
   boundaries is prerequisite work for integration. Strength of evidence: conceptual review, with no
   operational engineering standards.

6. **Most semantic interoperability work is at the conceptual layer, not the format layer: matching
   coordinates does not mean matching concepts.** Fonseca et al. (2002)'s ontology-driven GIS architecture
   (ODGIS) treats ontologies as system components alongside databases: ontologies at different levels and in
   different domains each describe the conceptualization of a type of information community, users can browse
   ontologies to learn what knowledge is in the system, and geographic information from different sources
   (e.g., remote sensing imagery and vector GIS data) is integrated at the semantic level on that basis,
   without depending on a specific representation. Boundaries: this is an architectural proposal with limited
   implementation cases and no machine learning. Practice: when two layers do not overlay, first check same
   name/different meaning and different name/same meaning, then check projection; for conceptual alignment
   use Kuhn (2012)'s core concepts (location, neighborhood, field, object, network, event, scale, granularity,
   accuracy) as shared vocabulary. OSM is object-view data; before integrating it with raster field data,
   define the object-to-field conversion rules, because the two ontologies cannot be reduced to each other
   (Couclelis, 1992).

7. **Volunteered mapping does not escape the old problems of participatory GIS: who maps, who is mapped, who
   is excluded.** Goodchild (2007) describes VGI as a shift away from authoritative production, but the shift
   does not automatically bring representativeness: Haklay (2010)'s urban–rural coverage gap is direct
   evidence of "who is not mapped". The participatory GIS literature long ago pointed out that who defines
   participation, and unequal technical barriers and knowledge, determine who can influence the map (Sieber,
   2006; Elwood, 2006); maps have never been neutral—they reflect and produce power relations (Crampton &
   Krygier, 2006). Implication: when using OSM for resource allocation or service coverage analysis, discuss
   "the needs that are not mapped" separately; the reference list has no empirical study specifically on OSM
   socioeconomic bias, and the urban–rural coverage gradient is the closest evidence.

8. **Currency is part of quality and part of research design: OSM is a changing database, and time-series and
   comparative studies must use timestamped snapshots or version history.** Goodchild & Li (2012) list
   currency as one dimension of quality; Barron et al. (2014)'s intrinsic assessment is built precisely on
   OSM's version history; every download with Boeing (2017) retrieves current data. Implication: state the
   data acquisition date and snapshot or history file in the report; data downloaded at two different times
   cannot be treated as the same dataset for direct comparison [Experience].

## How to use this when giving advice

**When the user asks "can OSM / VGI data be used"**
- Define feature type, region, and purpose first: completeness varies greatly by region and feature type
  (Haklay, 2010; Girres & Touya, 2010).
- With authoritative data → do an extrinsic comparison: positional accuracy, attribute accuracy, completeness,
  logical consistency, and currency, item by item (Goodchild & Li, 2012); also verify the reference data's own
  year and error.
- Without authoritative data → use intrinsic indicators as quality proxies: version count, number of edits,
  number of contributors, tag completeness (Barron et al., 2014); then look at contributor behavior and
  community reputation (Goodchild & Li, 2012).
- Record the OSM snapshot date or data version; OSM keeps changing, and two datasets downloaded at different
  times are not comparable [Experience].
- For completeness-sensitive questions (emergency response, service coverage, accessibility), first check "is
  what is missing exactly what you care about", and if necessary add a sample survey [Experience].
- Do not use OSM as authoritative data: its value is local knowledge, currency, and coverage; its limits are
  quality and uneven coverage (Goodchild, 2007).
- China: OSM road networks and POIs are likewise incomplete, with clear differences in coverage and attribute
  completeness across provinces and cities—verify by target city and feature type first (Zheng & Zheng, 2014;
  Zhang et al., 2015; Han et al., 2025).

**When the user wants road network / urban morphology analysis**
- Workflow: OSMnx download → project → topology-correct to graph → simplify → morphological indicators
  (Boeing, 2017).
- State simplification parameters; intersection density, block length, and orientation entropy are sensitive
  to simplification settings (Boeing, 2017).
- Within one study, use the same boundary definition and simplification rules for all cities [Experience];
  interpret routes, connectivity, and centrality from the "city as network" perspective (Batty, 2013).
- Chinese cities: OSM road networks are higher in the east and lower in the west; before downloading with
  OSMnx, check the target city's road completeness and name attributes (Zhang et al., 2015; Han et al.,
  2025).

**When the user wants to integrate multi-source geographic data / build an ontology or knowledge graph**
- First list the concept inventory: location, neighborhood, field / object, network, event, scale,
  granularity, accuracy (Kuhn, 2012).
- Write definitions and mappings: an ontology is an explicit specification of a conceptualization and must be
  independent of implementation language (Gruber, 1993); design the ontology as a system component (Fonseca
  et al., 2002).
- Check semantics first (same name/different meaning, different name/same meaning), then geometry and
  projection (Kuhn, 2005; Fonseca et al., 2002).
- Object vs field: define conversion rules before integrating OSM objects with raster fields (Couclelis,
  1992).
- Knowledge graphs: entities and relations must be traceable to source, version, and time [Experience]; the
  reference list has no dedicated geographic knowledge graph paper, so relevant judgments can only draw on
  ontology and semantic interoperability literature (Fonseca et al., 2002; Kuhn, 2005).

**When the user asks "does OSM have bias / who is not mapped"**
- The urban–rural coverage gradient is the hardest evidence (Haklay, 2010); completeness and attribute quality
  also vary by feature type (Girres & Touya, 2010).
- Participation and exclusion are old topics of participatory GIS: who defines participation and who is
  excluded (Sieber, 2006; Elwood, 2006); maps are not neutral tools (Crampton & Krygier, 2006). Dedicated
  empirical evidence on socioeconomic bias is not in the reference list; do not draw conclusions on behalf of
  the literature.

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| OSM is free, so it can serve as authoritative data | Its value is local knowledge and currency; quality and coverage must be assessed dimension by dimension | (Goodchild, 2007; Haklay, 2010) |
| OSM positional accuracy is decent, so its data quality is good | Completeness is another dimension; the main error is "not mapped" | (Haklay, 2010; Girres & Touya, 2010) |
| If a place is not mapped, it is not there | Coverage is not random, and cities are far better than rural areas; absence gets counted as nonexistence | (Haklay, 2010) |
| China's OSM road networks and POIs should be fairly complete | Likewise incomplete with large regional differences: most of the country was once rated "incomplete areas", and road networks are higher in the east and lower in the west | (Zheng & Zheng, 2014; Zhang et al., 2015; Han et al., 2025) |
| Without reference data, VGI quality cannot be assessed | Intrinsic quality can be assessed from the data's own history, but only as an indirect proxy | (Barron et al., 2014) |
| VGI quality assessment means comparing with official data | There are also two other paths, community reputation and inference from contributor behavior; official data have errors too | (Goodchild & Li, 2012) |
| A 2010 comparison shows OSM is still unusable today | Empirical numbers have a shelf life; OSM has improved substantially since | (Haklay, 2010; Girres & Touya, 2010) |
| An ontology is a data dictionary / classification system | An ontology is an explicit specification of a conceptualization, independent of representation | (Gruber, 1993) |
| Two layers that do not overlay have a projection problem | Check semantics first: same name/different meaning, different name/same meaning | (Fonseca et al., 2002; Kuhn, 2005) |
| The road network downloaded by OSMnx is the object of analysis | Simplification changes statistics; snapshots and parameters must be recorded | (Boeing, 2017) |
| VGI is just free data with no other value | It brings local knowledge, currency, and coverage that authoritative data lack | (Goodchild, 2007) |

## Controversies and frontier

- **Is OSM quality already "good enough"**: there is no unified answer; it depends on feature type, region,
  and use. The numbers of Haklay (2010) and Girres & Touya (2010) come from around 2008–2010, and OSM has
  improved substantially since; when using old numbers to judge today, state their year.
- **Can intrinsic quality indicators replace extrinsic assessment**: intrinsic indicators are only indirect
  proxies, and their relationship with true accuracy needs validation (Barron et al., 2014); Goodchild & Li
  (2012)'s three paths are presented side by side with no ranking—in practice two or more are usually used
  together [Experience].
- **VGI coverage bias and socioeconomic bias**: the urban–rural gradient has empirical evidence (Haklay,
  2010); systematic empirical evidence on the socioeconomic dimension is not in this reference list and
  remains an open question; do not draw conclusions on behalf of the literature.
- **Automation of semantic interoperability**: ontology-driven integration (Fonseca et al., 2002) is a 2002
  architectural proposal with limited implementation cases; automatically building geographic ontologies and
  knowledge graphs with machine learning / large models is a future direction not covered by the reference
  list, and the evidence is still preliminary.
- **Do platform data count as VGI**: the reference list's discussion centers on volunteer contributions
  (Goodchild, 2007); data collected by commercial platforms, street view, and so on fall outside this
  framework; see `ethics-privacy-critical-gis.md` for participation and ethics (Sieber, 2006; Elwood, 2006).

## Citation boundaries

- Goodchild (2007): a commentary / programmatic article without empirical quality assessment; cannot be used
  to assert that VGI quality is high or low.
- Haklay (2010): based on English data from around 2008, comparing roads and similar features; "about 6 m",
  "about 80%", and "about 29%" belong only to that time and those features.
- Girres & Touya (2010): French data from around 2009–2010 and OSM at that time; key points from general
  knowledge, full text not checked.
- Zheng & Zheng (2014): data from 2011–2013, reference is Baidu Maps rather than authoritative survey data;
  "94%", "71%", and "66%" belong only to that time and reference and cannot be taken as today's status.
- Zhang et al. (2015): China's OSM road network in May 2014, 340 prefecture-level cities; analyzes density and
  type diversity, not completeness.
- Han et al. (2025): multi-scale quality index for 2014–2020; indicators and weights were constructed by the
  authors; cannot represent today.
- Barron et al. (2014): intrinsic indicators are indirect proxies; the framework targets OSM's data model.
- Goodchild & Li (2012): conceptual discussion; key points from the abstract and general knowledge, full text
  not checked; the three paths are not ranked.
- Boeing (2017): a tool paper; results depend on OSM data quality and network simplification settings.
- Gruber (1993): a general methodology for knowledge engineering, not addressing geographic specifics.
- Kuhn (2005): conceptual review, with no operational engineering standards; key points from general
  knowledge, full text not checked.
- Fonseca et al. (2002): an architectural proposal paper with limited implementation cases and no machine
  learning.
- Kuhn (2012), Couclelis (1992): conceptual frameworks, not definitive ontologies; Couclelis is registered in
  the table as the Springer LNCS conference version.
- Sieber (2006), Elwood (2006), Crampton & Krygier (2006): position / review literature in the participatory
  and critical GIS lineage; see `ethics-privacy-critical-gis.md` for details; Elwood key points from general
  knowledge, full text not checked.
