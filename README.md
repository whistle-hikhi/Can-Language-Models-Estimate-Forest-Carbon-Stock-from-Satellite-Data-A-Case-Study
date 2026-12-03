# Can Language Models Estimate Forest Carbon Stock from Satellite Data? A Case Study in [Province], Vietnam

**Author:** [Name], VinUniversity
**Target venue:** [Workshop name], Vietnam
**Submission deadline:** 15 Dec 2026 *(adjust if different)*
**Status:** Draft proposal, 4 Dec 2026

---

## 1. Abstract (draft)

Estimating forest carbon stock is central to Vietnam's forest carbon programmes and emerging carbon market. Most remote-sensing approaches use Random Forest, XGBoost or CNNs on satellite features. These models see only numbers and cannot use domain knowledge such as forest type, region or season. Large language models (LLMs) hold this kind of knowledge and can make predictions from tabular data written as text, but they have not been tested for forest carbon estimation. In this work we benchmark LLMs for carbon stock estimation in [Province], Vietnam. We serialize Sentinel-1, Sentinel-2 and terrain features into natural-language prompts, with and without contextual information. We compare zero-shot prompting, few-shot prompting with retrieved examples, and a fine-tuned small language model with a regression head against classical baselines (Random Forest, XGBoost, TabPFN). Results show [to fill]. To our knowledge, this is the first study of language models for forest carbon estimation in Vietnam.

---

## 2. Motivation

- **Policy relevance.** Vietnam received US$51.5M from the World Bank's Forest Carbon Partnership Facility (FCPF) for verified forest emission reductions in March 2024. A national standard for forest carbon measurement and reporting, TCVN 14287:2024, is now in place. Accurate, low-cost carbon estimation at provincial scale is needed.
- **Limitation of current methods.** Classical ML models (RF, XGBoost) learn only from numeric features. They cannot use what is already known about a forest type, a region or a season, so they need many labelled samples. Field data in Vietnam is scarce and expensive.
- **Opportunity.** LLMs carry broad domain knowledge.
  - GeoLLM showed that knowledge inside LLMs can match satellite-based baselines for socioeconomic indicators.
  - TabLLM showed that LLMs can predict from tabular data written as text, especially when there are few labels.
- **Open problem.** LMs are known to be weak at numeric reasoning. REO-Instruct reports that generic vision-language models struggle with biomass regression. Fine-tuning with a regression head is one way around this.
- **Gap.** We found no study that evaluates language models for forest carbon estimation from satellite features in Vietnam or Southeast Asia.

---

## 3. Research Questions

| # | Question |
|---|---|
| **RQ1** | Given satellite features written as text, can an LLM estimate carbon stock with accuracy comparable to classical ML? |
| **RQ2** | Does adding natural-language context (forest type, location, season) improve LM predictions? |
| **RQ3** | Does fine-tuning a small LM with a regression head close the gap left by generating numbers as tokens? |
| **RQ4** *(optional)* | Do LLMs help most when labelled data is scarce? |

---

## 4. Related Work

### 4.1 Machine learning for carbon and biomass from satellites
- RF, XGBoost and stacked ensembles on Sentinel-1/2 and Landsat are standard for AGB and carbon mapping, including in Vietnam: Sentinel-2 carbon models for evergreen broadleaf forest, and mangrove AGB in the Red River delta and Nghe An.
- Geospatial foundation models and satellite embeddings (AlphaEarth Foundations, TESSERA) now give strong AGB baselines. On the global AGBD benchmark, an MLP on AlphaEarth embeddings beat the best supervised model.

### 4.2 Language models for tabular and geospatial prediction
- **TabLLM:** writes table rows as text and fine-tunes an LLM. Strong in few-shot settings, but weaker when there are many columns.
- **GeoLLM:** extracts geospatial knowledge from LLMs with map-based prompts. Coordinates alone are not enough, so contextual text is needed.
- **LLM-Lasso:** uses LLM-generated feature relevance scores as penalty weights in Lasso.

