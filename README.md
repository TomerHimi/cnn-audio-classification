# CNN Audio Classification

## Overview

A supervised deep learning project implementing a Convolutional Neural Network (CNN) using PyTorch to classify spoken words from audio recordings represented as spectrograms.

## Methodology

- Audio preprocessing and spectrogram generation from WAV files using Short-Time Fourier Transform (STFT).
- CNN architecture development with 8 convolutional layers, Batch Normalization, ReLU activation, and Max Pooling.
- Classification using Fully Connected layers to predict 30 spoken word categories.
- Model training using Adam optimizer and Negative Log-Likelihood (NLL) loss, with a learning rate of 0.001 over 10 epochs.
- Model evaluation on a validation set, achieving 88%–93% accuracy, followed by predictions on unseen test samples.
