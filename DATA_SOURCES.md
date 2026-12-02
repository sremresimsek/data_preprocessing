# Dataset Sources

I kept the datasets outside this repository so the notebooks remain focused on the code and analysis.

| Data | Source | Expected local file |
| --- | --- | --- |
| Google Play Store apps | [Google Play Store Apps — Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps) | `eda&feature_engineering/googleplaystore.csv` |
| Seaborn example datasets (Titanic, Tips, Diamonds, Planets) | [seaborn-data](https://github.com/mwaskom/seaborn-data) | Loaded with `sns.load_dataset(...)`; no local file required |

Download the Google Play Store dataset and place `googleplaystore.csv` in the folder shown above before running that notebook. The unused `googleplaystore_user_reviews.csv` was omitted.

The original Google Play Store CSV matches the dataset's published column structure, but I have not verified a version checksum. The source's download and reuse terms apply.