### 4.3 Language and vision-language models for biomass and carbon
- **REO-VLM / REO-Instruct:** VLMs for AGB regression on Sentinel-2 and ALOS-2 data. Generic VLMs struggle with numeric reasoning.
- **MViT-Qwen:** a Qwen encoder over serialized tabular features, combined with a vision transformer, for mangrove soil organic carbon.
- **LAPFuse:** fixed language anchors regularize a Sentinel-1/2 + GEDI fusion model for AGB.

None of these works benchmarks LLM prompting and fine-tuning against classical ML for carbon stock on Vietnamese data.

---

## 5. Study Area and Data

### 5.1 Study area
- **Province:** [Province name], Vietnam
- **Area / forest area:** [fill]
- **Main forest types:** [e.g. natural evergreen broadleaf, Acacia plantation, mangrove]

### 5.2 Satellite data

| Source | Product | Variables | Resolution |
|---|---|---|---|
| Sentinel-2 | L2A surface reflectance | B2–B8A, B11, B12; NDVI, EVI, NDRE, NDWI | 10–20 m |
| Sentinel-1 | GRD, IW mode | VV, VH (dB), VH/VV | 10 m |
| DEM | SRTM / Copernicus DEM | Elevation, slope | 30 m |
| Context | National forest map / metadata | Forest type, district, season/year | — |

*[Edit to match the data actually available.]*

### 5.3 Labels (carbon stock)
- **Option 1, preferred:** field plot measurements of AGB or carbon. [Number of plots, year, plot size]
- **Option 2, fallback:** GEDI L4A footprint AGB density (25 m footprints) inside the province, from Google Earth Engine. GEDI L4A has known bias in Southeast Asia: compared with Laos's national forest inventory, bias ranged from −54 to +106 Mg/ha by forest type. We report this as a limitation.
- **Conversion:** Carbon (tC/ha) = AGB (Mg/ha) × 0.47 (IPCC default carbon fraction).

### 5.4 Sampling and splits
- Features are extracted at the scale of each label: the plot polygon, or the mean of 3×3 pixels at 10 m for GEDI footprints.
- **Spatial block cross-validation** (e.g. 2 km blocks) avoids leakage from spatial autocorrelation.
- Split: 70% train, 10% validation, 20% test, made at block level.

---

## 6. Method

### 6.1 Text serialization

Each sample is converted to a prompt. We use two templates.

**T1: numbers only**
```
NDVI = 0.78, EVI = 0.52, NDRE = 0.41, B8 = 0.32, B11 = 0.17,
VV = -7.9 dB, VH = -14.2 dB, elevation = 320 m, slope = 18°.
Estimate the aboveground carbon stock (tC/ha). Answer with only a number.
```

**T2: numbers + context**
```
You are a forest remote sensing expert.

Location: [Province] province, Vietnam. Season: dry season 2024.
Forest type: Acacia plantation.
Sentinel-2: NDVI = 0.78, EVI = 0.52, NDRE = 0.41, NIR (B8) = 0.32, SWIR (B11) = 0.17
Sentinel-1: VV = -7.9 dB, VH = -14.2 dB
Terrain: elevation = 320 m, slope = 18°

Estimate the aboveground carbon stock (tC/ha). Answer with only a number.
```

**Serialization rules**
- Raw physical values with units, not z-scores.
- Values rounded to 2–3 significant digits.
- 10–15 features at most.
- No bare coordinates. Use place names and forest type instead.

### 6.2 Models

