# Model-Training-and-Evaluation
# Image Classification Using Transfer Learning

## Overview

This project implements an image classification system using transfer learning with four state-of-the-art deep learning architectures: ResNet50V2, MobileNetV2, DenseNet121, and EfficientNetB0. The models are trained and evaluated on images collected under both Controlled Environment and On-Field conditions to compare their classification performance and robustness.

## Features

* Transfer learning using pretrained ImageNet weights
* Comparison of multiple CNN architectures
* Image preprocessing and normalization
* Training, validation, and testing pipelines
* Performance evaluation across different environments
* Model saving and deployment-ready workflow

## Dataset

The dataset consists of three image classes organized into:

* Controlled Environment

  * Train
  * Test
* On Field

  * Train
  * Test

A 10% validation split is used during training.

## Models Used

* ResNet50V2
* MobileNetV2
* DenseNet121
* EfficientNetB0

## Technologies

* Python
* TensorFlow / Keras
* Google Colab
* Transfer Learning
* Deep Learning
* Computer Vision

## Methodology

1. Load and preprocess image datasets.
2. Normalize images using ImageDataGenerator.
3. Apply transfer learning with pretrained CNN models.
4. Freeze base model layers and train custom classification layers.
5. Evaluate performance on test datasets.
6. Compare model accuracy and generalization capability.

## Results

The project evaluates and compares the performance of different transfer learning architectures under controlled and real-world conditions, helping identify the most effective model for image classification tasks.

## Future Enhancements

* Hyperparameter tuning
* Data augmentation
* Fine-tuning pretrained layers
* Real-time image classification application
* Model deployment using Flask or Streamlit

