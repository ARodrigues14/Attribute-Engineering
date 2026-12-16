# projeto2: Dataset Loader

Loads the RAVDESS facial landmark tracking dataset and turns it into NumPy arrays. The notebooks in [`../EA_2023`](../EA_2023) use these arrays.

The loader notebook (`load_dataset.ipynb`) is sample code provided by the course instructor. It is not included here because it is not licensed for redistribution. Get it from the course materials and put it in this folder.

## Input

A folder named `FacialTracking_Actors_01-24/`, placed next to the notebook. It holds one CSV per video (about 2,450 files, about 1.3 GB). This folder is not in the repository.

- Each CSV has one row per frame, with columns `x_0` to `x_67` and `y_0` to `y_67` (68 face landmarks).
- File names follow the RAVDESS pattern `MM-VV-EE-II-SS-RR-AA.csv`:
  - `EE` = emotion (1 to 8)
  - `AA` = actor (1 to 24)

## Output

Running the loader's first code cell writes 4 files:

| File | Shape | Content |
|---|---|---|
| `data.npy` | (videos, 136, max_frames) | Landmark coordinates, float32. Frames past the end of a video are filled with NaN |
| `actors.npy` | (videos,) | Actor ID per video |
| `emotions.npy` | (videos,) | Emotion ID per video |
| `frames.npy` | (videos,) | Number of frames per video |

## Helper functions (in the loader notebook)

- `reshapeData(...)` flattens the 3D array into 2D, `(total_frames, 136)`, and removes the NaN padding.
- `getData(actor=None, emotion=None, type='2d' | '3d')` loads the `.npy` files. You can filter by actor and/or emotion.

## Usage

```bash
pip install numpy pandas matplotlib jupyter
cd projeto2
jupyter notebook load_dataset.ipynb
```

Then copy the 4 `.npy` files to `EA_2023/Projeto/` so the project notebooks can load them.
