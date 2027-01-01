# CNN Image Classification

Deep Learning – Assignment 2  
Jordan University of Science and Technology (JUST)

## Project Overview

This project implements a Convolutional Neural Network (CNN) using PyTorch to classify images into three categories:

- Airplane
- Ship
- Truck

The project investigates the impact of hyperparameters, network architecture, regularization, pooling techniques, and activation functions on classification performance and generalization.

## Dataset

The dataset contains 907 RGB images distributed across three subsets:

| Dataset Split | Number of Images |
|---|---:|
| Training | 608 |
| Development | 149 |
| Testing | 150 |
| **Total** | **907** |

Images were converted to RGB, transformed into tensors, and normalized using statistics calculated from the training set.

## CNN Architecture

| Layer | Configuration |
|---|---|
| Input | 32 × 32 RGB |
| Conv1 | 8 filters, 3 × 3 |
| Conv2 | 16 filters, 3 × 3 |
| Max Pooling | 2 × 2 |
| Conv3 | 32 filters, 5 × 5 |
| Average Pooling | 2 × 2 |
| Flatten | 2048 features |
| Fully Connected | 64 neurons |
| Output | 3 classes |

Batch Normalization and ReLU are applied after each convolutional layer in the baseline architecture.

## Experiments

- Hyperparameter tuning
- Early stopping and patience analysis
- Dropout configurations
- Convolutional filter configurations
- Max, Average, and L2 pooling
- Batch Normalization analysis
- ReLU vs. Tanh activation functions
- Individual and mean feature map visualization

## Training Configuration

| Parameter | Selected Value |
|---|---|
| Optimizer | Adam |
| Loss Function | Cross-Entropy Loss |
| Learning Rate | 0.001 |
| Batch Size | 16 |
| Epochs | 30 |

## Results

| Metric | Accuracy |
|---|---:|
| Best Development Accuracy During Tuning | **81.88%** |
| Development Accuracy After Retraining | 77.85% |
| Final Test Accuracy After Retraining | **78.67%** |

The tuning and final retraining results were obtained from separate training runs.

## Key Findings

- Dropout did not improve the baseline performance in the tested configurations.
- Increasing the number of filters did not guarantee better generalization.
- Batch Normalization improved classification accuracy.
- ReLU performed better than Tanh.
- The highest development accuracy did not always correspond to the highest test accuracy.

## Feature Map Visualization

Feature maps were visualized across all three convolutional layers to investigate hierarchical feature extraction:

- **Conv1:** Edges, colors, and simple textures.
- **Conv2:** Contours and intermediate patterns.
- **Conv3:** Higher-level and localized feature representations.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Google Colab

## Repository Contents

- `CNN_Classification.ipynb` — Model implementation, training, evaluation, and experiments.
- `dataset/` — Training, development, and testing images.
- `Report.pdf` — Detailed experimental results and feature map visualizations.
- `README.md` — Project documentation.

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Configure the dataset paths.
4. Run the notebook cells sequentially.

## Contributors

- Deyaa Bassam Mohammad Harhasheh
- Sadeel Ali Khalaf Alquraan

## Academic Purpose

This project was developed as part of the Deep Learning course at Jordan University of Science and Technology to explore CNN architectures, model optimization, and image classification.
