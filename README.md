# CNN Audio Classification

A PyTorch-based Convolutional Neural Network (CNN) for spoken word classification using audio spectrograms.

### Methodology

- **Audio preprocessing:** Converted WAV files into spectrogram representations using Short-Time Fourier Transform (STFT).
- **CNN architecture:** Built an 8-layer CNN with Batch Normalization, ReLU activation, and Max Pooling.
- **Classification:** Designed Fully Connected layers for 30-class spoken word classification.
- **Model training:** Trained using the Adam optimizer and Negative Log-Likelihood (NLL) loss, with a learning rate of 0.001 over 10 epochs.
- **Model evaluation:** Achieved 88%–93% validation accuracy and generated predictions for unseen test samples.

## Collaboration

Developed in collaboration with CUCUMBER an OrSN Company.
