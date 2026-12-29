# Remote sensing and foundation models: How to do deep learning on remote sensing imagery, and whether foundation models are worth using

Answers the question "what architectures to use for remote sensing image classification / segmentation, what
to do when labels are scarce, whether to adopt remote sensing foundation models, and how to compare and
validate them." Read this when the user is doing land cover, semantic segmentation, change detection, or crop
/ flood mapping, or is weighing ImageNet pretraining against remote sensing pretraining. Sampling and error
matrices for accuracy assessment are in `spatial-statistics-uncertainty.md`; general rules for spatial
cross-validation are in `spatial-machine-learning.md`; LLMs reading remote sensing imagery are in
`geo-llm-reasoning.md`.

## Core views

1. **Satellite data are a separate modality in machine learning, not "a natural image with a few more
   channels".** Rolf et al. (2024)'s position is that satellite data are multispectral, multi-temporal, and
   multi-sensor, labels are expensive and biased in distribution, decision settings (agriculture, disasters,
   climate) carry high risk, and copying models, benchmarks, and evaluation methods designed for natural
   images will fail. Zhu et al. (2017)'s review gives the other half of the judgment: with sufficient labeled
   data, deep learning has clear advantages, but remote sensing-specific problems—insufficient labels,
   multiple sensors and scales, large intra-class variation—remain unresolved. ImageNet is a common source
   for remote sensing pretraining and comparison, but it is a database of everyday photos whose class
   distribution and geographic bias do not fit remote sensing (Deng et al., 2009). Strength of evidence: a
   position paper plus a review, not an empirical comparison.

2. **The reliable starting point for pixel-level classification / semantic segmentation is an encoder–decoder
   U-Net-style network.** Ronneberger et al. (2015)'s U-Net consists of a contracting path and a symmetric
   expansive path, concatenating low-level localization features with upsampled high-level semantic features
   through skip connections; it can be trained end-to-end on very few labeled images and is the most commonly
   borrowed base architecture for remote sensing semantic segmentation. Boundary: the original work is 2D
   biomedical image segmentation; applying it directly to remote sensing requires handling multiple bands,
   multiple scales, and large images, and it does not model multi-temporal information. Zhu et al. (2017)
   organize datasets, networks, and methods by task, including scene classification, object detection,
   pixel-level classification, and change detection. Practical implication: choose the architecture by task
   and label size first—with few labels, fine-tune a pretrained model; with enough labels, train a large
   model from scratch [Experience].

3. **Label scarcity is the first constraint in remote sensing, so self-supervised pretraining has become the
   main line; but the size of the advantage varies with task and label size.** Remote sensing labels are
   expensive and biased in distribution (Rolf et al., 2024; Zhu et al., 2017), and masked-autoencoder-style
   methods can exploit unlabeled imagery. SatMAE extends masked autoencoders to multispectral and
   multi-temporal data: it embeds different spectral groups and timestamps separately, uses larger patches,
   and adds temporal order prediction to pretraining; after fine-tuning it outperforms ImageNet pretraining
   and earlier remote sensing self-supervised methods on benchmarks such as fMoW (Cong et al., 2022).
   SpectralGPT uses a 3D generative Transformer, coupling spatial and spectral information with 3D tokenization
   and capturing spectral sequence patterns through multi-target reconstruction; it is trained progressively
   on about one million spectral images and, after fine-tuning, significantly outperforms training from
   scratch and non-spectral pretrained models (Hong et al., 2024). Prithvi is pretrained on more than 1 TB of
   HLS multispectral imagery and, after fine-tuning, is used for multi-temporal cloud gap filling, flood
   mapping, burned-area segmentation, and crop segmentation; compared with random initialization it converges
   faster and is comparable to then state-of-the-art methods (Jakubik et al., 2023). DOFA uses a
   wavelength-conditioned dynamic hypernetwork so that one model handles five different sensors and
   generalizes to modalities unseen in training (Xiong et al., 2024). Strength of evidence: frontier,
   preliminary evidence—the above are results on tasks chosen by the authors, and the advantage is not
   guaranteed.

