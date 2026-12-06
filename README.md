# CNN Audio Classification

## Overview

A PyTorch-based Convolutional Neural Network (CNN) for spoken word classification using audio spectrograms.

## Methodology

- Audio preprocessing and spectrogram generation from WAV files using Short-Time Fourier Transform (STFT), log-magnitude scaling, fixed-length padding or truncation, and Z-score normalization.
- CNN architecture comprising 8 convolutional layers with Batch Normalization, ReLU activation, and Max Pooling, followed by 3 Fully Connected layers for 30-class classification.
- Model training using the Adam optimizer and Negative Log-Likelihood (NLL) loss, with a learning rate of 0.001 over 10 epochs.
- Model evaluation on a validation set, with accuracy ranging from 88% to 93%, followed by predictions on the test set.

## Usage

Run `main.py` to train the model and generate `test_y`, containing the predicted class for each test audio file.
