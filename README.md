# Plant Seedlings Classification with ResNet18

## Project Goal
- Build a plant seedling image classifier using transfer learning.
- Compare frozen ResNet18 and fine-tuned ResNet18.
- Compare augmentation strength.
- Analyze errors using confusion matrix and wrong prediction visualization.

## Differences from the first(pet) project
- Consider 'Augmentation' as an important factor for CV model
- Use 'Confusion Matrix' for analyzing results more closely and thoroughly.
- Write 'Experiment comparison tables' including valid and clear information.

## Dataset
Use [V2 Plant Seedlings](https://www.kaggle.com/datasets/vbookshelf/v2-plant-seedlings-dataset) via `kagglehub`. For the Colab runtime cache workflow, run this in Cell 4 after the environment setup.

```python
%pip install -q kagglehub==1.0.3

from pathlib import Path
import kagglehub

download_path = Path(kagglehub.dataset_download("vbookshelf/v2-plant-seedlings-dataset"))
roots = [p for p in (download_path, *download_path.rglob("nonsegmentedv2"))
         if p.is_dir() and p.name == "nonsegmentedv2"]
if len(roots) != 1:
    raise RuntimeError(f"Expected one nonsegmentedv2 directory under {download_path}, found {roots}")
DATASET_DIR = roots[0]
```

Check that `DATASET_DIR` contains 12 nonempty class folders and 5,539 images before analyzing the distribution. These counts describe the Day 02 baseline. Investigate discrepancies before splitting the data.

KaggleHub can reuse cached files within the same runtime. A new Colab runtime may need to download the data again. Reserve `force_download=True` for recovery. Keep checkpoints and results on Google Drive.

## Environment

## Repository Structure

## Experiments
- Exp00: Frozen ResNet18 + Basic Transform
- Exp01: Fine-tuned ResNet18 + Basic Transform
- Exp02: Fine-tuned ResNet18 + Weak Augmentation
- Exp03: Fine-tuned ResNet18 + Strong Augmentation

## Results

## Accuracy / Loss Curves

## Confusion Matrix

## What I Learned

## How to Run