| ID | Model | Input | Description |
|---|---|---|---|
| B1 | Random Forest | Numeric features | Classical baseline |
| B2 | XGBoost | Numeric features | Classical baseline |
| B3 | TabPFN | Numeric features | Strong baseline for small tabular data |
| **M1** | LLM zero-shot | T1 / T2 text | No examples |
| **M2** | LLM few-shot | T1 / T2 text + *k* examples | *k* ∈ {5, 10}. Examples are the *k* nearest training samples in standardized feature space |
| **M3** | Fine-tuned LM + regression head | T2 text | See 6.3 |
| M4 *(optional)* | LLM-guided feature weighting | Numeric features + LLM relevance scores | LLM-Lasso style weights fed to Lasso / RF |

**LLMs:** one open-weight instruction model (e.g. Qwen2.5-7B-Instruct) for M1/M2, and optionally one API model for comparison.
**Output parsing:** the first number in the response is extracted with a regex. Unparseable or negative outputs are counted and reported as the *invalid output rate*.

### 6.3 Fine-tuned LM with regression head (M3)

```
T2 prompt text
     │
     ▼
Small LM (Qwen2.5-0.5B or 1.5B, LoRA r=8)
     │
     ▼
Last-token hidden state (d)
     │
     ▼
Linear layer (d → 1)
     │
     ▼
Carbon (tC/ha)  ← MSE loss on standardized target
```

- This avoids producing numbers as tokens, the main weakness reported in REO-Instruct.
- Training: AdamW, lr 1e-4 (LoRA) and 1e-3 (head), 5–10 epochs, early stopping on validation RMSE.
- Hardware: a single GPU (Colab / lab GPU).

---

## 7. Experiments

### 7.1 Metrics
- **Accuracy:** R², RMSE (tC/ha), MAE (tC/ha), mean bias.
- **LLM-specific:** invalid output rate, inference time and cost per 1,000 samples.

### 7.2 Main results table (ablation)

| Input | Model | R² | RMSE | MAE | Bias |
|---|---|---|---|---|---|
| Numeric | RF (B1) | | | | |
| Numeric | XGBoost (B2) | | | | |
| Numeric | TabPFN (B3) | | | | |
| T1 | LLM zero-shot (M1) | | | | |
| T2 | LLM zero-shot (M1) | | | | |
| T1 | LLM few-shot, k=10 (M2) | | | | |
| T2 | LLM few-shot, k=10 (M2) | | | | |
| T2 | Fine-tuned LM + head (M3) | | | | |

**T1 vs T2 answers RQ2.** **M3 vs M1/M2 answers RQ3.**

### 7.3 Further analyses
1. **Learning curve (RQ4):** train with *n* ∈ {50, 100, 200, all} samples and compare LLM vs RF.
2. **Error by forest type:** natural forest vs plantation vs mangrove.
3. **Effect of *k*** in few-shot prompting.
4. **Qualitative examples:** cases where context helped or hurt.
5. **Carbon map** of the province from the best model *(if time permits)*.

---

## 8. Expected Contributions

1. The first benchmark of language models for forest carbon stock estimation from satellite data in Vietnam.
2. An ablation showing whether natural-language context adds value beyond numeric features.
3. Evidence on whether a regression head fixes the numeric-reasoning weakness of LMs in this task.
4. Open code and prompt templates. The dataset will also be released if licensing allows.

---

## 9. Timeline (12 days)

| Day | Date | Task |
|---|---|---|
| 1 | Thu 4 Dec | Finalize study area, features and labels; export data (GEE) |
| 2 | Fri 5 Dec | Clean data, extract features, build spatial block splits |
| 3 | Sat 6 Dec | Baselines B1–B3; first results table |
| 4 | Sun 7 Dec | Serialization templates T1/T2; zero-shot M1 |
| 5 | Mon 8 Dec | Few-shot M2 (*k* sweep) |
| 6–7 | Tue 9 – Wed 10 Dec | Fine-tune M3 (regression head) |
| 8 | Thu 11 Dec | Ablations, learning curve, per-forest-type error, map |
| 9–10 | Fri 12 – Sat 13 Dec | Write paper (4–6 pages) |
| 11 | Sun 14 Dec | Revise, figures, proofread |
| 12 | Mon 15 Dec | Submit |

