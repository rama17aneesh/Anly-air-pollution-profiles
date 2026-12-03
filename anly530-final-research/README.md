# One Label, Different Air

**A clustering audit of pollutant profiles hidden within Air Quality Index categories.**

ANLY 530 Machine Learning, Harrisburg University. KA2 final research project (individual). Author: Rama.

## Research question and purpose

Public air quality reports give one AQI category, set by the single worst pollutant. This project asks:

- **RQ1.** Do cities that share an AQI category differ in their underlying mix of pollutant sub-indices (CO, ozone, NO2, PM2.5)?
- **RQ2.** How sensitive are the resulting profiles to scaling, clustering method, resampling and geographic sampling?

The study is unsupervised (clustering). There is no target label. AQI Category is never used for fitting; it is attached after clustering, as description.

## Repository structure

```
anly530-final-research/
├── README.md
├── manuscript/
│   └── final_paper.docx
├── data/
│   └── README.md                 # how to obtain the dataset (not stored here)
├── notebooks/
│   ├── 01_exploratory_clustering.ipynb
│   ├── 02_k_choice_and_stability.ipynb
│   └── 03_mixture_severity_and_masking.ipynb
├── results/
│   ├── tables/                   # Tables 1 to 4 of the paper, as CSV
│   └── figures/                  # Figures 1 and 2 of the paper
├── requirements.txt
└── LICENSE
```

The analysis is organized as three notebooks instead of `src/` scripts, so that code, output and interpretation stay together.

## Data: origin and lawful access

Global Air Pollution Dataset on Kaggle (Al Muzdadid, n.d.), described there as scraped from elichens.com. Its licence is unclear, so the file is not redistributed. Download it from https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset and save it as `data/global_air_pollution_dataset.csv`. Details are in `data/README.md`.

## Installation

```bash
git clone https://github.com/rama17aneesh/Anly-air-pollution-profiles.git
cd Anly-air-pollution-profiles
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Tested with Python 3.10 or later. Package minimums are in `requirements.txt`.

## What to run, in order

Start Jupyter from the repository root (`jupyter notebook`) and run each notebook top to bottom:

1. `notebooks/01_exploratory_clustering.ipynb` (data audit, scaling, k = 2 to 6, Ward, profiles)
2. `notebooks/02_k_choice_and_stability.ipynb` (k = 2 against k = 3, cluster-wise stability)
3. `notebooks/03_mixture_severity_and_masking.ipynb` (scaling weights, mixture or severity, masking, country checks)

Each takes a few minutes on a laptop. The notebooks also run on Kaggle with the dataset attached.

## How to reproduce each reported result

| Paper item | Notebook and section |
|---|---|
| Data-quality checks (missing values, duplicates, 141 rows, country shares) | 01 Step 1; 02 Section 1; 03 Section 1 |
| Table 1, profiles | 01 Step 4; 02 Section 2 |
| Table 2, k = 2 against k = 3 | 03 Section 5 |
| Table 3, variance explained | 03 Section 4 |
| Table 4, stability | 02 Section 3 (seeds, bootstrap, subsamples, scaling); 03 Section 8 (country-balanced) |
| Figure 1, scaling weights | 03 Section 3 (also writes `figures/fig1_scaling_weights.png`) |
| Figure 2, category mix | 03 Section 7 (also writes `figures/fig2_category_mix.png`) |
| Mixture or severity results | 03 Section 6 |
| Ward agreement (ARI) | 01 Step 3 |

The principal component values quoted in the paper come from the Week 11 course notebook: https://www.kaggle.com/code/ramatum/week-11

## Limitations, restrictions and nondeterminism

- **Data:** one undated reading per city, undocumented measurement method, no PM10 or SO2, index scores capped at 500, uneven country coverage, urban and rural places not distinguished.
- **Claims:** the profiles are exploratory patterns, not health-risk groups. Validation on dated monitor data (US EPA Air Quality System) has not yet been done.
- **Randomness:** k-means starts, the 1,500-city silhouette sample, bootstrap resamples and subsamples are random. All use fixed seeds (42 unless a test varies it), so reruns give the same numbers on the same library versions. Cluster label numbers (0, 1, 2) can change between scikit-learn versions, so the notebooks name profiles by content. Small differences in the third decimal are possible across versions.
- **Restriction:** the dataset must be downloaded by each user from Kaggle.

## AI use

I used Claude, an AI assistant, as a tutor and coding assistant. I set the research questions and made the analytic decisions. Claude wrote and ran the code and drafted text from my notes and decisions, which I reviewed.

## References

Al Muzdadid, H. (n.d.). *Global air pollution dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset

Aitchison, J. (1982). The statistical analysis of compositional data. *Journal of the Royal Statistical Society: Series B (Methodological), 44*(2), 139–177. https://doi.org/10.1111/j.2517-6161.1982.tb01195.x

Hennig, C. (2007). Cluster-wise assessment of cluster stability. *Computational Statistics & Data Analysis, 52*(1), 258–271. https://doi.org/10.1016/j.csda.2006.11.025
