# CNN Audio Classification

## Overview

A deep learning project focused on classifying spoken words from audio recordings using a Convolutional Neural Network (CNN).

The project uses the Google Speech Commands dataset, consisting of 30 spoken-word categories, and implements an audio classification pipeline using PyTorch.

## Methodology

- Audio preprocessing and conversion of WAV files into spectrograms using Short-Time Fourier Transform (STFT).
- Spectrogram log transformation, Z-score normalization, and fixed-length input preparation.
- Design and implementation of a CNN architecture combining convolutional layers, Batch Normalization, ReLU activations, and Max Pooling.
- Integration of fully connected layers for 30-class classification.
- Model training using Adam optimization and Negative Log-Likelihood (NLL) loss.
- Model evaluation on a validation set, achieving approximately 88%–93% accuracy after 10 epochs.
- Generation of predictions for the test set.

## Collaboration

Developed in collaboration with CUCUMBER AN OrSN COMPANY.
