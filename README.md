# AQI-Hybrid-Model
This repository bundle contains scripts, configuration files and example notebooks to reproduce the experiments from the manuscript _Enhanced Forecasting of Air Quality Index Through an Integrated Deep Learning Framework_.

## Contents
- `preprocessing/` - scripts for data download, cleaning, interpolation, and normalization.
- `features/` - feature engineering scripts (derived meteorological features, temporal encodings).
- `models/` - training scripts for LSTM, CNN, GNN branches and XGBoost meta-learner.
- `configs/` - YAML configuration files for each model and training run.
- `tuning/` - hyperparameter tuning utilities (grid & random search examples).
- `notebooks/` - example Jupyter-style notebooks (as `.py` runnable scripts) showing end-to-end training and evaluation.
- `README.md` - this file.

## Dataset links
- UCI Air Quality Dataset: https://archive.ics.uci.edu/ml/datasets/Air+Quality
- OpenAQ (API & data portal): https://openaq.org
- Berkeley Earth: https://berkeleyearth.org/data/

> **Note:** The dataset downloads require internet access. The provided scripts expect CSV files placed under `data/raw/` with filenames described in each script. Replace placeholder paths as needed.

## How to use
1. Create a Python venv and install dependencies (requirements.txt included):
   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
2. Place raw dataset CSV files into `data/raw/`.
3. Run the preprocessing pipeline:
   ```bash
   python preprocessing/run_preprocessing.py --config configs/preprocessing.yaml
   ```
4. Train individual models (examples):
   ```bash
   python models/train_lstm.py --config configs/lstm.yaml
   python models/train_gnn.py --config configs/gnn.yaml
   python models/train_cnn.py --config configs/cnn.yaml
   python models/train_xgb_meta.py --config configs/xgb_meta.yaml
   ```
5. Run the ensemble stacking script to generate final predictions and evaluation reports:
   ```bash
   python models/stack_and_eval.py --config configs/stacking.yaml
   ```

## License
Provided for reproducibility and academic use. Please cite the original manuscript when using this code.

