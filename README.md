# CNN Audio Classification

## Overview

A PyTorch-based Convolutional Neural Network (CNN) for spoken word classification using audio spectrograms.

## Methodology

- Audio preprocessing and spectrogram generation from WAV files using Short-Time Fourier Transform (STFT).
- CNN architecture development with 8 convolutional layers, Batch Normalization, ReLU activation, Max Pooling, and Fully Connected layers for 30-class classification.
- Model training using the Adam optimizer and Negative Log-Likelihood (NLL) loss, with a learning rate of 0.001 over 10 epochs.
- Model evaluation on a validation set, achieving 88%–93% accuracy, followed by predictions on unseen test samples.
