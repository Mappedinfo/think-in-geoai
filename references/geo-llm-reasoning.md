# Geospatial LLMs and reasoning: Do LLMs understand geography, and can they do geographic tasks?

Answers the question "do large language models understand geography, can they do spatial reasoning, when are
they worth using for geographic tasks, and how should they be evaluated?" Read this when the user asks
"can GPT answer geography questions", "can an LLM do site selection / spatial queries / map question
answering", "are GeoLLM and GeoChat reliable", or "how are geographic benchmarks evaluated". Definitions of
GeoAI and "spatially explicit" are in `giscience-foundations.md`; remote sensing foundation models and
GEO-Bench are in `remote-sensing-foundation-models.md`; position encoding is also in that file.

## Core views

1. **The criterion for GeoAI is "spatially explicit": feeding geographic text to a general-purpose model does
   not make it GeoAI.** Janowicz et al. (2020) define GeoAI as spatially explicit AI technology: the model
   must explicitly embody spatial dependence, spatial heterogeneity, and scale in its problem definition and
   structure, rather than passing spatial data to an off-the-shelf model as an ordinary table; the article
   also discusses challenges such as interpretability and data bias. Li (2020) positions GeoAI as an emerging
   spatial analysis framework for data-intensive GIScience, using machine learning and high-performance
   computing for scalable processing and intelligent analysis of geographic big data, and proposes two
   methodological threads—data-driven and knowledge-driven—arguing they should be combined. Both are
   programmatic papers with no empirical work. Implication: when using an LLM for a geographic task, first
   ask whether it handles dependence, heterogeneity, and scale, or is merely "NLP with place names"
   [Experience].

2. **"LLMs understand geography" must be split into four capabilities: place-name memory, textual geographic
   semantics, geometric/topological reasoning, and subjective geographic judgment—with different evidence for
   each.** Bhandari et al. (2023) test autoregressive LLMs' geographic abilities in three ways: probing the
   geographic coordinates they memorize, testing geographic awareness with geographic prepositions, and using
   multidimensional scaling to test spatial reasoning about location from inter-city distances; the
   conclusion is that combining geographic information in text into usable geographic knowledge requires not
   only larger models but "smarter" ones. Mai et al. (2024), a vision paper, evaluate existing foundation
   models on seven geospatial tasks: on text-only tasks (toponym recognition, location description
   recognition, time-series prediction, etc.) general LLMs in zero-/few-shot settings surpass specially
   trained models; on tasks involving multiple data modalities (e.g., POIs, rasters) they fall clearly short,
   which the authors use to argue for geospatial multimodal foundation models. Implication: text tasks,
   multimodal tasks, and reasoning tasks must be assessed separately; conclusions cannot be extrapolated
   across them.

3. **LLMs contain linear representations of space and time internally, but "having a representation" does not
   mean "reasoning reliably".** Gurnee & Tegmark (2023) analyze the internal representations of Llama-2 models
   and find that they learn linear representations of real-world space and time: across three spatial scales
   (world, United States, New York City) and three temporal datasets, the latitude and longitude of places
   and the time of events can be linearly decoded; these representations are robust to prompt changes and
   consistent across entity types, and there are "space neurons" that separately encode spatial coordinates.
   Boundaries: the analysis is limited to the Llama-2 family and linear probing methods and is registered by
   arXiv version; having linear representations does not mean the model can reliably perform spatial
   reasoning.

4. **Geometric and topological reasoning is far from reliable: identifying the topological relation between
   two geometries has accuracy barely above 0.6.** Ji et al. (2025) feed geometries to models in WKT
   representation and compare three approaches—geometry embeddings, prompt engineering, and everyday
   language: average accuracy for identifying the topological relation between two geometries is just over
   0.6, with GPT-4 few-shot prompting highest at about 0.66. Boundaries: limited to the topological relation
   recognition task and specific model versions; cannot be generalized to an assessment of all spatial
   reasoning abilities. Mechanism: topological relations have formal standard frameworks (Egenhofer &
   Franzosa, 1991; Randell et al., 1992), and the model must recover these relations from coordinate text
   rather than call a geometry engine. Implication: leave spatial queries, overlay analysis, and topological
   judgments to GIS or formal reasoners; the LLM translates natural language into their inputs [Experience].

