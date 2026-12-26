# Cat vs. Dog Image Classification

Binary image classification in PyTorch, comparing a CNN built from scratch with three pretrained architectures.

## Overview
The goal is to classify an image as **cat** or **dog**, and to measure how much transfer learning improves on a small custom network, relative to model size.

## Models
| Model | Type | Key idea | Parameters | Test accuracy |
|---|---|---|---|---|
| Custom CNN | From scratch | 3 conv layers, ReLU, MaxPool, Dropout | ~24K | 76.60% |
| MobileNetV2 | Pretrained | Depthwise separable convolutions | ~2.2M | 94.50% |
| EfficientNet-B0 | Pretrained | Compound scaling | ~4M | 93.50% |
| ResNet18 | Pretrained | Residual connections | ~11M | **94.67%** |

## Training
- Loss: `BCEWithLogitsLoss`
- Early stopping
- Hyperparameter search

## Key findings
- The pretrained models beat the custom CNN by about 17–18 percentage points.
- ResNet18 reached the highest test accuracy.
- MobileNetV2 came within 0.17 points of ResNet18 with about one fifth of the parameters, making it a strong choice when size matters.

## Tech stack
Python, PyTorch, torchvision, Google Colab

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Set the dataset path.
3. Run the cells in order.
