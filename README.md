# Brain Tumor Detection Using CNN

## Project Overview

This project builds a deep learning model that detects brain tumors from MRI images using Convolutional Neural Networks (CNN).

The model learns visual patterns from brain MRI scans and classifies them into two categories:

* Tumor present
* No tumor

This type of system can assist medical professionals by providing automated image analysis.

## Dataset

The dataset consists of brain MRI images organized into two folders:

* **yes** → MRI images containing brain tumors
* **no** → MRI images without tumors

Directory structure:

brain_tumor_dataset/
yes/
no/

Each image is resized and normalized before being used for training.

## Objectives

* Build a CNN model for medical image classification
* Train the model on brain MRI images
* Evaluate model performance
* Visualize predictions and training results

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Jupyter Notebook

## Project Workflow

1. Load and preprocess image data
2. Split dataset into training and testing sets
3. Build CNN architecture
4. Train the model
5. Evaluate model performance
6. Visualize training results
7. Test predictions on new images

## CNN Architecture

Typical layers used:

* Convolution layers
* MaxPooling layers
* Flatten layer
* Dense layers
* Sigmoid output for binary classification

## Example Output

* Accuracy and loss curves
* Sample predictions
* Tumor / No Tumor classification results

## Author
jaafar alhourani