5. **LLMs carry systematic geographic bias: they can rank, but they give lower scores to areas with worse
   socioeconomic conditions.** Manvi et al. (2024) define geographic bias as systematic error by LLMs in
   geospatial prediction: models can produce zero-shot geographic ratings strongly monotonically correlated
   with ground truth (Spearman correlation up to about 0.89), yet on subjective topics such as appeal,
   morality, and intelligence they systematically rate areas with poorer socioeconomic conditions (e.g., most
   of Africa) lower; the authors propose a bias score to quantify this, and the degree of bias differs
   markedly across models. Boundaries: the evaluation is based on model rating outputs and reflects biases in
   the training corpus; the definition of the bias score embeds the authors' normative judgments. Implication:
   when an LLM scores, ranks, or recommends places, bias enters decisions; conduct geographic fairness audits
   [Experience].

6. **LLMs can act as an intermediary to "ask out" geographic knowledge, but only if given location
   context—and they may merely have memorized statistics.** Manvi et al. (2023)'s GeoLLM shows that LLMs
   contain knowledge usable for geographic prediction: asking with latitude and longitude alone works poorly,
   but adding auxiliary geographic information such as nearby OpenStreetMap points of interest to the prompt
   and letting the LLM generate descriptions from which features are extracted enables prediction of
   population density, economic livelihoods, and other indicators, improving on nearest-neighbor and
   prompt-only baselines by about 70% and matching or exceeding satellite-imagery-based methods. Boundaries:
   registered by arXiv version (ICLR 2024); the LLM may "remember" statistics in its training data, so
   evaluation is not fully independent; it cannot replace field data as an independent measurement.
   Practical implication: put place names, POIs, and neighborhood descriptions in the prompt, not bare
   coordinates; treat outputs as auxiliary signals, not measurements.

7. **Vision–language models for remote sensing imagery need domain fine-tuning; general VLMs give
   inaccurate or fabricated answers.** Kuckreja et al. (2024)'s GeoChat notes that general VLMs give
   inaccurate or fabricated answers on remote sensing imagery; the authors fine-tune the LLaVA architecture
   on a self-generated multi-task remote sensing instruction dataset so the model can hold image-level and
   region-level conversations, do scene understanding and visual question answering, and localize objects
   with spatial coordinates in its answers. Boundaries: built on the LLaVA architecture and limited
   high-resolution optical imagery; does not support multispectral, SAR, or multi-temporal data. This aligns
   with Mai et al. (2024)'s multimodal conclusion: for tasks involving rasters, general foundation models are
   insufficient.

8. **The capability base of LLMs is the Transformer and scale, not geographic expertise; geographic
   applications must add spatial structure themselves.** Vaswani et al. (2017)'s Transformer models
   dependencies between arbitrary positions in a sequence purely with scaled dot-product attention and
   multi-head attention, discarding recurrence and convolution and pairing with positional encoding,
   allowing highly parallel training; it became the underlying architecture for later language models, vision
   Transformers, and remote sensing / geospatial foundation models. But it has no special structure for
   spatial data (e.g., spherical geometry, multiple scales); geographic applications need dedicated
   positional encodings and multimodal fusion. Brown et al. (2020) show that very large language models
   complete translation, question answering, and other tasks through in-context learning without fine-tuning,
   with performance improving steadily with scale and some tasks approaching fine-tuned models; complex
   reasoning tasks remain weak, and the model is not open-sourced so results are hard to reproduce
   independently. Implication: general LLMs' geographic knowledge comes from training corpora and scale; for
   spatial computation they need a GIS or specialized spatial representations attached (Janowicz et al.,
   2020; Mai et al., 2020).

9. **The geographic tasks for which LLMs are suited are text understanding and interaction, not measurement
   and computation.** Putting it together: on text-only geographic tasks general LLMs in zero-/few-shot
   settings can surpass specialized models (Mai et al., 2024); but topological reasoning is weak (Ji et al.,
   2025), memorizing coordinates is not reasoning (Bhandari et al., 2023), subjective ratings carry geographic
   bias (Manvi et al., 2024), and remote sensing imagery needs domain fine-tuning (Kuckreja et al., 2024).
   Implication: give "translating needs, extracting place names and location descriptions, generating
   explanations" to the LLM, and "measurement, geometric computation, topological judgment, spatial
   optimization" to GIS or specialized models [Experience].

## How to use this when giving advice

