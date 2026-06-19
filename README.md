# Image Classification Project

## Overview

This project implements an Image Classification Model using TensorFlow and the MNIST dataset. The model is trained to recognize handwritten digits from 0 to 9.

## Dataset

The MNIST dataset contains:

* 60,000 training images
* 10,000 testing images
* 10 classes (digits 0–9)

Each image is a grayscale image of size 28×28 pixels.

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy

## Model Architecture

* Flatten Layer
* Dense Layer (128 neurons, ReLU activation)
* Output Layer (10 neurons)

## Training Details

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 5

## Results

* Training Accuracy: 98.61%
* Test Accuracy: 97.68%

## How to Run

Install dependencies:

pip install tensorflow numpy

Run the project:

python image_classifier.py

## Conclusion

This project demonstrates the use of Artificial Intelligence and Deep Learning for image classification. The trained model successfully classifies handwritten digits with an accuracy of 97.68%.
