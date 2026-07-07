# Puzzle Reconstruction with Computer Vision

> Reconstructing jigsaw puzzles from individual piece images using classical computer vision: segmentation, SIFT feature matching, and homography/affine alignment.

---

## Overview

This project reconstructs a jigsaw puzzle from photos of its individual scattered pieces, using a full classical computer vision pipeline: image preprocessing, piece segmentation, feature extraction and matching, and spatial alignment onto the original puzzle image.

Two datasets of increasing difficulty were tested: a simpler illustrated puzzle (**Peppa Puzzle**) and a more complex, photorealistic one (**city_blue**).

**Author:** Marco Zanovello
**Course:** Computer Vision — University of Padova, MSc ICT
**Year:** 2024/2025

---

## Pipeline

1. **Masking** — binary thresholding (Peppa) or Canny edge detection (city_blue) to isolate pieces from the background
2. **Segmentation** — contour detection and custom piece-separation logic to extract individual pieces
3. **Feature extraction** — SIFT descriptors (tuned separately per dataset), with an additional ORB comparison on city_blue
4. **Matching** — brute-force matching between piece and full-image descriptors, filtered by a min-distance/ratio criterion
5. **Alignment** — homography (Peppa) or affine transformation (city_blue), found to perform better for that dataset
6. **Recombination** — warping each piece onto a blank canvas matching the full puzzle's dimensions

---

## Results

| Dataset | Outcome |
|---|---|
| Peppa Puzzle | Full reconstruction — all 20 pieces correctly matched and aligned |
| city_blue Puzzle | Partial reconstruction — pieces with unreliable transforms excluded, resulting in visible gaps |

The city_blue dataset proved more challenging due to tightly packed pieces, image skew, and less distinctive textures, requiring additional preprocessing (contrast/brightness adjustment, bilateral filtering, perspective correction) that still wasn't sufficient for a complete result. ORB was also tested as an alternative to SIFT but did not produce usable matches.

---

## Repository Structure

```
├── notebook.ipynb    # Full pipeline for both datasets
├── report.pdf         # Full lab report
└── README.md
```

---

## Dependencies

Python 3.10+, OpenCV (`opencv-python`), NumPy, Matplotlib

---

## Report

- 📄 [Report (PDF)](./report.pdf)

---

## License

This project was developed for academic purposes.