**Deciding whether an LLM can do this geographic task**
- Text extraction / understanding (toponym recognition, location descriptions, text question answering) → try
  a general LLM first; zero-/few-shot is often enough (Mai et al., 2024).
- Geometry / topology / overlay / distance → do not have the LLM compute it directly (Ji et al., 2025); use
  GIS or formal relation systems (Egenhofer & Franzosa, 1991; Randell et al., 1992), with the LLM only
  translating natural language into queries [Experience].
- Predicting population, economic, and similar indicators → put context such as nearby POIs and place names
  in the prompt (Manvi et al., 2023); treat output as an auxiliary signal, not an independent measurement.
- Scoring, ranking, or recommending places → expect systematic geographic bias (Manvi et al., 2024); run a
  bias audit.
- Reading remote sensing imagery / maps → use a domain-fine-tuned vision–language model (Kuckreja et al.,
  2024); general VLMs are unreliable, and multispectral, SAR, and multi-temporal data are not supported.
- Multimodal geographic tasks (POI + raster) → general foundation models fall clearly short; dedicated
  multimodal geospatial foundation models are needed (Mai et al., 2024).

**How to write the prompt**
- Give context rather than bare coordinates: place names, nearby POIs, location descriptions (Manvi et al.,
  2023).
- Represent geometries explicitly (e.g., WKT), compare prompting approaches and report them; expect
  topological accuracy around 0.6—do not trust mental computation (Ji et al., 2025).
- Few-shot prompting may help, but the gain varies by task and model (Brown et al., 2020; Ji et al., 2025).
- Have the model call GIS / computation tools to compute, rather than output coordinates or topological
  relation results directly [Experience].

**Evaluating geographic LLMs**
- Evaluate by capability dimension: coordinate memory, geographic prepositions, distance-based reasoning
  (Bhandari et al., 2023); internal spatial representations (Gurnee & Tegmark, 2023); topological relation
  recognition (Ji et al., 2025); remote sensing question answering (Kuckreja et al., 2024); subjective rating
  bias (Manvi et al., 2024).
- Report model name, version, and evaluation date—conclusions change as models are updated (Bhandari et al.,
  2023; Mai et al., 2024).
- Report text tasks and multimodal tasks separately (Mai et al., 2024).
- Check whether the evaluation is independent: LLMs may remember statistics from training data (Manvi et
  al., 2023).
- Compare remote sensing foundation models with GEO-Bench, but it is a classification / segmentation
  benchmark, not an LLM geographic reasoning benchmark (Lacoste et al., 2023).

**Building a geospatial LLM / application**
- The goal is to be spatially explicit: handle spatial dependence, heterogeneity, and scale (Janowicz et al.,
  2020; Li, 2020).
- Represent location with multi-scale positional encoding (Mai et al., 2020; Mai et al., 2022); for how, see
  `remote-sensing-foundation-models.md`.
- Fine-tune in the domain first for remote sensing image question answering (Kuckreja et al., 2024).
- For multimodal geographic tasks, general models are not enough; domain foundation models are needed (Mai
  et al., 2024).

**Reviewing a paper / demo**
- Check which capability it tests, the model version, and the prompt format (Bhandari et al., 2023; Ji et
  al., 2025).
- Check whether "remembering place names" is being passed off as "can do spatial reasoning" (Gurnee &
  Tegmark, 2023; Bhandari et al., 2023).
- Check geographic bias and evaluation independence (Manvi et al., 2023; Manvi et al., 2024).
- Check whether remote sensing imagery is treated as natural images (Kuckreja et al., 2024; Rolf et al.,
  2024).

## Common misconceptions

