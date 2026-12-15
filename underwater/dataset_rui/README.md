# 水下散斑图像数据集

本数据集用于研究不同水体浑浊度下的散斑图像复原。数据集以带裂纹的平板为训练和常规评测对象，另提供圆盘（disk）和叶片（blade）图像，用于测试模型对未见几何形状的泛化能力。

每组包含一张清水参考图（GT）和同一视野下的四张退化图（G1–G4）。训练时，将一张退化图作为输入，将同组的 GT 作为复原目标。

所有图片均为 **512 × 512 像素、8 位单通道灰度 BMP**。画面中的平板覆盖人工散斑，拍摄角度和取景范围有所变化。部分画面只包含平板局部，裂纹可能不在视野内或因浑浊而难以辨认。GT 表示清水参考图，不能当作裂纹分割掩膜使用。

## 平板数据划分

| 版本 | 分区 | 组数 | 图片数（含 GT） | 退化图与 GT 配对数 |
| --- | --- | ---: | ---: | ---: |
| 完整集 full | train | 160 | 800 | 640 |
| 完整集 full | val | 40 | 200 | 160 |
| 完整集 full | test | 40 | 200 | 160 |
| **完整集合计** | | **240** | **1,200** | **960** |
| 子集 subset | train | 80 | 400 | 320 |
| 子集 subset | val | 20 | 100 | 80 |
| 子集 subset | test | 20 | 100 | 80 |
| **子集合计** | | **120** | **600** | **480** |

每组的 4 张退化图共用 1 张参考图，因此每组有 5 张图片，可构成 4 对输入与目标。只使用某一个浑浊等级时，配对数等于组数。

**完整集和子集应分开使用。** 子集用于较小规模的对比或消融实验。其 600 张图片均与完整集中同分区、同编号、同文件名的图片内容一致。合并两个版本会重复计入样本。完整集的 1,200 个文件经 SHA-256 校验，未发现内容完全相同的文件。

## 目录结构与平板文件命名

以下以完整集训练分区中的一组为例。两个版本均使用相同的目录结构。

~~~text
dataset_rui/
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
└── Generalization_experiment_test/
    ├── disk/
    │   ├── 0/
    │   └── 1/
    └── blade/
        ├── 0/
        └── 1/
~~~

- **gt.bmp** 为清水条件下的参考图。
- **g1.bmp 至 g4.bmp** 分别对应 G1 至 G4 四个浑浊等级，按浑浊程度由低到高排列。等级编号表示相对顺序，数据中未提供对应的实测浊度值。
- **四位数目录名** 表示样本组编号。分区内的编号可以不连续，读取时请遍历实际目录。

## 跨几何形状泛化测试

`Generalization_experiment_test/` 单独存放圆盘和叶片数据。每种试件下的 `0/` 和 `1/` 分别对应两个视图，每个视图包含 5 张图片。共计 **4 组、20 张图片**，按下表可组成 **16 对**退化图与参考图。这 20 张图片单独统计，不计入平板完整集或子集。

### 文件命名与原始编号对照

视图目录使用一位数字命名，例如 `Generalization_experiment_test/disk/0/`。每个视图目录均包含 `gt.bmp`、`g1.bmp`、`g2.bmp`、`g3.bmp`、`g4.bmp`。用同一目录中的 `gt.bmp` 作为四张退化图的参考。下表列出重命名前的采集序号，原文件名格式为 `Scimgs_序号_视图.bmp`。

| 试件 | 视图 | 相对目录 | GT | G1 | G2 | G3 | G4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 圆盘 | 0 | disk/0 | 00007 | 00008 | 00009 | 00010 | 00011 |
| 圆盘 | 1 | disk/1 | 00007 | 00008 | 00009 | 00010 | 00011 |
| 叶片 | 0 | blade/0 | 00048 | 00049 | 00050 | 00051 | 00052 |
| 叶片 | 1 | blade/1 | 00048 | 00049 | 00050 | 00051 | 00052 |

> **等级说明**　原始文件名没有显式标注 GT 或浑浊等级。四组图像的对比度和边缘强度均随序号递减，上表据此按 GT、G1、G2、G3、G4 的顺序推定。正式报告分等级结果前，请用采集记录核实。

### 评测方法

使用平板训练集训练模型，在平板验证集上选定模型并固定参数，再分别评测圆盘和叶片。为评估未见几何形状上的表现，避免使用这两种试件的数据训练、微调或选择模型。建议分别报告两种试件在各等级下的结果。每种试件每个等级只有两个视图，解读平均值时应注明样本量。

## Python 读取示例

### 平板数据

在包含本 README 的目录运行以下代码。示例使用 Python 3 和 Pillow，按组读取完整训练集的四个等级。如需读取子集，可将 full 改为 subset。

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

### 泛化测试数据

下面的示例按上表推定的顺序读取同一视图的图像。每次返回试件名称、视图编号、退化等级、退化图和参考图。

~~~python
from pathlib import Path
from PIL import Image

def iter_generalization(root):
    base = Path(root) / "Generalization_experiment_test"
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

## 实验使用建议

1. 使用 train 训练模型，使用 val 选择模型和超参数，最后使用 test 报告结果。保留现有分区，避免同一张 GT 对应的不同退化图跨分区出现。
2. 对输入和 GT 使用相同的裁剪位置、翻转方向和旋转角度。若模型需要 256 × 256 输入，请在加载时同步处理两张图片，并在实验中注明裁剪或缩放方式。
3. 对比不同模型时，保持数据版本、测试分区和预处理方式一致。建议分别报告 G1–G4 的结果，并说明总体指标的平均方式。
