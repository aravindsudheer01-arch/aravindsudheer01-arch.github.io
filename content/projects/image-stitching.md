---
slug: image-stitching
title: Two views, one panorama.
summary: Homography-based image stitching with explicit NumPy interpolation, mapping and seam blending.
category: vision
kind: University coursework — portfolio extension
period: ECE4076 coursework · revised December 2026
reviewed: "2026-12-08"
role: Interpolation, warping, blending & alignment experiments
tools:
- Python
- NumPy
- OpenCV
- Matplotlib
order: 52
image: assets/images/stitching-panorama.webp
image_alt: Computed panorama of a city skyline, combining two overlapping views around a central high-rise building.
image_caption: Actual output from the revised coursework notebook. The viewport, seam and top crop were manually selected for this image pair.
featured: false
draft: false
repository: https://github.com/aravindsudheer01-arch/computer-vision-coursework
gallery:
- src: assets/images/stitching-matches.webp
  alt: Correspondence lines between two city photographs, showing the 36 ORB matches retained by RANSAC.
  caption: Computed feature-match visualisation. RANSAC retained 36 of 149 mutual ORB matches on this run.
- src: assets/images/stitching-comparison.webp
  alt: The same stitched scene with a hard seam above and a 50-pixel linear blend below.
  caption: Notebook comparison of a hard join and linear blending across a 50-pixel strip, using the same viewport.
sources:
- label: Executed image-stitching notebook
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/image_stitching.ipynb
- label: Coursework provenance and contribution breakdown
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/CONTRIBUTIONS.md
- label: Tests and measured results
  url: https://github.com/aravindsudheer01-arch/computer-vision-coursework/blob/main/VALIDATION.md
---

## Coursework context
This project began as Monash University ECE4076 Lab 2. The course supplied the task sequence, reference image pair, test coordinates and a fixed homography, followed by an additional-photo experiment. This is an implementation of established computer-vision methods, not a new stitching algorithm.

## What I added in the submission
I implemented point projection, bilinear interpolation, image mapping into a shared canvas and a linear blend at the seam. I then applied the pipeline to an additional photo pair using OpenCV ORB descriptors, brute-force Hamming matching and RANSAC homography estimation.

OpenCV supplies feature detection, matching and transform estimation. The interpolation, output-to-source coordinate mapping and blending are explicit NumPy operations.

## What changed for the portfolio
The December 2026 revision consolidates repeated code, vectorises sampling, handles exact image boundaries and uses coverage masks to distinguish missing pixels from black pixels. It also adds relative file paths, input checks, reproducible outputs and alignment diagnostics.

The explanation now matches the ORB-based implementation. A no-op brightness adjustment was removed, and the manually chosen seam and crop are stated openly. The cleanup, tests and documentation were prepared with AI assistance after the coursework; the original submission remains unchanged.

## Technical approach
The homography maps left-image coordinates into the right view. Each canvas coordinate is projected through that transform, then bilinear interpolation estimates the right image's value at the resulting fractional coordinate. Validity masks select covered pixels, and a linear weight combines the views across the overlapping seam.

The notebook exposes the canvas size, seam position, blend width and display crop as settings so their effect is easy to inspect.

## Results & evidence
The revised RGB run found 149 mutual ORB matches and 36 RANSAC inliers. Median reprojection error on those fitted inliers was approximately 0.502 pixels. This is an alignment diagnostic on the same points used for fitting, not an independent accuracy benchmark.

The screenshots are actual notebook outputs. Six stitching test cases cover interpolation, RGB channels, identity and translated warps, coverage, blending and failure handling. The shared repository contains 15 numerical tests across both coursework projects.

## Limitations
This is a two-view demonstration with a manually selected viewport and seam. A single homography can struggle with parallax, moving subjects and objects at different depths. Linear blending softens a seam but cannot fix geometric misalignment. Automatic cropping, exposure compensation and multiband blending remain future work.
