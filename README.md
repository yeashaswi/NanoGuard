# NanoGuard

**Can an 8-channel sensor array classify airborne industrial nanoparticles and estimate their mass concentration?**

NanoGuard is an exploratory machine learning project modeling multi-channel chemical sensor responses ($\Delta R / R_0$) and optical extinction shifts to identify seven airborne pollutant classes and estimate mass concentration in $\mu\text{g/m}^3$.

[View the executed notebook on GitHub](NanoGuard.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/yeashaswi/NanoGuard/blob/main/NanoGuard.ipynb)

## What came out of the analysis

- **3,000 simulated sensor events across 7 classes** (`Ag-NP`, `Carbon_Soot`, `Clean_Air`, `CuO`, `SiO2`, `TiO2`, `ZnO`) with **16 features** covering 8 sensor channels, kinetic curve descriptors, and ambient conditions.
- **Pollutant classification (Random Forest, 150 trees):** Holdout accuracy **1.0000** (weighted F1 **1.0000**) and 5-fold CV accuracy **0.9983** on a stratified 80/20 split (`n = 600` holdout).
- **Concentration estimation (Gradient Boosting Regressor):** Holdout R² **0.9704**, RMSE **12.50 $\mu\text{g/m}^3$**, and MAE **4.51 $\mu\text{g/m}^3$**.
- **Top drivers:** Kinetic features (`recovery_time_s`, `response_time_s`, `reaction_slope`) and metal-oxide sensor channels dominate predictions; ambient controls (`temp_c`, `humidity_pct`, `flow_velocity_ms`) contribute minimal weight.

## Pipeline and repository layout

| Component | Purpose |
|---|---|
| `NanoGuard.ipynb` | Executed notebook with EDA, sensor signature heatmap, confusion matrix, regression scatter plot, and feature importance charts. |
| `data/dataset_generator.py` | Generates the synthetic 3,000-row dataset (`data/nanoparticle_reaction_dataset.csv`) from adsorption kinetics equations with Gaussian noise. |
| `models/train.py` | Trains and serializes the Random Forest classifier, Gradient Boosting regressor, and `StandardScaler`. |
| `models/inference.py` | Runs local prediction using saved `.joblib` artifacts. |
| `app.py` | Interactive Streamlit dashboard to simulate sensor curves and run inference. |
| `src/` | TypeScript/Vite web frontend demonstrating telemetry visualization. |
| `tests/test_model_pipeline.py` | Basic verification tests for the ML pipeline. |

## Methodology & limitations

1. **100% synthetic data:** The dataset is generated programmatically from idealized mathematical kinetics equations with Gaussian noise.
2. **Interpreting high metrics:** Near-perfect accuracy and high R² reflect recovery of the simulation equations rather than real-world sensor performance. Physical lab deployment would require retraining on real telemetry accounting for drift, humidity cross-sensitivity, and particle mixtures.

## Reproduce the results

The notebook includes saved outputs and figures, so reviewers can read the complete analysis directly on GitHub without executing cells.

```bash
# Run the Streamlit dashboard
streamlit run app.py

# Or re-run the training pipeline
python data/dataset_generator.py
python models/train.py
```

## License

MIT
