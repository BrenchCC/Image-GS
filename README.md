# Image-GS

使用 2D 高斯泼溅(2D Gaussian Splatting)对单张图像进行表示与重建的自学习项目。受 3D Gaussian Splatting 启发,将一张图像建模为一组可学习的二维高斯分布,每个高斯拥有中心坐标、旋转角度、缩放尺度和颜色,通过梯度下降拟合后可渲染出重建图像,并支持超分辨率渲染。

## 核心思路

- **参数化**:每张图像被表示为 `N` 个二维高斯,可学习参数为中心点 `u`、旋转角 `t`、缩放 `s`、颜色 `c`。
- **重要性采样**:基于图像梯度采样初始高斯位置,使高斯集中在边缘等高频区域;训练中再基于像素级 L1 误差动态增补高斯。
- **Top-k 加权渲染**:对每个查询点取概率最大的 `k` 个高斯加权混合其颜色,降低计算量。
- **分块计算**:`gaussian_2d` 按批次分块计算概率密度,减少显存占用。

## 项目结构

```
Image-GS/
├── train.py             # 训练脚本:拟合图像并周期性保存重建结果
├── evaluate.py          # 图像质量评估(PSNR / SSIM / UIQM / UCIQE)
├── model/
│   ├── model.py         # ImageGS 模型:高斯参数定义与颜色计算
│   ├── gaussian.py      # 2D 高斯概率密度计算(分块处理)
│   ├── render.py        # 高斯泼溅渲染与图像保存
│   └── utils.py         # 图像读取、梯度计算、坐标采样等工具
└── data/                # 示例图像
```

## 快速开始

1. 修改 `train.py` 中的 `filename` 指向待拟合的图像。
2. 运行训练:

   ```bash
   python train.py
   ```

3. 训练过程中每 250 轮会在 `./tmp/` 目录下保存重建图像。

## 依赖

- PyTorch
- torchvision
- NumPy
- Pillow
- scikit-image(用于 `evaluate.py` 的指标计算)
