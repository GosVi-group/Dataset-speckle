# Underwater Speckle Image Dataset

This dataset supports image restoration under varying levels of water turbidity. The training, validation, and standard test sets show a cracked plate with an artificial speckle pattern. A separate test set contains a disk and a blade for evaluating how well a model trained on the plate generalizes to unseen geometries.

Each group contains **five 512 × 512 pixel, 8-bit grayscale BMP images** of the same view.

| File | Role |
| --- | --- |
| `gt.bmp` | Clear-water reference (ground truth, GT) |
| `g1.bmp` through `g4.bmp` | Degraded observations at four increasing turbidity levels (G1–G4) |

Pair each degraded image with the reference in the same folder. G1–G4 indicate relative turbidity levels. The dataset does not include measured turbidity values. The plate appears at different angles and scales, and the crack may be outside the field of view or obscured by turbidity. The GT image provides a restoration target, not a crack segmentation mask.

## Plate dataset splits

| Version | Split | Groups | Images including GT | Input–target pairs |
| --- | --- | ---: | ---: | ---: |
| `full` | train | 160 | 800 | 640 |
| `full` | val | 40 | 200 | 160 |
| `full` | test | 40 | 200 | 160 |
| **Full** | **Total** | **240** | **1,200** | **960** |
| `subset` | train | 80 | 400 | 320 |
| `subset` | val | 20 | 100 | 80 |
| `subset` | test | 20 | 100 | 80 |
| **Subset** | **Total** | **120** | **600** | **480** |

Each group yields four pairs because all four inputs share one reference. For a single turbidity level, the number of pairs equals the number of groups.

**Use one version per experiment.** The smaller subset supports comparative and ablation studies. All 600 files in `subset` are byte-for-byte copies of files in the corresponding split and group in `full`. Combining the versions would double-count these samples. A SHA-256 check found no identical files among the 1,200 images in `full`.

## Directory structure

The example below expands one training group. The counts and loading examples cover only the full, subset, and Generalization_test directories. The separate trainset and testset directories are excluded. Both plate versions use four-digit group IDs. IDs may be nonconsecutive within a split, so iterate over the directories present on disk.

~~~text
underwater/
├── trainset/
├── testset/
├── README.md
├── full/
│   ├── train/
│   │   ├── 0003/
│   │   │   ├── gt.bmp
│   │   │   ├── g1.bmp
│   │   │   ├── g2.bmp
│   │   │   ├── g3.bmp
│   │   │   └── g4.bmp
│   │   └── ...
│   ├── val/
│   └── test/
├── subset/
│   ├── train/
│   ├── val/
│   └── test/
└── Generalization_test/
    ├── disk/
    │   ├── 0/
    │   └── 1/
    └── blade/
        ├── 0/
        └── 1/
~~~

## Generalization to unseen geometries

`Generalization_test/` contains two views (`0/` and `1/`) of each specimen. Its **4 groups, 20 images, and 16 input–target pairs** are separate from the plate counts above.

### Original acquisition numbers

Each view folder uses the same five filenames as the plate groups. The table maps those names to the original acquisition numbers in `Scimgs_<number>_<view>.bmp`. Paths are relative to `Generalization_test/`.

| Specimen | View | Folder | gt.bmp | g1.bmp | g2.bmp | g3.bmp | g4.bmp |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Disk | 0 | `disk/0/` | 00007 | 00008 | 00009 | 00010 | 00011 |
| Disk | 1 | `disk/1/` | 00007 | 00008 | 00009 | 00010 | 00011 |
| Blade | 0 | `blade/0/` | 00048 | 00049 | 00050 | 00051 | 00052 |
| Blade | 1 | `blade/1/` | 00048 | 00049 | 00050 | 00051 | 00052 |

> **Label provenance.** The original disk and blade filenames did not identify the reference or turbidity levels. The GT–G4 assignments were inferred from acquisition order and the progressive decrease in contrast and edge strength across all four views. Verify these assignments against the acquisition records before reporting results by turbidity level.

### Evaluation protocol

Train on the plate training split and select the model using the plate validation split. Freeze the model before evaluating the disk and blade. Keep both specimens out of training, fine-tuning, and model selection. Report results separately for each specimen and turbidity level, noting that each average covers only two views.

## Python examples

Run these examples from the directory containing this README with Python 3 and Pillow installed.

### Plate images

The example loads all four levels from the full training split. Set `version="subset"` to use the smaller dataset.

~~~python
from pathlib import Path
from PIL import Image

def iter_pairs(root, version="full", split="train"):
    folder = Path(root) / version / split
    for group in sorted(p for p in folder.iterdir() if p.is_dir()):
        with Image.open(group / "gt.bmp") as image:
            gt = image.convert("L")
        for level in ("g1", "g2", "g3", "g4"):
            with Image.open(group / f"{level}.bmp") as image:
                degraded = image.convert("L")
            yield group.name, level, degraded, gt

pairs = iter_pairs(".", version="full", split="train")
group_id, level, degraded, gt = next(pairs)
print(group_id, level, degraded.size, gt.size)
# 0003 g1 (512, 512) (512, 512)
~~~

### Disk and blade images

The iterator yields the specimen, view ID, turbidity level, degraded image, and reference image for each pair.

~~~python
from pathlib import Path
from PIL import Image

def iter_generalization(root):
    base = Path(root) / "Generalization_test"
    for shape in ("disk", "blade"):
        for view in (0, 1):
            folder = base / shape / str(view)
            with Image.open(folder / "gt.bmp") as image:
                gt = image.convert("L")
            for level in range(1, 5):
                name = f"g{level}.bmp"
                with Image.open(folder / name) as image:
                    degraded = image.convert("L")
                yield shape, view, f"g{level}", degraded, gt

print(sum(1 for _ in iter_generalization(".")))  # 16
~~~

## Recommendations for reproducible experiments

1. Use `train` for training, `val` for model selection and hyperparameter tuning, and `test` for final evaluation. Preserve the group assignments so that inputs sharing a reference stay in the same split.
2. Apply identical crops, flips, and rotations to each input and its reference. For models requiring 256 × 256 inputs, document whether you cropped or resized both images.
3. Compare models using the same dataset version, test split, and preprocessing. Report results for G1–G4 individually and specify how you computed the overall average.
