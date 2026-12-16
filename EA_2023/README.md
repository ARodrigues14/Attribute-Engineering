# EA_2023: Feature Engineering Project

Course project for *Engenharia de Atributos* (Feature Engineering). It works with the RAVDESS facial landmark dataset: 68 (x, y) face landmarks tracked per video frame for 24 actors and 8 emotions.

The notebook comments and explanations are in Portuguese.

## Notebooks (`Projeto/`)

| Notebook | What it is |
|---|---|
| `EA2023.ipynb` | Final version, with Part A and Part B |
| `EA2023_v2.ipynb` | Earlier draft of Part A (sections 2 to 4, without 3.11 and 3.12) |
| `Teste_EA_28_11_23.ipynb` | Practice test (28/11/2023): normalization, visualization, Euclidean distances, box plots |

## What `EA2023.ipynb` covers

**Part A: data preparation, outliers and features**

1. **Dataset preparation (2.x):** loads the CSVs into `.npy` arrays, reshapes 3D to 2D and plots landmark trajectories.
2. **Outliers (3.x):**
   - normalization, box plots per emotion, IQR outlier density, Z-score detection
   - K-Means clustering (Euclidean distance, K picked with the Dunn index)
   - outlier injection
   - a linear model, with sliding-window prediction evaluated by RMSE (3.10 to 3.12)
3. **Feature extraction and selection (4.x):**
   - distances, angles and areas between chosen landmarks (eyebrows, mouth corners, lips, nose reference point 27)
   - per-emotion statistics, tested with ANOVA and Kruskal-Wallis
   - PCA, Fisher Score and ReliefF

**Part B: classification and frequency features**

1. **Data splits and metrics:** train/test and Leave-One-Subject-Out (LOSO) splits; confusion matrix, accuracy, recall, precision and F1 written from scratch.
2. **SVM classifiers:** evaluated with both splits.
3. **Frequency features:** DFT spectra per emotion and STFT spectrograms, used to propose new features.
4. **Comparison:** SVMs trained with time-domain features vs time-frequency features, and the effect on the top 10 features.

## Data (not included)

The data is not in this repository because of its size. You need these 4 files in `Projeto/`, next to the notebooks:

- `data.npy` (about 243 MB)
- `actors.npy`
- `emotions.npy`
- `frames.npy`

To create them, run the course-provided `load_dataset.ipynb` (see [`../projeto2`](../projeto2)) on the `FacialTracking_Actors_01-24` CSV folder, then copy the 4 `.npy` files into `Projeto/`.

## Requirements

Python 3.10+ with:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn skfeature-chappers jupyter
```

`skfeature-chappers` provides the `skfeature` module, which is used for Fisher Score and ReliefF.

## Running

```bash
cd EA_2023/Projeto
jupyter notebook EA2023.ipynb
```

The outputs (plots and printed results) were cleared before publishing. Run all cells to regenerate them.