4. **Cross-region, cross-sensor domain shift is the main failure mode of remote sensing models, and
   validation schemes must simulate it.** Multiple sensors, multiple scales, and large intra-class variation
   are old problems in remote sensing (Zhu et al., 2017), and existing foundation models' pretraining data
   often cover only specific sensors, resolutions, and regions: SatMAE is mainly fMoW medium-resolution
   multispectral imagery (Cong et al., 2022); SpectralGPT is mainly optical spectral data with downstream
   evaluation limited to author-selected tasks (Hong et al., 2024); Prithvi is 30 m-level HLS imagery with
   limited downstream tasks (Jakubik et al., 2023); DOFA's actual cross-sensor generalization still needs more
   validation (Xiong et al., 2024). [Experience] Practice: run at least one set of "leave region out / leave
   sensor out / temporal forward prediction" validation, and treat in-domain random-split scores as an upper
   bound rather than a promise; image pixels are highly autocorrelated, and random splitting by pixel puts
   adjacent pixels on both the training and test sides, systematically overestimating (Roberts et al., 2017;
   Ploton et al., 2020).

5. **Comparing foundation models relies on unified benchmarks, but benchmark ranking does not imply local
   usability.** GEO-Bench selects and unifies many public datasets into six classification tasks and six
   segmentation tasks, with rigorous evaluation methods and summary reporting, and gives results for 20
   baseline models, so that different remote sensing foundation models can be compared reliably and
   reproducibly (Lacoste et al., 2023). Boundaries: only classification and segmentation; benchmark ranking
   does not imply practical usability in a specific region or for a specific product. [Experience] Selection:
   use GEO-Bench to shortlist two or three candidates, then run few-shot fine-tuning comparisons on your own
   data with the splits from the previous point.

6. **Location needs a dedicated encoding; it cannot be fed to the model as two ordinary numeric columns.** Mai
   et al. (2022) review location encoding as the process of mapping point locations to model-usable vectors,
   compare existing encoders on four dimensions—whether parameterized, multi-scale, distance-preserving, and
   direction-aware—and unify existing encoders under one formal framework. Space2Vec, inspired by grid cells,
   uses multi-scale periodic positional representations to encode both absolute location and spatial context,
   outperforming single-scale grid encoding and simple coordinate features on POI type prediction and on
   image classification assisted by geographic location (Mai et al., 2020). Implication: image patch
   locations and timestamps should also have dedicated embeddings rather than being concatenated with bands
   as ordinary features [Experience]—SatMAE's separate embeddings for different timestamps are one example
   (Cong et al., 2022). Boundary: the review stops around 2021 and does not cover later methods that learn
   location embeddings from satellite imagery (Mai et al., 2022).

7. **Model scores are not map accuracy: the credibility of remote sensing products ultimately depends on
   probability-sampling assessment and uncertainty.** The classic approach to remote sensing classification
   accuracy assessment is to build an error matrix from probability-sampled reference data and report overall
   accuracy, producer's accuracy, and user's accuracy (Congalton, 1991); later good practice further
   requires weighting by each stratum's mapped area, giving unbiased area estimates and confidence intervals,
   and reviewing sampling design, response design, and analysis separately (Olofsson et al., 2014; Stehman &
   Foody, 2019). [Experience] The IoU and accuracy reported in deep learning are only model metrics and are
   not equal to the area accuracy of a land cover map; spatial cross-validation scores are for model
   comparison and cannot serve as map accuracy either (Wadoux et al., 2021).

## How to use this when giving advice

**Choosing an architecture and a training route**
- Pixel-level classification / semantic segmentation: U-Net-style encoder–decoder structures are a reliable
  starting point (Ronneberger et al., 2015).
