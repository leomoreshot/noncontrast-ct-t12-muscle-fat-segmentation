# 平扫 CT 肌肉与脂肪自动分割（T12 水平）

从平扫 CT 中自动分割骨骼肌、皮下脂肪（SAT）、内脏脂肪（VAT）与肌内脂肪，并计算 **T12 单层**身体成分指标。

> **代码来源与致谢**：本项目改编自 [mazurowski-lab/CT-Muscle-and-Fat-Segmentation](https://github.com/mazurowski-lab/CT-Muscle-and-Fat-Segmentation)。感谢原作者 Yaqian Chen、Hanxue Gu、Yuwen Chen、Jicheng Yang、Haoyu Dong、Joseph Y. Cao、Adrian Camarena、Christopher Mantyh、Roy Colglazier、Maciej Mazurowski 的开源工作。
> 原论文：*Automated Muscle and Fat Segmentation in Computed Tomography for Comprehensive Body Composition Analysis*（[arXiv:2502.09779](https://arxiv.org/abs/2502.09779)）。

## 与原版的差异

| 项 | 原版 | 本版 |
|----|------|------|
| 分析水平 | L3 单层 2D + T12–L4 三维 | **T12 单层 2D** |
| 椎体检测 | T12 / L3 / L4 | 仅 T12 |
| 默认 body_composition_type | both | 2D |
| 默认 checkpoint_type | best | final |

## 环境安装

> 完整步骤见 `部署指南.md`。两个关键点：
> - **GPU 版 torch**：Windows 上 `pip install torch` 默认装 CPU 版，需指定 CUDA 源：
>   ```bash
>   pip install torch==2.5.1 torchvision==0.20.1 --index-url https://download.pytorch.org/whl/cu121
>   ```
> - 其余依赖（已验证版本）：
>   ```bash
>   pip install nnunetv2==2.6.4 totalsegmentator==2.12.0 nibabel==5.4.0 batchgenerators==0.25.1 SimpleITK==2.5.3 pandas==2.2.3 numpy==2.2.6 matplotlib==3.10.1
>   ```

## 模型权重

- **肌肉/脂肪 nnUNet 权重**（`checkpoint_final.pth`，约 848MB）：从 [Google Drive](https://drive.google.com/drive/folders/1q3_v4a-P9hIAphnOhhuSoL5FcJ7IIsDX?usp=sharing) 下载，放到 `nnUNetTrainer__nnUNetResEncUNetXLPlans__2d/fold_5/checkpoint_final.pth`（仓库 git 中不含权重）。
- **TotalSegmentator 权重**：首次运行自动下载（约 3.2GB，需联网）。

## 使用

```bash
# 单个文件
python predict_muscle_fat.py --input patient001.nii.gz --output results/

# 整个文件夹
python predict_muscle_fat.py --input dataset/images/ --output results/
```

注意：
- **必须在仓库根目录下运行**（脚本按相对路径找权重）。
- **输出目录不要和输入放同一目录**（否则分割结果会用同名覆盖输入）。

### 命令行参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--input` | 输入 NIfTI 文件或文件夹 | demo |
| `--output` | 输出目录 | results |
| `--checkpoint_type` | 使用 `best` 或 `final` 权重 | final |
| `--body_composition_type` | `2D` / `3D` / `both` / `None` | 2D |
| `--save_probabilities` | 是否保存概率图 | False |
| `--overwrite` | 覆盖已有预测 | False |
| `--maxprocesses` | 预处理/导出的并行进程数 | 4 |

## 输出结构

```
<输出目录>/
├── <文件名>.nii.gz                         # 肌肉/脂肪分割（1=肌肉 2=SAT 3=VAT 4=肌内脂肪）
├── <文件名>_vertebrae_segmentation/
│   └── vertebrae_T12.nii.gz                # T12 椎体掩膜
└── body_composition_2d.csv                 # T12 单层指标
```

## 指标（T12 单层）

| 指标 | 说明 |
|------|------|
| `muscle_area_mm2` | 肌肉面积 |
| `muscle_density_hu` | 肌肉平均密度（HU） |
| `sfat_area_mm2` | 皮下脂肪面积 |
| `vfat_area_mm2` | 内脏脂肪面积 |
| `mfat_area_mm2` | 肌内脂肪面积 |
| `total_fat_area_mm2` | 总脂肪面积 |
| `body_area_mm2` | 身体总面积 |

## 输入要求

- NIfTI 格式（`.nii.gz`）
- 轴位方向
- 图像需覆盖 T12 椎体（否则椎体检测会缺失）

## 许可

原项目采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 许可，本改编版沿用相同许可，仅供非商业用途。