| Common claim | Disciplinary view | Basis |
|---|---|---|
| LLMs know many place names, so they understand geography | Place-name memory, textual geographic semantics, and spatial reasoning are different abilities; topological recognition is barely above 0.6 | (Bhandari et al., 2023; Ji et al., 2025) |
| If latitude and longitude can be decoded inside the model, it can locate and reason reliably | Linear representations are not reliable reasoning; probing is limited to Llama-2 | (Gurnee & Tegmark, 2023; Ji et al., 2025) |
| General LLMs can replace GIS for spatial analysis | Topological / geometric reasoning is far from reliable; leave computation to formal relations and GIS | (Ji et al., 2025; Egenhofer & Franzosa, 1991) |
| Handing latitude and longitude directly to an LLM enables geographic prediction | Asking directly works poorly; add auxiliary information such as nearby POIs | (Manvi et al., 2023) |
| LLM geographic ratings are neutral and objective | Subjective topics show systematic geographic bias | (Manvi et al., 2024) |
| LLM outputs are independent measurements | The model may remember statistics from its training data; they cannot replace field data | (Manvi et al., 2023) |
| General VLMs can read remote sensing imagery | They are inaccurate or fabricate; remote sensing instruction tuning is needed, and multispectral / SAR / multi-temporal data are not supported | (Kuckreja et al., 2024) |
| Specialized models always beat general LLMs on text-only geographic tasks | General models in zero-/few-shot settings can surpass specialized models; multimodal tasks fall clearly short | (Mai et al., 2024) |
| LLMs' geographic ability comes from dedicated training in geographic knowledge | The base is the Transformer and scale-driven few-shot ability, with no special structure for spatial data | (Vaswani et al., 2017; Brown et al., 2020) |
| Benchmark scores can be compared directly | Model versions, prompt formats, and task definitions differ; conclusions change as models are updated | (Bhandari et al., 2023; Ji et al., 2025) |

## Controversies and frontier

- **Do LLMs have "spatial understanding"?** (frontier, preliminary evidence): Gurnee & Tegmark (2023) find
  linearly decodable spatial / temporal representations inside Llama-2; Bhandari et al. (2023) and Ji et al.
  (2025) show limited task performance. The two do not contradict: having a representation is not reliable
  reasoning; conclusions change with model version.
- **Geospatial foundation models** (frontier): Mai et al. (2024) argue for geospatial multimodal foundation
  models; evaluation tasks are limited, and conclusions change as foundation models iterate rapidly.
- **Extracting geographic knowledge from LLMs** (frontier): adding auxiliary geographic information to the
  GeoLLM prompt can extract knowledge (Manvi et al., 2023); but the LLM may remember statistics from
  training data, so the evaluation is not fully independent and cannot be treated as an independent
  measurement.
- **Geographic bias** (frontier): the bias score of Manvi et al. (2024) is a normative metric defined by the
  authors; differences across models are marked, and whether bias disappears with alignment and fine-tuning
  is still unknown.
- **Remote sensing vision–language models** (frontier, preliminary): GeoChat can hold image-level and
  region-level conversations and localize objects with coordinates (Kuckreja et al., 2024), but supports
  only limited high-resolution optical imagery and not multispectral, SAR, or multi-temporal data.
- **Benchmarks**: GEO-Bench is a remote sensing classification / segmentation benchmark (Lacoste et al.,
  2023), not an LLM geographic reasoning benchmark; there is not yet a widely accepted, unified LLM
  geographic reasoning benchmark in the list.

## Citation boundaries

- Janowicz et al. (2020), Li (2020): programmatic / overview papers that set an agenda rather than provide
  empirical evidence; do not cite them to show that one method is better.
- Bhandari et al. (2023): a short experimental paper with prompt-based evaluation; conclusions change as
  models are updated.
- Gurnee & Tegmark (2023): registered by arXiv version; analysis limited to the Llama-2 family and linear
  probes; linear representations do not equal reliable reasoning.
- Ji et al. (2025): limited to the topological relation recognition task and specific model versions; cannot
  be generalized to all spatial reasoning abilities.
- Manvi et al. (2023): registered by arXiv version (ICLR 2024); LLMs may remember statistics from training
  data, so the evaluation is not fully independent.
- Manvi et al. (2024): the evaluation is based on rating outputs and reflects training-corpus bias; the bias
  score definition embeds normative judgments.
- Kuckreja et al. (2024): based on the LLaVA architecture and limited high-resolution optical imagery; does
  not support multispectral, SAR, or multi-temporal data.
- Mai et al. (2024): a vision paper with limited evaluation tasks; conclusions change as foundation models
  iterate rapidly.
- Brown et al. (2020): complex reasoning tasks remain weak; the model is not open-sourced, so results are hard
  to reproduce independently; key points are from general knowledge, full text not checked.
- Vaswani et al. (2017): designed for machine translation, with no special structure for spatial data
  (spherical geometry, multiple scales).
- Mai et al. (2020): the multi-scale advantage is verified only on two downstream tasks; Mai et al. (2022):
  the review stops around 2021.