- Few labels: prefer fine-tuning a remote sensing pretrained foundation model—SatMAE (Cong et al., 2022),
  SpectralGPT (Hong et al., 2024), Prithvi (Jakubik et al., 2023); for cross-sensor use consider DOFA (Xiong
  et al., 2024); ImageNet pretraining is only a comparison baseline (Deng et al., 2009).
- Enough labels: training a task-specific model from scratch can still be more cost-effective; foundation
  model advantages vary with task and label size, so validate on your own data (Cong et al., 2022; Jakubik et
  al., 2023).
- Satellite data are an independent modality: do not directly transplant natural-image models, benchmarks,
  and evaluation (Rolf et al., 2024; Zhu et al., 2017).
- Multispectral / multi-temporal inputs: embed spectral groups and timestamps separately; do not force them
  into three RGB channels (Cong et al., 2022; Hong et al., 2024).

**Validation and acceptance**
- Write the use sentence first: interpolation within the same sensor, extrapolation across regions, or
  cross-sensor transfer—it determines the splitting scheme (Roberts et al., 2017).
- Report both the in-domain random split and at least one structured split (leave region out / leave sensor
  out / temporal forward prediction) (Roberts et al., 2017; Ploton et al., 2020).
- Split first, then preprocess and tune, to avoid leakage (Kapoor & Narayanan, 2023).
- Assess the final map's accuracy separately with probability sampling: area-weighted confusion matrix,
  user's / producer's accuracy, confidence intervals (Olofsson et al., 2014; Stehman & Foody, 2019); the
  classic review of error matrices is the starting point (Congalton, 1991).
- Spatial CV is for model comparison, not map accuracy (Wadoux et al., 2021).

**Location encoding**
- Use multi-scale location encoding for coordinates and image patch locations, not raw coordinates (Mai et
  al., 2020; Mai et al., 2022).
- When fusing imagery with point / polygon data, location encoding is a basic step (Mai et al., 2022).

**Reviewing papers / choosing foundation models**
- Look at the pretraining data: what sensor, what resolution, which region (Cong et al., 2022; Hong et al.,
  2024; Jakubik et al., 2023).
- Check whether the evaluation tasks are of the same kind as yours and whether the label size is comparable
  (Lacoste et al., 2023).
- Check whether there is separate validation across regions and sensors (Zhu et al., 2017; Rolf et al., 2024).
- Check whether downstream evaluation reports only author-selected tasks (Hong et al., 2024; Xiong et al.,
  2024).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Satellite imagery is just a natural image with a few more channels | Satellite data are a separate modality: multispectral, multi-temporal, multi-sensor, expensive to label, high decision risk | (Rolf et al., 2024; Zhu et al., 2017) |
| ImageNet pretraining is always better | Remote sensing self-supervised pretraining outperforms ImageNet pretraining on benchmarks such as fMoW; advantages vary with task and label size | (Cong et al., 2022) |
| A foundation model can be downloaded and used directly | Pretraining data cover only specific sensors and resolutions; cross-region and cross-sensor use needs validation | (Hong et al., 2024; Jakubik et al., 2023) |
| High test-set IoU means the product can be delivered | Model metrics are not map accuracy; do separate probability sampling, area weighting, and confidence intervals | (Olofsson et al., 2014; Stehman & Foody, 2019) |
| Randomly splitting training / test sets by pixel is fine | Pixels are highly autocorrelated, and random splitting overestimates predictive power | (Roberts et al., 2017; Ploton et al., 2020) |
| Ranking first on GEO-Bench means it is the best | The benchmark covers only classification and segmentation; ranking does not imply local usability | (Lacoste et al., 2023) |
| Feeding latitude and longitude to the model as two numeric columns | Location needs dedicated multi-scale encoding | (Mai et al., 2020; Mai et al., 2022) |
| High overall accuracy is enough | Under class imbalance look at user's / producer's accuracy and give area-weighted confidence intervals | (Olofsson et al., 2014; Stehman & Foody, 2019) |
| U-Net is a remote sensing-specific architecture | The original is 2D biomedical segmentation; using it for remote sensing requires handling multiple bands, multiple scales, and large images, and it does not model multi-temporal data | (Ronneberger et al., 2015) |
| Multispectral means stacking several bands into RGB | Spectral groups and timestamps should be embedded separately | (Cong et al., 2022; Hong et al., 2024) |

