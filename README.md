# CV-Lab13
# Lab 13: Vision Transformer (ViT) vs. CNN

**Name:** Amna Ali

This lab compares a small CNN and a Mini Vision Transformer, and checks how each behaves when the spatial structure of an image is broken.

## Dataset

A 4-class subset of CIFAR-10 (airplane, automobile, bird, cat): 2,000 training images and 500 test images. It downloads automatically.

## Models

| | Model A: CNN | Model B: Mini-ViT |
|---|---|---|
| Structure | 3 × (Conv2D, ReLU, MaxPool) + linear head | 2 Transformer encoder blocks + linear head |
| Details | 32, 64, 128 filters | 4 × 4 patches (64), embedding 32, 2 heads, [CLS] token |

Both use Adam (learning rate 0.001), batch size 64 and 10 epochs. The random seed is `D1 × 10 + D2`, taken from the registration number.

## Experiment

Both models train on normal images only. They are then tested on:

1. The original test images
2. Patch-shuffled test images (a 4 × 4 grid of blocks, randomly rearranged)

![Shuffle examples](results/shuffle_examples.png)

## Results

The results table is in [results/results.md](results/results.md).

## How to run

```bash
pip install torch torchvision numpy matplotlib jupyter
jupyter notebook Lab_13_ViT_vs_CNN.ipynb
```

Set `D1` and `D2` in the first code cell, then run all cells.
