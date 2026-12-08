---
slug: denoising-autoencoder
title: Learning to reconstruct images through noise.
summary: A small PyTorch autoencoder, evaluated with fixed noise, validation-only checkpoint selection and a Gaussian-blur baseline.
category: vision
kind: University coursework — portfolio extension
period: ECE4179 coursework · revised December 2026
reviewed: "2026-12-08"
role: Model implementation, training & reproducible evaluation
tools:
- Python
- PyTorch
- NumPy
- Matplotlib
order: 56
image: assets/images/autoencoder-test-psnr.webp
image_alt: Bar chart comparing mean PSNR of 16.67 dB for noisy input, 24.49 dB for Gaussian blur and 26.94 dB for the autoencoder on 270 reserved test images.
image_caption: Actual output from the revised experiment. Higher PSNR is better; all methods use the same fixed noisy inputs and clean targets.
featured: false
draft: false
repository: https://github.com/aravindsudheer01-arch/computer-vision-coursework/tree/main/denoising-autoencoder
gallery:
- src: assets/images/autoencoder-learning-curve.webp
  alt: Training and fixed-noise validation MSE over 30 epochs, with the selected checkpoint marked at epoch 30.
  caption: Actual training history. Only validation loss selects the checkpoint; the test set is evaluated after training. Training loss is measured online while weights change.
sources:
- label: Executed autoencoder notebook
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/denoising-autoencoder/denoising_autoencoder.ipynb
- label: Coursework provenance and contribution breakdown
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/denoising-autoencoder/CONTRIBUTIONS.md
- label: Measured results and experiment configuration
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/denoising-autoencoder/results/metrics.json
- label: Evaluation tests and repeatability checks
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/denoising-autoencoder/verification.json
---

## Coursework context
This project began as Monash University ECE4179 Assignment Task 2 in 2025. The course supplied the grayscale face dataset, denoising task, architecture guidance, noise scale and code scaffold. It also specified the PSNR evaluation exercise. This is an implementation of an established denoising-autoencoder approach, not a new architecture.

## What I added in the submission
I implemented dataset access and noisy-clean image pairs, selected a 128-feature bottleneck, defined the network layers and completed the forward, training, evaluation and prediction methods. I also generated loss curves, reconstruction comparisons and per-image PSNR measurements.

The model is deliberately small: a fully connected encoder maps a 32×32 grayscale image from 1,024 pixels to 128 features, then a decoder reconstructs 1,024 pixels. Batch normalisation and LeakyReLU are used in the encoder; sigmoid bounds the output to [0,1]. It is a dense autoencoder, not a convolutional network.

## What changed for the portfolio
The December 2026 revision corrects the original evaluation: validation data now selects the best checkpoint, while test evaluation happens after training. Training still receives fresh Gaussian noise, but validation and test each use a separate fixed noise realisation. The same test predictions feed the metrics and figures.

The revision records seeds, split indices, dataset checksum and package versions; saves and reloads the selected model; and adds a fixed Gaussian-blur baseline, per-image measurements and nine focused tests. The original model architecture is retained. Cleanup, evaluation fixes, tests and documentation were prepared with AI assistance after the coursework. The original submission and template remain unchanged.

## Technical approach
The 1,800 supplied images are resized from 64×64 to 32×32 and divided into 1,260 training, 270 validation and 270 test examples using a fixed seed. Exact duplicate images are checked before splitting. Noise with standard deviation 0.15 is added, then clipped to the valid pixel range.

The model trains for 30 epochs with Adam and the original summed-MSE optimisation. Reported MSE is normalised per pixel. PSNR is calculated for each image and then averaged in dB. The Gaussian baseline uses a fixed 3×3 kernel and is not tuned against the test results.

## Results & evidence
The revised autoencoder achieves **26.94 dB mean PSNR** on the reserved 270-image test split, compared with **24.49 dB** for Gaussian blur and **16.67 dB** for the noisy input. That is a **2.45 dB gain over this baseline** under the tested conditions. The best validation checkpoint is epoch 30, with validation MSE approximately 0.002149.

The screenshots are computed experiment charts. Nine tests cover split separation, duplicate rejection, fixed versus fresh noise, known PSNR values, short-batch MSE weighting, the blur operation, validation checkpoint selection and checkpoint reload. Repeating the experiment through the notebook reproduces the CLI metrics in the tested CPU environment.

## Limitations
This experiment uses one training seed and one synthetic noise level. The split is image-level: subject identities were not supplied, so unseen-person generalisation is not established. The earlier coursework already used this dataset; this revised split is reserved within the experiment, not an external benchmark.

Reconstruction can smooth fine detail. The results do not establish real-camera-noise performance or superiority to modern denoisers. Raw course data, trained weights and face-image examples are not redistributed in the public repository; the published screenshots show numerical evidence only.