## Controversies and frontier

- **Are foundation models generally better than task-specific models / ImageNet pretraining** (frontier,
  preliminary evidence): SatMAE, SpectralGPT, and Prithvi report improvements on their respective tasks (Cong
  et al., 2022; Hong et al., 2024; Jakubik et al., 2023), but advantages vary with downstream task and label
  size, and Prithvi's advantage on small-sample tasks does not always hold (Jakubik et al., 2023).
- **Cross-sensor unified models** (frontier, preliminary): DOFA uses a wavelength-conditioned hypernetwork to
  handle five sensors and generalize to unseen modalities, but it is still an arXiv preprint, and the
  experimental scale and tasks are author-selected (Xiong et al., 2024).
- **Unified benchmarks**: GEO-Bench covers only classification and segmentation; usability in specific
  regions and for specific products still needs local validation (Lacoste et al., 2023); Rolf et al. (2024)
  argue for building dedicated benchmarks and evaluation methods around the characteristics of satellite data.
- **Later progress in location encoding**: the location encoding review stops around 2021; later methods that
  learn location embeddings from satellite imagery are outside this table's coverage (Mai et al., 2022).
- **Remote sensing vision–language models**: general VLMs give inaccurate or fabricated answers on remote
  sensing imagery and need domain instruction tuning (Kuckreja et al., 2024); see `geo-llm-reasoning.md`.

## Citation boundaries

- Rolf et al. (2024): a position paper proposing a research agenda rather than empirical conclusions; claims
  are limited to satellite / Earth observation data and do not apply to street view imagery.
- Zhu et al. (2017): the review stops at 2017 and does not include Transformers and foundation models;
  datasets and evaluation protocols differ across methods, so it cannot be used to compare the merits of
  specific methods.
- Deng et al. (2009): a database paper, not a method paper; its content is everyday photos rather than remote
  sensing imagery, and its class distribution and geographic bias do not apply to remote sensing.
- Ronneberger et al. (2015): the original work targets 2D biomedical images; direct use for remote sensing
  requires handling multiple bands, multiple scales, and large images, and it does not model multi-temporal
  data.
- Cong et al. (2022): pretraining is mainly fMoW medium-resolution multispectral imagery; the size of the
  advantage varies with downstream task and label size; key points from the abstract and general knowledge,
  full text not checked.
- Hong et al. (2024): mainly optical spectral data; downstream evaluation is limited to author-selected tasks
  and does not imply usability in arbitrary regions and sensors.
- Jakubik et al. (2023): preprint; 30 m-level HLS medium-resolution imagery; limited downstream tasks, and the
  foundation model's advantage on small-sample tasks does not always hold.
- Xiong et al. (2024): registered as an arXiv preprint; experimental scale and tasks are author-selected, and
  actual cross-sensor generalization still needs more validation.
- Lacoste et al. (2023): covers only classification and segmentation; ranking on the benchmark does not imply
  practical usability in a specific region or for a specific product.
- Mai et al. (2020): the multi-scale advantage has been verified only on two downstream tasks; Mai et al.
  (2022): the review stops around 2021 and does not address the geographic interpretability of location
  encoding.
- Roberts et al. (2017), Ploton et al. (2020), Wadoux et al. (2021), Olofsson et al. (2014): mechanisms and
  boundaries are in `spatial-machine-learning.md` and `spatial-statistics-uncertainty.md`.
