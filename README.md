# MY_CV_2026 Windows 11 GUI 运行说明

本仓库包含四个实验，其中实验二和实验四位于同一个子模块 `ex_2_4`。根目录提供两套通用推理/GUI 环境：

- `environment-infer-cpu.yml`: CPU 推理和 GUI 展示
- `environment-infer-gpu.yml`: CUDA 12.6 GPU 推理和 GUI 展示

这两套环境只用于已有模型推理和 GUI 展示，不包含训练、数据集准备、报告生成等依赖。

## 1. Windows 11 环境准备

先安装 Anaconda 或 Miniconda，并确保可以在 PowerShell 中使用 `conda`。

在本仓库根目录打开 PowerShell。后续命令均以仓库根目录为起点。

CPU 环境：

```powershell
conda env create -f environment-infer-cpu.yml
conda activate cv-infer-cpu
```

GPU 环境：

```powershell
conda env create -f environment-infer-gpu.yml
conda activate cv-infer-gpu
```

如果只需要展示界面和普通推理，优先使用 CPU 环境；如果需要 YOLO GPU 推理，使用 GPU 环境。

## 2. 环境检查

激活环境后运行：

```powershell
python -c "import tkinter; import cv2, torch, torchvision; from ultralytics import YOLO; import numpy, scipy, skimage; print('ok', 'cuda=', torch.cuda.is_available())"
```

CPU 环境中 `cuda= False` 是正常的。GPU 环境中如果显卡、驱动和 CUDA 轮子匹配，应显示 `cuda= True`。

## 3. 默认验证数据位置

各 GUI 的“打开图片/视频”对话框会默认定位到本仓库内的验证数据目录：

| 实验 | GUI | 默认目录 |
| --- | --- | --- |
| 实验一 | 传统指纹 GUI、深度指纹 GUI | `.\ex_1\datasets\FVC2004\DB1_B` |
| 实验二 | 车速/TTC GUI、YOLO 车速/TTC GUI | `.\ex_2_4\videos\predict_line` |
| 实验三 | 手写数字视频识别 GUI | `.\ex_3\data` |
| 实验四 | 车牌检测与识别 GUI | `.\ex_2_4\videos\check_number` |

## 4. 实验一 GUI

实验一位于 `ex_1`，包含传统指纹识别 GUI 和深度学习指纹验证 GUI。

```powershell
conda activate cv-infer-cpu
python .\ex_1\scripts\gui_traditional.py
```

深度学习 GUI：

```powershell
conda activate cv-infer-cpu
python .\ex_1\scripts\gui_deep.py
```

如果希望深度模型走 GPU，可将环境换成：

```powershell
conda activate cv-infer-gpu
```

## 5. 实验二 GUI

YOLO 版本 GUI 入口为：

```powershell
conda activate cv-infer-gpu
python .\ex_2_4\src\yolo_speed_ttc_gui.py
```

如果没有 NVIDIA GPU，也可以在 CPU 环境中运行 YOLO 版本，但推理速度会明显变慢：

```powershell
conda activate cv-infer-cpu
python .\ex_2_4\src\yolo_speed_ttc_gui.py
```

## 6. 实验三 GUI

实验三位于 `ex_3`，手写数字视频识别 GUI 入口为：

```powershell
conda activate cv-infer-cpu
python .\ex_3\src\main.py
```

如果选择 CNN 模型并希望使用 GPU，可改用：

```powershell
conda activate cv-infer-gpu
python .\ex_3\src\main.py
```

## 7. 实验四 GUI

实验四位于 `ex_2_4`，车牌检测与识别 GUI 入口为：

```powershell
conda activate cv-infer-gpu
python .\ex_2_4\src\license_plate_gui.py
```

没有 NVIDIA GPU 时可使用 CPU 环境：

```powershell
conda activate cv-infer-cpu
python .\ex_2_4\src\license_plate_gui.py
```

## 8. 常见问题

如果 PowerShell 提示找不到 `conda`，请先打开 Anaconda Prompt，或执行：

```powershell
conda init powershell
```

然后重新打开 PowerShell。

如果 GUI 提示找不到模型文件，请确认对应子模块的 `models` 或 `model` 目录中已有训练好的权重文件。本通用环境只负责运行，不会自动训练或下载模型。
