# Corruption-Aware Frozen Feature Augmentation

A computer vision research project investigating robustness in 10-way, 5-shot CIFAR-10 classification using frozen ImageNet-pretrained ResNet-50 features and L2-regularized logistic regression.

## Methods
Baseline, brightness FroFA, original hybrid, clean-anchored weighted hybrid, matched FroFA and image-only augmentation.

## Results (extended experiment)
| Method | Clean accuracy (%) | Mean corrupted accuracy (%) |
|---|---:|---:|
| Baseline | 72.42 | 63.10 |
| FroFA | 73.26 | 64.11 |
| Original Hybrid | 69.68 | 63.25 |
| Weighted Hybrid | 72.42 | 64.87 |
| Matched FroFA | 73.02 | 64.09 |
| Image Only | 69.92 | 63.53 |

Weighted Hybrid improved mean corrupted accuracy by 0.75 percentage points over FroFA while losing 0.84 points of clean accuracy. Statistical superiority is not established.

## Run
Open the notebooks in Google Colab, select a GPU runtime and run all cells. CIFAR-10 and pretrained weights download automatically. Each experiment uses five episodes, 50 support and 200 validation images per episode, and 1,000 held-out test images with three corruption variants. The extended experiment uses a separate test subset.

## References
- [Frozen Feature Augmentation for Few-Shot Image Classification (CVPR 2024)](https://arxiv.org/abs/2403.10519)
- [Benchmarking Neural Network Robustness to Common Corruptions and Perturbations](https://arxiv.org/abs/1903.12261)
- [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)

## Limitations and future work
Evaluate more episodes, datasets, encoders and corruption severities; compare all methods under identical tuning objectives and explore adaptive weighting.
