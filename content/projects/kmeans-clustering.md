---
slug: kmeans-clustering
title: From image pixels to colour and spatial clusters.
summary: A NumPy implementation of K-means, comparing colour palettes, reconstruction loss and position-weighted clusters.
category: vision
kind: University coursework — portfolio extension
period: ECE4076 coursework · revised December 2026
reviewed: "2026-12-08"
role: Lloyd iteration, spatial features & comparative experiments
tools:
- Python
- NumPy
- Matplotlib
- OpenCV
order: 54
image: assets/images/kmeans-colour.webp
image_alt: A blue Ulysses butterfly compared with five K-means reconstructions using 2, 3, 5, 7 and 10 colours.
image_caption: Actual notebook output. Ulysses Butterfly by Willem van Aken / CSIRO, CC BY 3.0; subsampled and colour-quantised. Source and licence links appear below.
featured: false
draft: false
repository: https://github.com/aravindsudheer01-arch/computer-vision-coursework
gallery:
- src: assets/images/kmeans-loss.webp
  alt: Line charts showing decreasing K-means loss over updates and lower final colour error for the tested larger palettes.
  caption: Measured reconstruction loss on the 400 × 260 demonstration image. Loss is an optimisation metric, not object-recognition accuracy.
- src: assets/images/kmeans-spatial.webp
  alt: Four colour reconstructions and cluster label maps comparing position weights of zero, 0.5, one and two.
  caption: Actual spatial-clustering experiment with 50 clusters. Image credit — Willem van Aken / CSIRO, CC BY 3.0; subsampled and clustered. Position encourages local grouping but does not guarantee connectivity.
sources:
- label: Executed K-means notebook
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/kmeans_clustering.ipynb
- label: Coursework provenance and contribution breakdown
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/CONTRIBUTIONS.md
- label: Tests and measured results
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/VALIDATION.md
- label: Ulysses Butterfly — Willem van Aken / CSIRO, ScienceImage 3831
  url: https://commons.wikimedia.org/wiki/File:CSIRO_ScienceImage_3831_Ulysses_Butterfly.jpg
- label: Image licence — Creative Commons Attribution 3.0
  url: https://creativecommons.org/licenses/by/3.0/
---

## Coursework context
This project began as Monash University ECE4076 Lab 3. The course provided the butterfly image, image-loading code, a K-means function scaffold and the algorithm steps. It also set tasks to explore pixel position and draw bounding boxes around clusters. K-means itself is an established algorithm.

## What I added in the submission
I completed distance calculations, cluster assignments, mean-centroid updates, loss tracking and colour-quantised reconstruction in NumPy. I compared several values of K, extended the feature vectors with pixel coordinates and generated bounding boxes from cluster labels.

The implementation does not call scikit-learn KMeans or an OpenCV clustering routine. OpenCV is used for loading images and selected test diagnostics.

## What changed for the portfolio
The December 2026 revision fixes BGR/RGB colour display, shares one readable Lloyd loop between experiments and batches distance calculations to bound temporary memory use. It normalises coordinates to [0, 1], uses a local random seed and checks invalid inputs and empty clusters.

The revised discussion describes the actual butterfly image and tested parameters. It distinguishes spatial clusters from connected superpixels and bounding-box candidates from object detections. Cleanup, tests and documentation were prepared with AI assistance after the coursework; the original submission remains unchanged.

## Technical approach
Each pixel starts as an RGB vector. The algorithm samples K initial centres, assigns pixels to the nearest centre and updates each centre to its members' mean. It tracks the sum of squared distances after each update.

For spatial clustering, each vector also contains weighted, normalised x and y coordinates. Higher spatial weights encourage nearby pixels to belong together. The weight changes the objective, so losses from different weights are not directly comparable measures of segmentation quality.

## Results & evidence
The notebook compares K = 2, 3, 5, 7 and 10 on a 400 × 260 image and plots the corresponding loss curves. In these runs, the larger palettes preserve more colour detail and achieve lower reconstruction error. All plotted runs have non-increasing objective values.

The 50-cluster experiment compares four position weights. Nine K-means tests cover exact two-colour reconstruction, returned means and loss, batching, empty clusters, invalid inputs, coordinate scaling, random-state isolation, disconnected clusters and bounding boxes. The shared repository has 15 numerical tests in total.

## Limitations
The experiment uses one sample image and one seed per setting, with capped iteration counts. It is not a general segmentation benchmark. Spatial K-means does not enforce connected regions, and enclosing boxes may overlap or contain pixels from other clusters. Connectivity post-processing and comparisons across multiple seeds would be useful extensions.
