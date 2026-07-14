# Common Inference Environments

本仓库根目录提供两个轻量通用环境，只面向三个子模块的已有模型推理和 GUI 展示：

- `environment-infer-cpu.yml`: CPU 推理/GUI
- `environment-infer-gpu.yml`: CUDA 12.6 GPU 推理/GUI

它们不包含训练、数据集准备、实验报告生成等依赖，例如 `python-docx`、`pymupdf`、`matplotlib`、`pandas` 等。如需运行训练或报告脚本，请继续使用各子模块自己的环境文件或按需追加依赖。

## 创建环境

CPU:

```powershell
conda env create -f environment-infer-cpu.yml
conda activate cv-infer-cpu
```

GPU:

```powershell
conda env create -f environment-infer-gpu.yml
conda activate cv-infer-gpu
```

## 快速检查

```powershell
python -c "import tkinter; import cv2, torch, torchvision; from ultralytics import YOLO; import numpy, scipy, skimage; print('ok', 'cuda=', torch.cuda.is_available())"
```

## GUI 入口

实验一：

```powershell
cd ex_1
python scripts/gui_traditional.py
python scripts/gui_deep.py
```

实验二/四：

```powershell
cd ex_2_4
python src/yolo_speed_ttc_gui.py
python src/license_plate_gui.py
python src/speed_ttc_gui.py
```

实验三：

```powershell
cd ex_3
python src/main.py
```