**Optional items, dropped first if behind schedule:** M4, the API LLM, the carbon map.

---

## 10. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| No field plot labels | Use GEDI L4A as labels; state its regional bias as a limitation |
| LLM gives invalid or out-of-range outputs | Strict prompt, regex parsing, one retry; report invalid output rate |
| LLM is worse than RF | Still a valid result: an honest benchmark. Emphasize the T1 vs T2 ablation and the low-data regime |
| Limited compute | Use a 0.5B model for M3; run M1/M2 on a test subset (e.g. 500 samples) |
| Too many features for the prompt | Keep 10–15 features, chosen by RF importance or domain knowledge |
| Time overrun | Drop the optional items (Section 9) |

---

## 11. Paper Outline (4–6 pages)

1. Introduction (motivation, gap, contributions)
2. Related Work
3. Study Area and Data
4. Method (serialization, models, regression head)
5. Experiments and Results (main table, ablation, learning curve)
6. Discussion (when language helps, limitations: GEDI bias, single province)
7. Conclusion and Future Work (vision-language models with image patches, multi-province dataset, VLM-ready Vietnamese carbon benchmark)

---

## 12. References

1. Hegselmann et al. *TabLLM: Few-shot Classification of Tabular Data with Large Language Models.* AISTATS 2023. https://arxiv.org/abs/2210.10723
2. Manvi et al. *GeoLLM: Extracting Geospatial Knowledge from Large Language Models.* ICLR 2024. https://arxiv.org/abs/2310.06213
3. Zhang et al. *LLM-Lasso: A Robust Framework for Domain-Informed Feature Selection and Regularization.* 2025. https://arxiv.org/abs/2502.10648
4. Xue et al. *REO-VLM: Transforming VLM to Meet Regression Challenges in Earth Observation.* 2024. https://arxiv.org/abs/2412.16583
5. Xue & Zhu. *Towards Unified Vision Language Models for Forest Ecological Analysis in Earth Observation* (REO-Instruct). AAAI 2026 Workshop. https://arxiv.org/abs/2511.16853
6. Thein et al. *A Novel Hybrid MViT-Qwen Architecture for High-Resolution Soil Organic Carbon Estimating from Multi-Sensor Fusion.* SSRN preprint. https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7507481
7. *LAPFuse: Language-Anchored and Physics-Informed Fusion of Sentinel and GEDI Data for Forest Aboveground Biomass Estimation.* Remote Sensing, 2026. https://www.mdpi.com/2072-4292/18/21/3671
8. Sialelli et al. *AGBD: A Global-scale Biomass Dataset.* ISPRS Annals, 2025. https://arxiv.org/abs/2406.04928
9. Sialelli et al. *Multi-Modal, Multi-Temporal Geospatial Foundation Models Improve Global Above-Ground Biomass Estimation.* 2026. https://arxiv.org/abs/2608.04792
10. Hollmann et al. *TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second.* ICLR 2023. https://arxiv.org/abs/2207.01848
11. GEDI L4A bias vs Lao National Forest Inventory. Environmental Research Letters, 2024. https://doaj.org/article/13b84f76f56846f8bfd431661dccb961
12. World Bank. *Viet Nam Leads in Forest Protection Through Innovative Carbon Program.* 2024. https://www.worldbank.org/en/news/feature/2024/08/23/viet-nam-leads-in-forest-protection-through-innovative-carbon-program
13. Ministry of Agriculture and Environment, Vietnam. *Setting standards for forest carbon credits* (TCVN 14287:2024). https://en.mae.gov.vn/setting-standards-for-forest-carbon-credits-9056.htm
14. IPCC. *2006 IPCC Guidelines for National Greenhouse Gas Inventories, Vol. 4: Agriculture, Forestry and Other Land Use.*
