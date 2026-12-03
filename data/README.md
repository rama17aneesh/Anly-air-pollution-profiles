# Data

The dataset is not stored in this repository because its licence is not clearly stated.

- **Name:** Global Air Pollution Dataset (Al Muzdadid, n.d.)
- **Where to get it:** https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset (free Kaggle account required)
- **Origin:** per the Kaggle page, scraped from elichens.com and lightly preprocessed by hand. No collection date or measurement method is documented.
- **Save it here as:** `data/global_air_pollution_dataset.csv`
- **Size:** 23,463 rows (one city each), 12 columns, about 1.6 MB.

## Columns used

| Column | Role |
|---|---|
| `CO AQI Value`, `Ozone AQI Value`, `NO2 AQI Value`, `PM2.5 AQI Value` | Clustering inputs |
| `AQI Value`, `AQI Category` | Never used for fitting; attached after clustering for description |
| `Country`, `City` | Identifiers; `Country` is used only for the geographic sensitivity checks |

The data contain no personal information.
