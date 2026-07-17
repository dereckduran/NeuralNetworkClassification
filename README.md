# Artificial Neural Networks - Fashion MNIST Classification

A practical tutorial on building and training Artificial Neural Networks (ANNs) for image classification using the Fashion MNIST dataset.

## Overview

This notebook demonstrates how to build, train, and evaluate neural network models using TensorFlow/Keras. The objective is to classify fashion items (clothing and accessories) from images into 10 different categories.

## Dataset

**Fashion MNIST** is a collection of 70,000 grayscale images of fashion items:
- **Training set**: 60,000 images (28×28 pixels)
- **Test set**: 10,000 images (28×28 pixels)
- **Classes**: 10 categories
  - T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot

## Models Built

### Model 1 - Simple ANN
- Flatten layer (784 nodes)
- Hidden layer (64 nodes, ReLU activation)
- Output layer (10 nodes, Softmax activation)
- **Test Accuracy**: ~88%

### Model 2 - Extended Training
- Same architecture as Model 1
- Trained for 30 epochs (vs. 10)
- Custom learning rate (0.001)
- **Test Accuracy**: ~88.6%

### Model 3 - Deeper Network (Best Performer)
- Flatten layer
- Hidden layer 1 (128 nodes, ReLU activation)
- Hidden layer 2 (64 nodes, ReLU activation)
- Output layer (10 nodes, Softmax activation)
- **Test Accuracy**: ~89.7%

## Key Concepts Covered

- Data loading and preprocessing (normalization)
- Sequential model architecture
- Layer types: Flatten, Dense
- Activation functions: ReLU, Softmax
- Loss function: Categorical Crossentropy
- Optimizer: Adam
- Evaluation metrics: Accuracy, Classification Report, Confusion Matrix
- Overfitting detection and analysis

## Usage

1. Ensure TensorFlow 2.19+ is installed
2. Run the notebook cells sequentially
3. Models train quickly (~4-9s per epoch)
4. Visualizations include sample images and confusion matrices

## Key Findings

- **Best performing class**: Trouser (98% F1-score)
- **Worst performing class**: Shirt (60-70% F1-score)
- **Overfitting pattern**: Training accuracy improved with more epochs, but validation accuracy plateaued
- Increasing model depth (additional hidden layers) improved test accuracy slightly

## Files Required

- `ArtificialNeuralNetworks.ipynb` - The main notebook

## Dependencies

- TensorFlow/Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
