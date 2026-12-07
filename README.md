# Handwritten Digit Recognition using PyTorch

## 1. Introduction

This project implements a Convolutional Neural Network (CNN) using PyTorch to recognize handwritten digits from the MNIST dataset.

The project demonstrates a basic Deep Learning workflow, including data preparation, model construction, training, evaluation, and result visualization.

## 2. Dataset

The MNIST dataset consists of:
- 60,000 training images.
- 10,000 testing images.
- 10 digit classes (0–9).
- Image size: 28 × 28 pixels.
- Grayscale images.

## 3. Model Architecture

A Convolutional Neural Network (CNN) is implemented using PyTorch.

The model uses convolutional layers, activation functions, pooling layers, and fully connected layers to classify handwritten digits.

## 4. Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## 5. Experimental Results

The model achieves the following results on the MNIST test dataset:

| Metric | Result |
|---|---:|
| Test Loss | 0.0322 |
| Test Accuracy | 98.92% |
| Correct Predictions | 9,892 / 10,000 |

## 6. Project Structure

```text
pytorch-mnist-cnn/
├── notebooks/
│   └── MNIST_CNN.ipynb
├── figures/
├── src/
│   └── model.py
├── README.md
└── requirements.txt
```

## 7. How to Run

1. Open the notebook in Google Colab.
2. Run the cells sequentially.
3. The MNIST dataset will be downloaded automatically through Torchvision.
4. Train and evaluate the CNN model.
5. Visualize prediction results.

## 8. Author

PyTorch Introduction – Project 1
