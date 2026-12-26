# NanoGuard

**Name:** Yashaswi Vunnam  
**Registration Number:** 26BCE0718

A small ML project testing whether readings from an 8-channel chemical sensor array (plus basic curve timings like response/recovery time and slope) can classify 7 airborne nanoparticle types and estimate their concentration (µg/m³).

[View the notebook on GitHub](NanoGuard.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/yeashaswi/NanoGuard/blob/main/NanoGuard.ipynb)

## Results

I kept the models simple and capped tree depth to avoid overfitting, then checked train vs. test scores on a stratified 80/20 split (`n = 600` test rows out of `3,000` total):

| Task | Model | Train | Test |
|---|---|---:|---:|
| Classification (baseline) | Logistic Regression (`C=0.5`) | 1.0000 | 0.9983 |
| Classification | Random Forest (`max_depth=6`, `min_samples_leaf=5`) | 0.9933 | 0.9867 (5-fold CV: 0.9892) |
| Regression (baseline) | Ridge (`alpha=1.0`) | R² 0.9789 | R² 0.9776 |
| Regression | Gradient Boosting (`max_depth=3`, `min_samples_leaf=5`) | R² 0.9934 | R² 0.9749 (MAE: 5.50 µg/m³) |

Train and test stay close, so the models generalize cleanly on this split.

## Honest limitation

The dataset (`data/nanoparticle_reaction_dataset.csv`) is **synthetic** — generated in `data/dataset_generator.py` from idealized sensor response curves with Gaussian noise. That's why even simple linear baselines score very high. Real lab sensors with drift, humidity swings, and mixed pollutants would be much harder and need real collected data.

## Files

- `NanoGuard.ipynb` — executed notebook with EDA, sensor heatmap, train/test comparison, confusion matrix, regression plot, and feature importance.
- `data/dataset_generator.py` — synthetic dataset generator.
- `models/train.py` & `models/inference.py` — training and local inference scripts.
- `app.py` — Streamlit dashboard to test simulated curves interactively.
- `src/` — Vite/TypeScript frontend for viewing simulated telemetry.

## Running locally

```bash
streamlit run app.py
```

## License

MIT
