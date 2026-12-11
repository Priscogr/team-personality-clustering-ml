# Professional Team Personality Clustering with Machine Learning

Unsupervised Machine Learning pipeline analyzing **1M+ Big Five (IPIP-FFM) personality assessments** to segment professional profiles into actionable clusters for balanced team formation.

> **Academic Context:** Bachelor's Thesis (*Trabajo Fin de Grado*) in Data Science & Artificial Intelligence — **ETSI Informáticos, Universidad Politécnica de Madrid (UPM)** (Grade: **9.8 / 10**). Full Spanish thesis report available in [`docs/Report-spanish.pdf`](docs/Report-spanish.pdf).

---

## Project Overview

Team performance depends heavily on how individual traits interact across roles. Using psychometric data from the **Big Five model** (*Extraversion, Neuroticism, Agreeableness, Conscientiousness, Openness*), this project builds an end-to-end data cleaning, dimensionality reduction, and clustering workflow to identify distinct behavioral profiles at scale.

### Key Results
- **Dataset Scale:** Reduced `1,015,341` raw responses (`110` columns) to **`~696,000` clean, single-submission profiles** across `50` core psychometric features.
- **Optimal Segmentation ($k = 5$):** Cross-validated via Elbow Method (distortion score) and Silhouette Coefficient analysis, uncovering five distinct personality archetypes ranging from high-initiative/high-reactivity profiles to emotionally stable, cooperative, and detail-oriented profiles.

---

## Data Engineering & Modeling Pipeline

1. **Deduplication & Bot/Institutional Filtering:**
   - Filtered `IPC == 1` to retain single-submission individuals and discard shared institutional/university IPs (`-318,496` rows).
2. **Correlation-Driven Feature Selection:**
   - Removed non-predictive metadata (`dateload`, screen dimensions, imprecise IP geolocation) and proved via correlation matrices that per-item response latencies (`*_E`) and page timers (`testelapse`) had near-zero correlation with personality responses.
3. **Missing & Out-of-Range Value Handling:**
   - Dropped complete-null rows (`0.16%` of remaining records).
   - Imputed `92,382` out-of-range `0` entries on the `1–5` scale using per-item mode (`SimpleImputer`), preserving discrete scale integrity and avoiding experimental instability from `IterativeImputer`.
   - Kept native `1–5` scale without standard scaling since all 50 features share identical discrete bounds.
4. **Algorithm Benchmarking:**
   - **PCA & t-SNE:** Confirmed globular cluster geometry in low-dimensional projections while accounting for variance compression limits across 50 dimensions.
   - **DBSCAN:** Discarded after confirming spherical cluster structure without arbitrary density noise.
   - **Agglomerative Hierarchical Clustering:** Evaluated dendrograms on a `10,000`-instance sample; discarded at full scale due to $O(n^2)$ memory bottlenecks.
   - **K-Means ($k = 5$):** Selected as the optimal scalable model after comparing Silhouette distributions across $k \in \{2, 4, 5, 6, 8\}$.

---

## Repository Structure

```text
├── README.md                                   # Project documentation
├── LICENSE                                     # MIT License
├── requirements.txt                            # Python dependencies
├── .gitignore                                  # Excludes raw CSV data & checkpoints
├── docs/
│   └── Report-spanish.pdf                      # Full thesis manuscript (UPM)
├── notebooks/
│   └── 01_eda_and_personality_clustering.ipynb # EDA, preprocessing, clustering & analysis
└── data/
    └── README.md                               # Dataset download & setup instructions
```

---

## Quickstart

```bash
git clone https://github.com/Priscogr/team-personality-clustering-ml.git
cd team-personality-clustering-ml
pip install -r requirements.txt
```

Follow [`data/README.md`](data/README.md) to place `data.csv` in `data/`, then launch Jupyter:

```bash
jupyter notebook notebooks/01_eda_and_personality_clustering.ipynb
```

---

## Future Improvements (Roadmap)
- **Psychometric Reverse-Scoring:** Apply Goldberg's official reverse-keying transformation to negatively worded items prior to clustering to eliminate intra-dimension polarity cancellation.
- **Multivariate Imputation:** Benchmark stabilized `IterativeImputer` against mode imputation for out-of-range responses.
- **Team Performance Validation:** Pair personality cluster distributions with real team KPIs to train a supervised team-compatibility scoring layer.

---

## License
Code and documentation in this repository are released under the **MIT License**. Dataset rights belong to the Open-Source Psychometrics Project.
